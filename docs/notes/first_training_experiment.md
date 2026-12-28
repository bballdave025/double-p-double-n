# First hand-worked PPNN experiment: identity regression

**Checkpoint:** 2026-12-26 (Mountain Time)  
**Follow-up from 2026-12-27** · The [forward pass](figuring_out_forward_propagation_mathematically.md), [direction arrows](which_way_gets_us_closer.md) and [symbolic backward pass](figuring_out_backpropagation_mathematically.md) are documented. The walkthrough stops before numerical updates.

**Next experiment** · [What if we wait until we’ve seen all eight?](experimental_progression.md) follows the RAND sequence one example at a time, then compares a full batch before introducing an adjustable learning rate.

## First-run choices

- Architecture: one scalar input, one neuron, one scalar output.
- Task: copy the input, \(y=x\).
- Preactivation: \(z=wx+b\); activation \(g(z)=z\). Dave plans to retain identity activations initially, and introduce nonlinear activations by the XOR experiment (or when an earlier exploratory failure motivates them).
- Initialization: \(w=b=0\), from deliberately selected book-table RAND row 00031. See [random-digit sampling notes](random_digit_sampling.md) for historical provenance and the optional sampling-theory excursion.
- Per-example loss: \(\ell[s]=\tfrac12(\hat y[s]-y[s])^2\); cost \(J=\frac1m\sum_s\ell[s]\). Residual convention: prediction minus target.
- Initial learning rate: **\(\eta=1\)**, deliberately chosen by Dave for pedagogical simplicity. This replaces the historical \(\eta=0.01\) as the initial choice for this experiment, not as a general recommendation.
- Batch size: **1, confirmed on the photographed READY sheet**. Update after each example. The visible input and target sequence from RAND row 00021 is 8, 0, 3, 3, 6, 9, 4 (the first selected pair is 8, 8); the complete dataset, stopping criterion, and training results remain to be established.
- Use at least two distinct inputs when the objective is to identify both \(w\) and \(b\). A single input-target pair does not specify both parameters uniquely.

Do not compute or record numerical parameter updates on Dave's behalf before he performs the first hand-worked run.

## Optional teaching notes

### Batch size and update timing

For a batch \(B\) of \(m_B\) examples, use the same parameters for all batch gradients, average them, then update once:

\[
\theta_{t+1}=\theta_t-\frac{\eta}{m_B}\sum_{s\in B}\nabla_\theta\ell[s;t].
\]

