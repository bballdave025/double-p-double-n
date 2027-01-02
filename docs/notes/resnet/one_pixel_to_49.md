# From one pixel to 49 Grad-CAM values

**ResNet-50 · ImageNet-1K V2 · PPNN notation**

**BN** stands for **batch normalization**. A **bottleneck** is a
residual block that contains several convolutions and BN layers.

### Notation

$$
\boxed{
z^j_{(1)}[s;t]
=w^j{}_{i\,(1)}(t)x^i_{(0)}[s]+b^j_{(1)}(t)
}
$$

| Symbol | Meaning |
| :--- | :--- |
| $i$ | Input component, summed once up and once down |
| $j$ | Output component, free |
| $k$ | Feature channel at the selected layer |
| $c$ | ImageNet class |
| $(l)$ | Layer label |
| $[s]$ | Example identifier |
| $(t)$ | Parameter-update iteration |
| $[s;t]$ | Dependence on the example and parameter state |
| $[p,q;s;t]$ | Row, column, example, and parameter state |
| $\alpha,\beta$ | Kernel offsets, explicitly summed |

Here $s$ identifies one image, and $t$ stays
fixed at the V2 checkpoint. Only a paired upper and lower component
index contracts. All sums over spatial labels are explicit.

## 1 · The first few operations

Read each row as the result of the operation on that row. Shapes are
`(N, C, H, W)` for batch size, channels, rows, and columns. In
`x[n, i, p, q]` the only image in this batch has index `n = 0`.
Its component is $x^i_{(0)}[p,q;s]$.

| Operation | Output shape | Value or operation |
| :--- | :--- | :--- |
| Input | `(1, 3, 224, 224)` | $x^i_{(0)}[p,q;s]$ |
| `conv1` | `(1, 64, 112, 112)` | $z^j_{(1)}[p,q;s;t]$ |
| `bn1` | `(1, 64, 112, 112)` | $B^j_{(1)}[p,q;s;t]$ |
| `relu` | `(1, 64, 112, 112)` | $a^j_{(1)}[p,q;s;t]$ |
| `maxpool` | `(1, 64, 56, 56)` | $P^j_{(1)}[p,q;s;t]$ |

$$
a^j_{(1)}[p,q;s;t]=\max\left(0,B^j_{(1)}[p,q;s;t]\right).
$$

The indices do the work of “tensor version.” The ReLU equation applies
to **every** batch index $n$, feature channel $j$, row $p$, and column
$q$. It preserves the shape. BN also preserves the shape.

With stride $\tau$, padding $P_0$ on both sides, kernel size $d$,
unit dilation, and floor rounding, each spatial dimension obeys

$$
L_{\mathrm{out}}=\left\lfloor\frac{L+2P_0-d}{\tau}\right\rfloor+1.
$$

For `conv1`, use $(L,P_0,d,\tau)=(224,3,7,2)$ to get 112. For
`maxpool`, use $(112,1,3,2)$ to get 56. The number of filters sets
the output channel count of a convolution.

## 2 · One channel, one filter, one output number

Temporarily drop the batch index and give the image one channel.
Take a $7\times7$ filter $K$. At output location $(p,q)$, multiply
each filter coefficient by the corresponding value in a patch, and
sum all 49 products. The patch center moves two pixels per step.

$$
z_{(1)}[p,q;s;t]=
\sum_{\alpha=0}^{6}\sum_{\beta=0}^{6}
K[\alpha,\beta;t]\,
\widetilde x_{(0)}[2p+\alpha-3,2q+\beta-3;s].
$$

The tilde extends the input with zeros. For example, output $(2,3)$
uses rows 1 through 7 and columns 3 through 9, inclusive. PyTorch
calls this a convolution. The operation is cross-correlation because
the kernel is used in its stored orientation.

**Now restore the channels.** The real `conv1` has weights of shape
`(64, 3, 7, 7)`. Each filter $j$ adds the three channel contributions
to produce **one number** at each output position.

$$
z^j_{(1)}[p,q;s;t]=
\sum_{\alpha=0}^{6}\sum_{\beta=0}^{6}
w^j{}_{i\,(1)}[\alpha,\beta;t]\,
\widetilde x^i_{(0)}[2p+\alpha-3,2q+\beta-3;s].
$$

That is 147 products per filter per position. The 64 filters produce
64 maps. TorchVision sets `bias=False` here. If a convolution does
use a bias, it usually adds one $b^j_{(1)}(t)$ per output channel,
shared over all spatial locations.

## 3 · Where the gray goes

For a perfectly neutral pixel with intensity $g$ in $[0,1]$, the
RGB values are $(g,g,g)$. The V2 preprocessing constants give

