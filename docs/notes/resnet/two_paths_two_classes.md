# Two paths, two classes, one crop

**The director’s cut · ResNet-50 · PPNN notation**

A single image gives us two
scores. Which way through the network does a small change travel?
Which way does the question “How much does that change matter?”
travel?

**The equation worth framing** gives us both answers. Keep one
example $s$ and one parameter state $t$ fixed.

$$
\boxed{z^j_{(1)}[s;t]
=w^j{}_{i\,(1)}(t)x^i_{(0)}[s]+b^j_{(1)}(t)}
$$

Perturb the input by $v^i$. To first order, the output changes by
$\delta z^j=w^j{}_{i\,(1)}v^i$. For this affine map the relation is
exact. Now give the output a scalar score $\Phi$, and write
$\lambda_j=\partial\Phi/\partial z^j$. The score changes by

$$
\delta\Phi=\lambda_j\,\delta z^j
=\left(\lambda_j w^j{}_{i\,(1)}\right)v^i.
$$

**Read the parentheses.** The factor paired with $v^i$ is a
covector at the input. It tells us what the original question means
one layer earlier. The same weights carry a displacement forward and
pull a sensitivity back.

The repeated upper and lower component indices contract. The layer
$(l)$, example $[s]$, and update $(t)$ never do. We will suppress
$[s;t]$ where it stays fixed. Positions $[p,q]$ are discrete labels
with explicit sums. A tensor’s storage order alone says nothing about
how its components transform under a change of basis.

## 1 · Two paths through one block

A residual block has a main path $F$, a shortcut $S$, an addition,
and a final ReLU $R$. Write its input as $U$, its sum as $Z$, and
its output as $V$. For now each component index includes position as
well as channel. Flattening here just chooses an order.

$$
Z^j=F^j(U)+S^j(U),\qquad V^a=R^a(Z).
$$

A scalar score $\Phi$ depends on $V$. Set
$\lambda_a=\partial\Phi/\partial V^a$. Change the input slightly.
Every term in the chain rule gets its own line.

$$
\begin{aligned}
\delta Z^j
 &=\frac{\partial F^j}{\partial U^i}\delta U^i
   +\frac{\partial S^j}{\partial U^i}\delta U^i,\\
\delta V^a&=\frac{\partial R^a}{\partial Z^j}\delta Z^j,\\
\delta\Phi&=\lambda_a\,\delta V^a.
\end{aligned}
$$

Pull the question through the last ReLU first. Define
$\eta_j=\lambda_a\,\partial R^a/\partial Z^j$. In coordinates,
$\eta_j=\lambda_j$ wherever $Z^j>0$, and zero elsewhere, using
PyTorch’s zero convention at the kink.

$$
\delta\Phi=
\left(\eta_j\frac{\partial F^j}{\partial U^i}
     +\eta_j\frac{\partial S^j}{\partial U^i}\right)\delta U^i.
$$

Since $\delta U$ was arbitrary, its coefficient is the desired
covector. Write $J_F{}^j{}_i=\partial F^j/\partial U^i$, and likewise
for $S$. Then

$$
\boxed{\frac{\partial\Phi}{\partial U^i}
=\eta_j J_F{}^j{}_i+\eta_j J_S{}^j{}_i.}
$$

At the addition, both branches receive the same $\eta$. At their
shared input, their answers add. Nobody gets to divide by two.

## 2 · Inside the two paths

For an identity shortcut, $S^j=U^j$ and
$J_S{}^j{}_i=\delta^j{}_i$. The shortcut delivers $\eta_i$ directly.

$$
\boxed{\frac{\partial\Phi}{\partial U^i}
=\eta_j J_F{}^j{}_i+\eta_i.}
$$

The direct term is already gated by the final ReLU. A skip
connection can carry a signal efficiently, while a closed gate can
still remove it.

**Now look at TorchVision’s bottleneck.** With $C$ for convolution,
$B$ for batch normalization, and $R$ for ReLU, the main path applies

$$
F=B_3\circ C_3\circ R_2\circ B_2\circ C_2\circ R_1\circ B_1\circ C_1.
$$

Each Jacobian is evaluated at its own forward input. In the dual
spaces the order reverses. Start with $\eta$ on the right.

$$
J_F^*\eta=
J_{C_1}^*J_{B_1}^*J_{R_1}^*
J_{C_2}^*J_{B_2}^*J_{R_2}^*J_{C_3}^*J_{B_3}^*\,\eta.
$$

