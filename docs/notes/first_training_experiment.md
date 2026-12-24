# First hand-worked PPNN experiment: identity regression

**Checkpoint:** 2026-12-24 (Mountain Time)  
**Status:** Design choices confirmed; training results not yet recorded.

## First-run choices

- Architecture: one scalar input, one neuron, one scalar output.
- Task: copy the input, \(y=x\).
- Preactivation: \(z=wx+b\); activation \(g(z)=z\). Dave plans to retain identity activations initially, and introduce nonlinear activations by the XOR experiment (or when an earlier exploratory failure motivates them).
- Initialization: \(w=b=0\), from deliberately selected book-table RAND row 00031. See [random-digit sampling notes](random_digit_sampling.md) for historical provenance and the optional sampling-theory excursion.
- Per-example loss: \(\ell^i=\tfrac12(\hat y^i-y^i)^2\); cost \(J=\frac1m\sum_i\ell^i\). Residual convention: prediction minus target.
- Initial learning rate: **\(\eta=1\)**, deliberately chosen by Dave for pedagogical simplicity. This replaces the historical \(\eta=0.01\) as the initial choice for this experiment, not as a general recommendation.
- Batch size: **not yet finalized**. Dave's initial preference was updating after every example; recommendation is to begin with that method and compare against full-batch updates later if worthwhile. Dataset, order, stopping criterion, and results remain to be established.
- Use at least two distinct inputs when the objective is to identify both \(w\) and \(b\). A single input-target pair does not specify both parameters uniquely.

Do not compute or record numerical parameter updates on Dave's behalf before he performs the first hand-worked run.

## Optional teaching notes

### Batch size and update timing

For a batch \(B\) of \(m_B\) examples, use the same parameters for all batch gradients, average them, then update once:

\[
\theta_{t+1}=\theta_t-\frac{\eta}{m_B}\sum_{i\in B}\nabla_\theta\ell^i(\theta_t).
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

### Proposed future exercises (not committed requirements)

1. One-neuron copy-input regression and other affine targets.
2. Several one-neuron layers; two-input/one-output model, possibly with one or two hidden layers. With identity activations, all affine layers compose to a single affine map, regardless of depth/width. Known failures can introduce nonlinearity.
3. Secret-number classifier: output 1 only for Dave's chosen number and 0 otherwise; determine the expressive limitations before selecting an architecture. Finite integer domains differ from exact indicator targets on continuous domains.
4. Odd/even classifier on scalar integer inputs: more complicated alternating decision regions than an affine output can represent; finite-domain nonlinear approximations differ from exact parity over all integers.
5. XOR as a classic nonlinearly separable task. Consider width, depth, and activation separately, rather than assuming every failure is due solely to insufficient neuron count.
6. Optional demonstration of symmetry breaking, with a zero-initialized single neuron contrasted with identical versus distinct hidden neurons.

Q&R: get the smallest experiment working before expanding the lesson.