$$
x^i_{(0)}[p,q;s]=\frac{g-\mu[i]}{\sigma[i]}.
$$

$$
\mu=(0.485,0.456,0.406),\quad
\sigma=(0.229,0.224,0.225).
$$

At $g=0.5$ the standardized triple is about $(0.066,0.196,0.418)$.
Those are three coordinates determined by **one** number. As the gray
changes, the triple traces a straight line in three-dimensional space.

A useful way to see what survives is to compare two patches. If a
single gray pixel changes by $\Delta g$, the change in a filter
response at a fixed offset $(\alpha,\beta)$ is

$$
\Delta z^j_{(1)}[p,q;s;t]
=w^j{}_{i\,(1)}[\alpha,\beta;t]\,d^i\,\Delta g,
\qquad d^i=\frac{1}{\sigma[i]}.
$$

The means cancel in the difference. Some color-opponent weights
nearly cancel too. Other weights reinforce a change in brightness.
Different spatial patterns of weights can still pick out horizontal
rules, vertical strokes, and texture in exactly the same gray patch.

Keep the V2 preprocessing for this baseline. Changing all three means
and standard deviations would change what the pretrained filters see.
A monochrome photograph saved as JPEG can also have small RGB
differences. The calculation above assumes exact equality.

## 4 · Batch normalization, ReLU, and max pooling

In evaluation mode, the first BN layer uses a saved running mean
$m[j;t]$ and variance $v[j;t]$ for each of the **64 learned
features**. The checkpoint also supplies a learned scale and shift.

$$
B^j_{(1)}[p,q;s;t]=
\gamma[j;t]\,
\frac{z^j_{(1)}[p,q;s;t]-m[j;t]}
{\sqrt{v[j;t]+\epsilon}}+\beta^j_{(1)}(t).
$$

Here $j$ selects one channel throughout. There is no sum over $j$.

For example, if $z=8$, $m=6$, $v=4$, $\gamma=3$, and $\beta=-1$,
then $B\approx2$. Every position in that channel gets the same rule.
In training mode, this layer computes statistics over the batch and
both spatial axes for each channel. It updates its running estimates.
Here, `eval()` selects those estimates for later forward passes.

The input transform operates on three RGB channels before `conv1`.
The first BN operates on the 64 responses after `conv1`. These two
normalizations have different inputs, constants, and purposes.

ReLU replaces each negative value with zero. Max pooling then chooses
the largest surviving value in each $3\times3$ window, with stride 2
and padding 1. Conceptually the padded entries are $-\infty$.

$$
P^j_{(1)}[p,q;s;t]=\max_{\alpha,\beta\in\{0,1,2\}}
\widetilde a^j_{(1)}[2p+\alpha-1,2q+\beta-1;s;t].
$$

A window whose largest value is 9 gives 9. There is no divisor.
The averaging factor makes its entrance at the far end of ResNet.

## 5 · Inside a bottleneck

Take `layer1[1]`, the second block in the first residual stage. At
one spatial location, imagine a column vector of 256 feature values.
A $1\times1$ convolution multiplies it by a learned $64\times256$
matrix. The same matrix is used at each location. That operation can
mix all 256 features without looking at a single neighboring pixel.

Let $U$ be the input to this block and $R$ denote ReLU. Each $C_{(l)}$
is a convolution and each $B_{(l)}$ is its own BN layer. The table
suppresses $[p,q;s;t]$ and numbers layers within this block.

| Main path | Output shape | Equation |
| :--- | :--- | :--- |
| Input | `(1, 256, 56, 56)` | $U$ |
| $1\times1$ | `(1, 64, 56, 56)` | $V=R(B_{(1)}(C_{(1)}(U)))$ |
| $3\times3$ | `(1, 64, 56, 56)` | $T=R(B_{(2)}(C_{(2)}(V)))$ |
| $1\times1$ | `(1, 256, 56, 56)` | $F=B_{(3)}(C_{(3)}(T))$ |
| Add skip, then ReLU | `(1, 256, 56, 56)` | $Y^j=R(F^j+U^j)$ |

$$
(C_{(1)}U)^j[p,q;s;t]=
w^j{}_{i\,(1)}[0,0;t]\,U^i[p,q;s;t].
$$

Why narrow the middle? A dense $3\times3$ convolution from 256
channels to 256 has 589,824 weights. At 64 to 64 it has 36,864.
Even including both $1\times1$ convolutions, the main path uses
69,632 convolution weights. The skip path carries the full input
around the narrow part. The main path learns a correction to it.