| Block | Channels in and out | Shortcut |
| :--- | :--- | :--- |
| `layer1[0]` | $64\to256$ | $1\times1$ convolution and BN |
| `layer1[1]` | $256\to256$ | Identity |
| `layer2[0]` | $256\to512$ | Stride 2 projection and BN |

In `layer2[0]`, both paths take a $56\times56$ grid to
$28\times28$. The main path strides in its middle convolution.
The shortcut has $S=B_S\circ C_S$, so it returns
$J_{C_S}^*J_{B_S}^*\eta$. This learned “projection” can be rectangular.
There is no assumption that $S^2=S$.

## 3 · Do both answers agree?

Use the smallest block that lets us see two channels, a shut gate,
and a live shortcut. These numbers are a hand calculation.

$$
U=\begin{pmatrix}2\\1\end{pmatrix},\quad
F(U)=
\begin{pmatrix}2&-1\\-1&-3\end{pmatrix}U,\quad S(U)=U.
$$

The main path gives $(3,-5)$. The sum is $(5,-4)$. ReLU gives
$V=(5,0)$. Let $\Phi=-2V^1+3V^2$. Then $\lambda=(-2,3)$ and the
final gate transmits $\eta=(-2,0)$.

**Going backward**, write covectors as rows.

$$
\begin{aligned}
\eta J_F&=(-2,0)
\begin{pmatrix}2&-1\\-1&-3\end{pmatrix}=(-4,2),\\
\eta J_S&=(-2,0),\\
\mathrm d\Phi\big|_U&=(-6,2).
\end{aligned}
$$

**Going forward**, try the displacement $v=(1,-2)$. The main path
changes by $(4,5)$, the shortcut by $(1,-2)$, and the sum by
$(5,3)$. The final ReLU passes only the first component.

$$
\underbrace{(-2,3)\begin{pmatrix}5\\0\end{pmatrix}}_{\text{output}}
=-10=
\underbrace{(-6,2)\begin{pmatrix}1\\-2\end{pmatrix}}_{\text{input}}.
$$

That equality defines the pullback. Omit the shortcut and you get
$-8$. A shape check would pass. The directional derivative catches
the missing term.

## 4 · Where the linearity goes

The forward ReLU is nonlinear. At a fixed differentiable point, its
ordinary backward rule is linear in the incoming covector. Distinguish
the saved preactivation $z$ from the incoming signal $r$.

$$
\mathcal B_z(r)=\mathbf{1}_{z>0}\,r,\qquad
\mathcal G_z(r)=\mathbf{1}_{z>0}\max(0,r).
$$

The second rule is guided backpropagation. It suppresses a negative
incoming signal even when the forward gate is open.

| Signal at $z=5$ | Ordinary | Guided |
| :--- | :--- | :--- |
| $r=2$ | $2$ | $2$ |
| $r=-3$ | $-3$ | $0$ |
| $r=2+(-3)$ | $-1$ | $0$ |

Read the right column. Adding the first two answers gives 2.
Adding the signals before applying the rule gives 0.

$$
\boxed{\mathcal G_5(2-3)=0\ne2=
\mathcal G_5(2)+\mathcal G_5(-3).}
$$

No fixed Jacobian can have that pullback. The guided rule is
positively homogeneous, yet it fails additivity. A particular
guided signal can coincide with a gradient by accident.

Return to the previous block. Its one active unit receives $-2$.
Guidance suppresses that signal, while the other unit was already
closed. The guided answer is $(0,0)$ even though the score changes
at a rate of $-10$ along $v$. That is a testable difference.

## 5 · Why forty-nine survives

Back to the real model. The hook is on the **output** of `layer4[-1]`.
That last bottleneck has already added its shortcut and applied its
final ReLU. Downstream lie global average pooling, flattening, and
one affine classifier. No further bottleneck intervenes.

$$
h^i[s;t]=\frac{1}{49}\sum_{p,q} A^i[p,q;s;t],\qquad
Y^c[s;t]=w^c{}_{i\,(\mathrm{fc})}(t)h^i[s;t]+b^c_{(\mathrm{fc})}(t).
$$

For one cell $[r,v]$ and channel $k$, differentiating the mean
selects exactly one summand. Write the classifier weights as
$w^c{}_i$ for the next three lines.

