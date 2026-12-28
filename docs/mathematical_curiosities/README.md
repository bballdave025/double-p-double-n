# Mathematical curiosities — the nerdy side of PPNN

A little gallery for equations worth framing, separate from the step-by-step
physical exercises.

## The fully annotated affine operation

- [Framed equation](fully_annotated_affine.md) — deliberately displayed by itself.
- [Standalone LaTeX source](fully_annotated_affine.tex) — for typesetting a
  vector PDF that can be enlarged without loss of resolution. Requires a
  LaTeX installation with the `standalone` class and `amsmath`. Run
  `pdflatex fully_annotated_affine.tex`.

### Companion notation placard

| Symbol or index | Purpose |
| --- | --- |
| $i,j,k$ | Tensor component indices |
| $(l)$ as a subscript | Network layer |
| $s$ in square brackets | Training-example identifier |
| $t$ | Parameter-update iteration |

The screenshot's four rows distinguish **four indexing roles**, even though the
original introductory sentence counted three.

$$
x^i_{(0)}[s]
\qquad
w^j{}_{i\,(1)}(t)
\qquad
z^j_{(1)}[s;t]
\qquad
b^j_{(1)}(t)
$$

The input belongs to example $s$, and the weights and biases belong to the
parameter state at iteration $t$. The preactivation depends on both. The
weights and biases are shared across examples evaluated at the same parameter
state. Only the repeated upper/lower component index $i$ is implicitly summed;
$j$ remains free in every additive term. Layer, example, and iteration labels
are not tensor contractions.

This is the first-layer equation, not a general hidden-layer formula; the
latter replaces the input by the preceding layer's activation, which itself
can depend on both $s$ and $t$.

See the project's [notation conventions](../notes/first_training_experiment.md#ppnn-component-indices-layer-labels-and-parameter-space)
and [forward-propagation experiment](../notes/figuring_out_forward_propagation_mathematically.md).

### Provenance

Dave selected two screenshots of the December 2026 PPNN notation discussion
while walking Thor. The mathematical content has been cleanly re-typeset
rather than committing screenshots of the phone interface and chat composer.
The original screenshots remain source material; no numerical backward pass
is performed here.

## Smooth activations and their distributional limits

- [Framed diagram](activation_limits_and_derivatives.md) — differentiation downward, steepness limits to the right.
- [Standalone LaTeX source](activation_limits_and_derivatives.tex) — compile with a complete LaTeX installation using `pdflatex activation_limits_and_derivatives.tex`.

## Optional mathematical-physics excursions

- [From Softplus to the Dirac delta](softplus_to_dirac_delta.md) — Dave's independent smooth-ReLU exploration, uniform approximation, Heaviside, delta sequences, wave packets, and saturation.
- [The sigmoid in physics and Fourier space](sigmoid_in_physics.md) — hyperbolic functions, logistic ODE, Boltzmann and Fermi–Dirac weights, paramagnetism, softmax, Fourier transform and numerical stability.
- [Vectors, covectors, and the neuron in bra–ket notation](vectors_covectors_and_bra_ket.md) — duality, geometric versus computational tensors, Dirac notation and the forward/reverse differentiation distinction.

- [Smooth ReLU alternatives and self-normalizing activations](smooth_relu_and_self_normalization.md) — follow-up on Swish/SiLU, GELU, SELU and stable activation moments, with original papers.

- [The error function, tanh, and the GELU approximation](erf_tanh_gelu_taylor.md) — Taylor matching, the published cubic coefficient, and the Swish approximation.

These notes preserve the December 26, 2026 discussion as optional excursions, not prerequisites or worked solutions for the current physical experiment.
