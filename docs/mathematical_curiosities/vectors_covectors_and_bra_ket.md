# Vectors, covectors, and the neuron in bra–ket notation

*Mathematical curiosities, December 26, 2026 (Mountain Time).*

Dave jokingly favors contravariant vectors as the only "real" vectors,
while appreciating that covectors are vectors in their dual space.
His physics intuition brings Dirac's bra–ket notation naturally into
the PPNN discussion.

## Dual spaces and observables

For a finite-dimensional real vector space $V$,

$$
v\in V,\qquad
\omega\in V^*=\operatorname{Hom}(V,\mathbb R),
\qquad
\omega(v)=\omega_i v^i.
$$

A covector acts linearly on a vector. A nondegenerate metric identifies
$V$ with $V^*$, but the dual pairing itself needs no metric.
Under a basis change, vector and covector components obey inverse
transformation laws, leaving their pairing invariant.

Physical observability is not restricted to contravariant quantities:
velocity is a vector, a temperature differential is a covector,
electromagnetic field strength is a two-form, stress-energy is a
rank-two tensor, and proper time is scalar. Measured components can
depend on the observer or chosen reference frame. In quantum mechanics
observables are represented by suitable self-adjoint operators, a
different use of the term "observable."

## Dirac notation

With a real orthonormal basis a column ket and a row bra give

$$
|x\rangle=
\begin{pmatrix}x^1\\x^2\\x^3\end{pmatrix},
\qquad
\langle w|=(w_1,w_2,w_3),
\qquad
\langle w|x\rangle=w_i x^i.
$$

For general bases, use the corresponding dual basis; a bra need not
be the row transpose of vector coordinates unless the appropriate
metric identification is made. In a complex Hilbert space with the
physics convention the bra associated to a ket is its Hermitian
adjoint: the ket-to-bra correspondence is conjugate-linear, whereas the
functional $\langle v|$ is linear in the ket on which it acts.

## One neuron and an entire layer

A real affine neuron may be written

$$
\boxed{z=\langle w|x\rangle+b}.
$$

For adjacent layer spaces $V_{(l-1)}$ and $V_{(l)}$, the weights are
a linear map $W_{(l)}:V_{(l-1)}\to V_{(l)}$. Choose basis vectors
$|j\rangle_{(l)}$ in the output space and a dual basis in the input
space. Then

$$
W_{(l)}=w^j{}_{i\,(l)}|j\rangle_{(l)}\,{}_{(l-1)}\langle i|,
\qquad
|z\rangle_{(l)}=W_{(l)}|a\rangle_{(l-1)}+|b\rangle_{(l)}.
$$

This reproduces $z^j_{(l)}=w^j{}_{i\,(l)}a^i_{(l-1)}+b^j_{(l)}$.
The weight row for a fixed output unit acts as a covector on the input
space. These statements are linear-algebraic analogies using bra–ket
notation, not assertions that a neural network is a quantum system.
The [framed fully annotated affine operation](fully_annotated_affine.md)
makes example and parameter-update labels explicit.

## Tensors as arrays versus geometric tensors

A computational tensor is a multidimensional numerical array. A
geometric tensor has specified transformation laws with respect
to its underlying spaces. A weight matrix can represent a genuine
linear map, i.e. an element of $V_{(l)}\otimes V_{(l-1)}^*$.
That fact does not make an arbitrary componentwise activation
equivariant under arbitrary changes of neuron basis. ReLU and general
nonlinear coordinatewise activations are defined using preferred
neuron coordinates.

## An observation for the later backward pass

**Forward propagation pushes vectors forward; reverse-mode
differentiation pulls covectors backward.**

More precisely, if $F:V\to U$ is differentiable at $x$,
its tangent map sends perturbations forward,
$DF_x:T_xV\to T_{F(x)}U$, and its dual map pulls differentials back
from the output cotangent space to the input cotangent space.
The familiar transpose in real coordinate-based backpropagation
represents this dual map; gradients identified as vectors additionally
use a metric. The nonlinear forward map itself sends input points to
output points; the pushforward statement applies to its derivative.

Save the explicit pullback derivation and parameter derivatives for
Dave's own backpropagation exercise. No numerical gradients or
updates are calculated here.