**The first block is special.** In `layer1[0]` the main path goes
$64\to64\to64\to256$. The skip path uses a $1\times1$ convolution
and BN to bring its 64 channels up to 256 before addition. Without
that projection, the two tensors would have different shapes.

## 6 · From the stem to the classifier

The table suppresses the example, layer, and update labels.

| Stage | Output shape | What happens |
| :--- | :--- | :--- |
| Stem | `(1, 64, 56, 56)` | Through max pooling |
| `layer1` | `(1, 256, 56, 56)` | 3 bottlenecks |
| `layer2` | `(1, 512, 28, 28)` | 4 bottlenecks |
| `layer3` | `(1, 1024, 14, 14)` | 6 bottlenecks |
| `layer4` | `(1, 2048, 7, 7)` | 3 bottlenecks |
| `avgpool` | `(1, 2048, 1, 1)` | One mean per channel |
| Flatten | `(1, 2048)` | Preserve the batch axis |
| `fc` | `(1, 1000)` | $Y^c=w^c{}_{k}h^k+b^c$ |
| Softmax | `(1, 1000)` | $\hat y^c=e^{Y^c}/\sum_r e^{Y^r}$ |

In TorchVision's ResNet-50, the first block of each of `layer2`,
`layer3`, and `layer4` halves the spatial dimensions. Its main path
uses stride 2 in the $3\times3$ convolution, and the skip projection
uses stride 2 as well. The notebook applies softmax after the model
returns the logits.

## 7 · The missing fraction turns up in the heatmap

Drop the batch index again. Call the output of `layer4[-1]` $A$,
now with 2,048 channels and 49 positions per channel. For class $c$,
the mean of each map and the selected logit are

$$
h^k[s;t]=\frac{1}{49}\sum_{p,q}A^k[p,q;s;t],
$$

$$
Y^c[s;t]=
w^c{}_{k\,(\mathrm{fc})}(t)h^k[s;t]+b^c_{(\mathrm{fc})}(t).
$$

Differentiate with respect to one entry in one feature map.

$$
G^c{}_{k}[p,q;s;t]=
\frac{\partial Y^c[s;t]}{\partial A^k[p,q;s;t]}
=\frac{w^c{}_{k\,(\mathrm{fc})}(t)}{49}.
$$

For a given channel the derivative is the same at every position.
Averaging those 49 identical derivatives gives the same number back.
The spatial variation comes from the **activations**.

$$
\alpha_k^{\,c}[s;t]=\frac{1}{49}\sum_{p,q}G^c{}_{k}[p,q;s;t]
=\frac{w^c{}_{k\,(\mathrm{fc})}(t)}{49},
$$

$$
\boxed{
M^c[p,q;s;t]=
\operatorname{ReLU}\left(\alpha_k^{\,c}[s;t]\,A^k[p,q;s;t]\right).
}
$$

This identity depends on this layer and the **pre-softmax logit**.
Changing the target to a
probability or taking the hook farther upstream changes the derivative.

**Try this check.** Hold the input and model state fixed. Compare
the logits in evaluation mode with gradient recording off and on.
They should agree within numerical tolerance. Only the recorded
pass supports a backward query through that graph. Neither operation
updates weights. The [working notebook](loss_cost_and_gradcam.ipynb)
checks the head directly with synthetic features.

### References

- [PPNN · The fully annotated affine operation][ppnn]
- [PPNN · Notation conventions and parameter space][key]
- [TorchVision 0.18 · ResNet implementation][net]
- [TorchVision 0.18 · ResNet-50 V2 preprocessing][v2]
- [PyTorch · BatchNorm2d][bn]
- [PyTorch · Evaluation mode and gradient recording][grad]
- [Selvaraju et al. · Grad-CAM][cam]

[ppnn]: https://github.com/bballdave025/double-p-double-n/blob/8537df231c32413305f82957bc2bae37f93dba87/docs/mathematical_curiosities/fully_annotated_affine.md
[key]: https://github.com/bballdave025/double-p-double-n/blob/8537df231c32413305f82957bc2bae37f93dba87/docs/notes/first_training_experiment.md#ppnn-component-indices-layer-labels-and-parameter-space
[net]: https://docs.pytorch.org/vision/0.18/_modules/torchvision/models/resnet.html
[v2]: https://docs.pytorch.org/vision/0.18/models/generated/torchvision.models.resnet50.html
[bn]: https://docs.pytorch.org/docs/stable/generated/torch.nn.BatchNorm2d.html
[grad]: https://docs.pytorch.org/docs/stable/notes/autograd.html#evaluation-mode-nn-module-eval
[cam]: https://arxiv.org/abs/1610.02391
