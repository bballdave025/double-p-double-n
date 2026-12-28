# Smooth ReLU alternatives and self-normalizing activations

*Follow-up to the December 26, 2026 mathematical excursions.*

Dave clarified that the other smooth function he rediscovered was not the
square-root smoothing. He recalled Swish or SELU, the shape of GELU, and
a discussion of activation statistics remaining stable through layers
despite changes in weights. The original Google AI Mode dialogue is not
available here; these are candidate identifications rather than a
confirmed historical reconstruction.

## Swish / SiLU: the sigmoid as a smooth gate

For positive steepness $\beta$,

$$
\operatorname{Swish}_\beta(x)=x\sigma(\beta x).
$$

The usual SiLU is the unit-steepness case. As $\beta\to\infty$,

$$
x\sigma(\beta x)\longrightarrow xH(x)=\operatorname{ReLU}(x).
$$

This actually converges uniformly: setting $u=\beta|x|$, the absolute
error is $u/[\beta(1+e^u)]\le 1/(e\beta)$. The finite-steepness function
has a small negative dip and is not monotonic on the entire real line.
Unlike Softplus, it is zero at the origin and can return negative values.
This is a strong candidate for the other family Dave remembers.

## GELU: the Gaussian CDF as a smooth gate

Let $\Phi$ be the standard normal cumulative distribution function.

$$
\operatorname{GELU}(x)=x\Phi(x)
=\frac{x}{2}\left[1+\operatorname{erf}\left(\frac{x}{\sqrt2}\right)\right].
$$

A variable-steepness extension $G_k(x)=x\Phi(kx)$ also converges to
ReLU as $k\to\infty$, since $\Phi(kx)$ approaches the symmetric step.
At ordinary unit steepness, GELU shares Swish's small nonmonotonic
negative dip. It replaces the logistic CDF gate with a Gaussian CDF
gate. Note the connection to the [Gaussian delta sequence](softplus_to_dirac_delta.md):
the derivative of the Gaussian CDF is the Gaussian probability density.

Both smooth gates therefore fit the same pattern:

$$
\operatorname{ReLU}(x)=xH(x),
\quad
\operatorname{Swish}_k(x)=x\sigma(kx),
\quad
G_k(x)=x\Phi(kx).
$$

Softplus, by contrast, approaches ReLU by integrating the smooth
logistic gate, rather than multiplying it by $x$.

For the tanh and sigmoid approximations to GELU, including a derivation
of the local Taylor-matched cubic coefficient, see [The error function,
tanh, and the GELU approximation](erf_tanh_gelu_taylor.md).

## SELU: a different motivation, self-normalization

The scaled exponential linear unit is

$$
\operatorname{SELU}(x)=\lambda\begin{cases}
x,&x>0,\\
\alpha(e^x-1),&x\le 0,
\end{cases}
$$

with $\lambda\approx1.0507$ and $\alpha\approx1.6733$ in the original
self-normalizing network construction. It is continuous and has
unequal one-sided derivatives at zero for these constants; it is
not a globally differentiable smooth ReLU approximation as defined.

The original paper studies a mapping from one layer's activation
mean and variance to the next layer's moments. For appropriately
initialized feedforward networks and its assumptions on input
statistics, weights, and architecture, the mapping has an attracting
fixed point near $(\mu,\nu)=(0,1)$. The proof allows bounded departures
from the ideal weight sums and squared sums. Weight parameters can
change while activation moments remain relatively stable, not
arbitrarily large weight changes with a universal guarantee.

If independent inputs have common mean $\mu$ and variance $\nu$,
then an affine preactivation with weights $w_i$ and bias $b$ has

$$
\mathbb E[z]=\mu\sum_iw_i+b,\qquad
\operatorname{Var}(z)=\nu\sum_iw_i^2.
$$

Self-normalization concerns the moments of the resulting nonlinear
activations; it does not assert that full probability distributions
are invariant or that every gradient is bounded. Unlike explicit
batch or layer normalization, it seeks stability through the choice
of activation and initialization. The precise assumptions matter.

## Original research references

- Ramachandran, Zoph, and Le (2017), [Searching for Activation Functions](https://arxiv.org/abs/1710.05941).
- Hendrycks and Gimpel (2016), [Gaussian Error Linear Units (GELUs)](https://arxiv.org/abs/1606.08415).
- Klambauer, Unterthiner, Mayr, and Hochreiter (2017), [Self-Normalizing Neural Networks](https://arxiv.org/abs/1706.02515), particularly Section 2 of the [conference paper](https://proceedings.neurips.cc/paper_files/paper/2017/file/5d44ee6f2c3f71b73125876103c8f6c4-Paper.pdf).

These references and follow-up derivations are added in December 2026;
they are not claimed to be links transcribed from the original Kindle
notes. None is required before the next physical PPNN exercise.