$$
\begin{aligned}
\frac{\partial h^i}{\partial A^k[r,v]}&=\frac{\delta^i{}_k}{49},\\
G^c{}_k[r,v]&=\frac{\partial Y^c}{\partial h^i}
\frac{\partial h^i}{\partial A^k[r,v]}
=w^c{}_i\frac{\delta^i{}_k}{49}=\frac{w^c{}_k}{49},\\
\alpha_k^{\,c}&=\frac1{49}\sum_{r,v}G^c{}_k[r,v]
=\frac{w^c{}_k}{49}.
\end{aligned}
$$

There are two averages in that derivation. The second averages
49 copies of an already divided number. One factor of 49 survives.

$$
C^c[p,q]=\alpha_k^{\,c} A^k[p,q],\quad
M^c[p,q]=\max(0,C^c[p,q]).
$$

$C^c$ keeps the sign. $M^c$ is ordinary Grad-CAM. With this head,
$\sum_{p,q} C^c[p,q]=Y^c-b^c$. The classifier bias affects the
score and disappears from its derivative. Keep it for later.

## 6 · Putting the two pictures together

**Ordinary Grad-CAM** asks how a selected pre-softmax score depends
on the chosen features. **Guided backpropagation** starts at a score
and transmits a modified signal all the way to the input.

Keep the two calculations separate. Define $H_i^c[u,v]$ as that
guided signal on the prepared input grid. Let $\mathcal U$ be
bilinear interpolation from $7\times7$ to $224\times224$ with
`align_corners=False`. Then the guided display uses

$$
\widetilde M^c=\mathcal U(M^c),\qquad
Q_i^c[u,v]=H_i^c[u,v]\,\widetilde M^c[u,v].
$$

Fix $c$. The same scalar multiplier is broadcast across all three
channels. No sum over $i$ occurs. In PyTorch the shapes agree as

$$
(1,3,224,224)\ \odot\ (1,1,224,224)
\longrightarrow (1,3,224,224).
$$

Both signals must use exactly the same crop. Multiply raw arrays
before applying any display normalization or color map. The
fine-scale variation comes from $H$. Interpolating the 49 values
adds no stroke-level evidence.

**For a later sanity check**, compare targets on a fixed image, then
randomize a classifier copy and progressively earlier layers while
holding the image and target fixed. Repeat across seeds. Compare
raw maps as well as pictures. A sharp outline that survives major
changes to the model deserves skepticism.

A sharp edge on a guided display alone cannot establish that the
class score depends on the corresponding input pixels.

## 7 · The difference covector

Use $\mathrm{J}=921$ for book jacket and $\mathrm{A}=412$ for ashcan.
The upright class tags are fixed. Italic $A^k$ continues to mean
an activation. Use book jacket minus ashcan throughout.

$$
\Delta Y=Y^{\mathrm{J}}-Y^{\mathrm{A}},\quad
\Delta b=b^{\mathrm{J}}-b^{\mathrm{A}},\quad
\omega_k=\frac{w^{\mathrm{J}}{}_k-w^{\mathrm{A}}{}_k}{49}.
$$

At each position we have one vector of 2,048 features. Asking how
that position contributes to the score gap amounts to applying
one covector to that vector.

$$
\boxed{D[p,q;s;t]=\omega_k(t) A^k[p,q;s;t]}
$$

Positive values favor book jacket in the linear head. Negative
values favor ashcan. A near-zero value may also mean that two
large contributions nearly cancel.

$$
\begin{aligned}
\sum_{p,q}D[p,q]
 &=\frac{w^{\mathrm{J}}{}_k-w^{\mathrm{A}}{}_k}{49}
       \sum_{p,q}A^k[p,q]\\
 &=(w^{\mathrm{J}}{}_k-w^{\mathrm{A}}{}_k)h^k\\
 &=\Delta Y-\Delta b.
\end{aligned}
$$

A small reward for keeping the signs. Because ordinary pullback is
linear, the difference of the two score differentials equals the
differential of their difference. The guided rule cannot generally
give us that guarantee.

**One more distinction.** Grad-CAM of the margin gives
$\max(0,D)$. Our signed comparison keeps $D$ itself. Subtracting
two individually rectified maps gives a third quantity.

## 8 · An example with four locations

Imagine a two-channel layer with a $2\times2$ grid. Use classifier
rows $w^{\mathrm{J}}=(2,-1)$ and $w^{\mathrm{A}}=(1,-2)$. A second
channel can lower both scores and still favor book jacket relative
to ashcan. The pooling divisor is now 4.

