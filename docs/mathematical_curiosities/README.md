# Mathematical curiosities — the nerdy side of PPNN

A little gallery for equations worth framing, separate from the step-by-step
physical exercises.

## The fully annotated affine operation

- [Framed equation](fully_annotated_affine.md) — deliberately displayed by itself.
- [Standalone LaTeX source](fully_annotated_affine.tex) — for typesetting a
  vector PDF that can be enlarged without loss of resolution. Requires a
  LaTeX installation with the \`standalone\` class and \`amsmath\`. Run
  \`pdflatex fully_annotated_affine.tex\`.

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