Batch size one evaluates the next example at the updated parameters; full-batch gradient descent uses all examples, and mini-batch lies in between. Random uniformly sampled gradients estimate the full empirical gradient without bias. Cyclic deterministic per-example updates can be described as incremental gradient descent; random example order makes the usual SGD terminology natural. Noise can help escape saddle points under assumptions (see [Daneshmand et al., 2018](https://proceedings.mlr.press/v80/daneshmand18a.html) and [Fang et al., 2019](https://proceedings.mlr.press/v99/fang19a.html)), but does not guarantee a global minimum. The first affine MSE objective is convex, so it makes a clean learning-rate experiment.

### Learning-rate clarification

A deliberately large step may overshoot or diverge; that is gradient-descent instability, not necessarily the deep-network exploding-gradient phenomenon. For one fixed example, if both \(w,b\) update simultaneously from the same residual, \(r_{\mathrm{new}}=[1-\eta(x^2+1)]r\), giving convergence of that repeatedly evaluated residual for \(0<\eta<2/(x^2+1)\). This is a symbolic diagnostic, not a numerical run. It is not a universal mini-batch stability criterion.

### Zero values, trainability and masks

- One affine neuron at \(w=b=0\) can learn when a nonzero residual yields a nonzero gradient. \(\partial_w\ell=rx\) and \(\partial_b\ell=r\). At \(x=0\), the weight receives no gradient from that example, but the bias can learn if its prediction differs from the target.
- A permanently zero input component receives no first-layer weight gradient, but does not prevent other weights and biases learning. One zero input, weight or bias is not in itself fatal.
- An individual zero weight can be updated; its current value does not appear as a multiplicative factor in its own local weight derivative. A zero outgoing weight can block gradients to upstream units until that outgoing weight changes. All-zero deep networks can block gradients or preserve hidden-unit symmetry, depending on architecture/activation (see sampling notes).
- Saturated sigmoid/tanh units have small activation derivatives; negative-preactivation ordinary ReLU has exactly zero derivative, and implementations typically choose zero at its kink. A near-zero activation value is not itself the same as a near-zero derivative. Bias zero alone does not imply saturation.
- A permanent zero used to excise a connection is different from zero initialization: freeze/mask it across all updates. For instance, reuse a 3-input/4-neuron physical sheet for 2-input/3-neuron activity by masking the last input column and last neuron row of the 4-by-3 weight matrix, leaving 6 active connection weights and 3 active biases. Freeze inactive biases and outgoing connections too; explicitly mask the inactive neuron's activation if required (sigmoid at zero is 0.5, for example). With physical sheets use a conspicuous zero plus fixed/masked annotation, rather than new drawings. Active parameters must remain free to learn, including if any start at zero.

### Optional mathematical-physics excursion: sigmoid, step, and Dirac delta

Dave requested that we retain this connection for the eventual tutorial (2026-12-26).

The logistic sigmoid can be written equivalently as
\[
\sigma(z)=\frac{1}{1+e^{-z}}=\frac{e^z}{1+e^z}.
\]
Introducing a positive steepness parameter \(k\), define \(\sigma_k(z)=\sigma(kz)\). As \(k\to\infty\), this converges pointwise to the symmetric Heaviside step: zero for \(z<0\), one-half at zero, and one for \(z>0\). Other step conventions choose zero or one at the origin; the symmetric choice satisfies \(H(z)+H(-z)=1\) everywhere. For a binary threshold lesson we can choose \(H(0)=1\) explicitly, without implying it is universal.

The derivative is
\[
\sigma_k'(z)=k\sigma_k(z)(1-\sigma_k(z))
=\frac{k}{4}\operatorname{sech}^2(kz/2).
\]
Its integral over the real line is one, its peak at zero is \(k/4\), and its mass concentrates at zero as \(k\to\infty\). Thus
\[
\sigma_k'\xrightarrow{\mathcal D'}\delta,
\qquad
\lim_{k\to\infty}\int_{\mathbb R}\sigma_k'(z)\varphi(z)\,dz=\varphi(0)
\]
for every smooth compactly supported test function \(\varphi\). This is distributional convergence, not pointwise convergence to an ordinary function. For finite \(k\), sigmoid derivatives become small far from the transition (saturation); the hard step itself has zero ordinary derivative away from zero and is not differentiable at zero. The Dirac delta is its distributional derivative, not an ordinary gradient for backpropagation.

Keep this as an optional tutorial extension, not a prerequisite for the first run.

### PPNN component indices, layer labels, and parameter space

For a display-only version of the first-layer equation and its notation key, see the [mathematical curiosities gallery](../mathematical_curiosities/README.md).

Dave confirmed the parenthesized subscript layer convention and prefers the structured ordered tuple of parameters, alongside its identification with a real parameter vector.

Use \(a^i_{(0)}\equiv x^i_{(0)}\) for input, and
\[
z^j_{(l)}=w^j{}_{i\,(l)}a^i_{(l-1)}+b^j_{(l)},\qquad
a^j_{(l)}=g_{(l)}(z^j_{(l)}),\qquad
\hat y^j=a^j_{(L)}.
\]
The parenthesized layer label is not a tensor index. In the affine map \(i\) contracts once up and once down; \(j\) is free and occurs in every additive term. The bias is an output-space vector, not a quantity that must contract. Componentwise activation has no sum over \(j\); general nonlinear componentwise activations depend on the chosen neuron coordinates and need not be equivariant under arbitrary basis changes.

Separate training-example labels \([s]\) and iteration arguments \((t)\) from tensor component indices. For example,
\[
z^j_{(l)}[s;t]=w^j{}_{i\,(l)}(t)a^i_{(l-1)}[s;t]+b^j_{(l)}(t).
\]
Parameters are shared across examples. Example/iteration labels are not implicitly contracted. Use explicit example summation for aggregate cost. Dataset tensor axes can also be introduced later if useful.


For any generic mathematical quantity \(Q\), regard \(Q:\mathcal I\to\mathcal V\) as an indexed family, with \(Q[s]\) its value for training example \(s\). If the quantity also varies with parameter-update iteration, use \(Q[s;t]\). The codomain \(\mathcal V\) may consist of scalars, vectors, matrices, tensors or other objects. \(Q\) is a generic placeholder, not a universal notation; \(W\) remains reserved for weights and \(\Omega\) may denote a probability sample space. The bracketed \(s\) and \(t\) are labels, not contracting tensor indices. For example \(r_j[s]r^j[s]\) contracts the output index \(j\) but not the example label \(s\).

The trainable parameter collection is the ordered tuple
\[
\theta=(W_{(1)},b_{(1)},\ldots,W_{(L)},b_{(L)})\in\Theta\cong\mathbb R^P,
\]
where \(P\) is the number of trainable scalar parameters (2 for the one-neuron experiment; 29 for 3-to-4-to-2-to-1). The direct sum of the constituent weight and bias spaces preserves the architecture's structure; flattening with a fixed ordering identifies the collection with a single vector in \(\mathbb R^P\). The unconstrained parameter space is a vector space and additive abelian group (and thus also a magma under addition); an individual \(\theta\) is an element of that space. No ring or field structure is required.

### Free indices as a type check; residual metric and Mahalanobis distance

Define \(r^j=\hat y^j-y^j\). In orthonormal Euclidean coordinates, lower the index with the metric \(\delta_{jk}\) (Kronecker delta):
\[
r_j=\delta_{jk}r^k,\qquad
\ell=\tfrac12r_jr^j=\tfrac12\delta_{jk}r^jr^k.
\]
The lowered residual is a covector, a linear functional on the output vector space. Both vectors and covectors are vectors in their own respective spaces; the latter live in the dual. The metric identifies the space and its dual. There are no free component indices in the loss, hence it is a scalar. In general coordinates the Euclidean metric need not have identity-matrix components.

Type-check examples: \(w^j{}_ix^i\) has free \(j\) (vector); \(r^jr^k\) has free \(j,k\) (outer-product tensor); \(r_jr^j\) and \(\delta_{jk}r^jr^k\) have no free indices (scalars). Index counting helps check expressions, with the transformation laws and spaces specified.

For a fixed symmetric positive-definite metric \(G_{jk}\), a generalized quadratic loss is \(\ell_G=\tfrac12G_{jk}r^jr^k\). If \(G=\Sigma^{-1}\) for a positive-definite covariance matrix \(\Sigma\), the corresponding Mahalanobis distance between vectors \(u,v\) is
\[
d_M(u,v)=\sqrt{(u-v)^{\mathsf T}\Sigma^{-1}(u-v)}
=\|\Sigma^{-1/2}(u-v)\|_2.
\]
It normalizes deviations by variance and accounts for correlation; it is Euclidean distance after whitening, or the square root of twice the corresponding quadratic loss. For diagonal covariance it reduces to the root sum of squared standardized deviations. Identity covariance gives ordinary Euclidean distance. Unlike the ordinary coordinate-wise Minkowski \(p\)-norm \(\|r\|_p=(\sum_j|r^j|^p)^{1/p}\) for \(p\ge1\), it can include cross terms, and is precisely an induced inner-product norm (a transformed \(p=2\) norm). Singular covariance requires care: a pseudoinverse may give only a seminorm unless restricted to the supported subspace. The Minkowski \(p\)-norm family should not be confused with the indefinite spacetime metric.

For output covariance fixed and positive definite, the same quadratic loss is proportional to the negative log-likelihood of a Gaussian error model up to a parameter-independent additive constant (when the covariance is fixed). Optional connection to weighted/generalized least squares; not part of the first hand calculation.

For example labels, \(\ell[s;t]\) is scalar in output space, and \(J(t)=m^{-1}\sum_s\ell[s;t]\). Batch size one gives \(J_B=\ell[s;t]\), not necessarily the whole-dataset cost.

### Proposed future exercises (not committed requirements)

1. One-neuron copy-input regression and other affine targets.
2. Several one-neuron layers; two-input/one-output model, possibly with one or two hidden layers. With identity activations, all affine layers compose to a single affine map, regardless of depth/width. Known failures can introduce nonlinearity.
3. Secret-number classifier: output 1 only for Dave's chosen number and 0 otherwise; determine the expressive limitations before selecting an architecture. Finite integer domains differ from exact indicator targets on continuous domains.
4. Odd/even classifier on scalar integer inputs: more complicated alternating decision regions than an affine output can represent; finite-domain nonlinear approximations differ from exact parity over all integers.
5. XOR as a classic nonlinearly separable task. Consider width, depth, and activation separately, rather than assuming every failure is due solely to insufficient neuron count.
6. Optional demonstration of symmetry breaking, with a zero-initialized single neuron contrasted with identical versus distinct hidden neurons.

Q&R: get the smallest experiment working before expanding the lesson.