$$
w^{\mathrm{J}}-w^{\mathrm{A}}=(1,1),\qquad
\omega=\left(\frac14,\frac14\right).
$$

| Feature vector | Signed pair $(C^{\mathrm{J}}, C^{\mathrm{A}})$ | $D$ |
| :--- | :--- | :--- |
| $(0,4)$ | $(-1,-2)$ | $+1$ |
| $(4,0)$ | $(2,1)$ | $+1$ |
| $(1,1)$ | $(0.25,-0.25)$ | $+0.5$ |
| $(0,0)$ | $(0,0)$ | $0$ |

The first position vanishes from **both** ordinary Grad-CAM maps.
Yet it contributes an entire logit unit to the margin. ReLU erased
the information we needed for the comparison.

$$
\sum D=2.5,\qquad
\sum (M^{\mathrm{J}}-M^{\mathrm{A}})=1.25.
$$

Give the classifier biases $b^{\mathrm{J}}=-3$ and $b^{\mathrm{A}}=0$.
The resulting logits are $-1.75$ and $-1.25$. Ashcan wins by 0.5,
even though every nonzero cell favored book jacket.

The bias is a single intercept. Assigning it uniformly across the
grid would generate a spatial pattern by convention. Keep it
separate and report it once.

## 9 · Check the sign before plotting

Divide two softmax probabilities for the same input. The common
denominator cancels, even if the classifier has many other classes.

$$
\ln\frac{\hat y^{\mathrm{J}}}{\hat y^{\mathrm{A}}}
=Y^{\mathrm{J}}-Y^{\mathrm{A}}
=\Delta b + \sum_{p,q}D[p,q].
$$

For the four-site example, the difference is $-3+2.5=-0.5$.
Compute log probabilities with a stable log-softmax or work from
the logits directly. Rounded display probabilities can lose precision.

**Change one site.** Set an entire feature vector to zero while
holding all other sites fixed. The resulting margin must be

$$
\boxed{\Delta Y_{\mathrm{new}}=\Delta Y-D[p,q].}
$$

This intervention lives at the feature layer. A patch of pixels can
affect many sites, and each site can depend on a broad image region.

## 10 · Back at the keyboard

**One fixed crop.** Keep the same V2 checkpoint, evaluation mode,
input image, and post-block hook. One feature array serves
both classes. A detached tensor retains its numbers. An exported
$7\times7$ ashcan map has already lost the separate channels.

| Object | Shape | Check |
| :--- | :--- | :--- |
| Activations | `(1, 2048, 7, 7)` | Same crop and model |
| Classifier rows | `(2, 2048)` | Order 412, then 921 |
| Signed grids | `(2, 7, 7)` | Sum each, add bias |
| Ordinary maps | `(2, 7, 7)` | ReLU of signed grids |
| Difference | `(7, 7)` | Second minus first |

If activations survived, apply the two rows directly. To cross-check
with autograd, treat a detached copy as a fresh leaf and rerun just
the pooling and classifier. If the kernel was restarted, recapture
the features once. Verify the reconstructed logits against the forward pass before
interpreting either map.

**For the figure**, compare the two positive maps on one common
scale, and use a symmetric diverging scale centered at zero for $D$.
Report the bias difference separately. Test sums on the original
grids before resizing. See the [working notebook](loss_cost_and_gradcam.ipynb)
for the connection to the two hypothetical cross-entropy losses.

### References

- [PPNN · The affine operation][ppnn]
- [He et al. · Deep Residual Learning for Image Recognition][he]
- [TorchVision 0.18 · ResNet implementation][net]
- [PyTorch · Autograd mechanics][auto]
- [Springenberg et al. · Striving for Simplicity, Figure 1][guided]
- [Selvaraju et al. · Grad-CAM and Guided Grad-CAM][cam]
- [Adebayo et al. · Sanity Checks for Saliency Maps][sanity]

[ppnn]: https://github.com/bballdave025/double-p-double-n/blob/8537df231c32413305f82957bc2bae37f93dba87/docs/mathematical_curiosities/fully_annotated_affine.md
[he]: https://arxiv.org/abs/1512.03385
[net]: https://docs.pytorch.org/vision/0.18/_modules/torchvision/models/resnet.html
[auto]: https://docs.pytorch.org/docs/stable/notes/autograd.html
[guided]: https://arxiv.org/abs/1412.6806
[cam]: https://arxiv.org/abs/1610.02391
[sanity]: https://arxiv.org/abs/1810.03292
