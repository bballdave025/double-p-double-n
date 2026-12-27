# From Softplus to the Dirac delta

*Mathematical curiosities, December 26, 2026 (Mountain Time). Optional
mathematical-physics excursion; not a prerequisite for the first PPNN
backpropagation exercise.*

## Motivation and provenance

Dave recalled independently exploring smooth approximations to a rectified
linear function during an idle AGI-DS production task-queue period. He
presented Google Search AI Mode with desired mathematical properties and
his own unsuccessful candidate functions, without explicitly mentioning
machine learning or ReLU, even though ReLU motivated the problem. He
considered splines, then explored exponential constructions and rediscovered
Softplus and another similar function. The exact earlier candidates and
the other function have not yet been recovered; do not attribute any
particular alternative below to that discussion without evidence.

This is a useful example of approaching an activation as a mathematical
object rather than choosing from a catalog of ML functions.

## A smooth family and its derivatives

For real $x$, center $x_0$ and steepness $k>0$, let $u=x-x_0$. Define

$$
S_k(u)=\frac{1}{k}\ln(1+e^{ku}),
\qquad
\sigma_k(u)=\frac{e^{ku}}{1+e^{ku}}.
$$

Dave prefers the positive-sign exponent form of the logistic sigmoid.
The alternative expression $(1+e^{-ku})^{-1}$ is exactly equivalent.
Both functions are smooth for finite $k$.

$$
\frac{dS_k}{du}=\sigma_k(u),
\qquad
\frac{d^2 S_k}{du^2}=\sigma_k'(u)
=k\sigma_k(u)[1-\sigma_k(u)]
=\frac{k}{4}\operatorname{sech}^2(ku/2).
$$

The stable Softplus identity is

$$
S_k(u)=\max(0,u)+\frac1k\ln(1+e^{-k|u|}).
$$

Consequently $0\le S_k(u)-\max(0,u)\le \ln 2/k$ everywhere:
Softplus converges uniformly to ReLU, even on the whole real line. The
upper bound is attained at zero.

For a genuinely different smooth approximation, consider

$$
R_\epsilon(u)=\tfrac12(u+\sqrt{u^2+\epsilon^2}),\qquad\epsilon>0.
$$

Its error relative to ReLU is nonnegative and at most $\epsilon/2$.
This square-root smoothing is an additional candidate for comparison,
not an identification of Dave's other rediscovered function. Smooth
splines are another possible route; the exponential construction is
especially elegant because differentiating gives the logistic sigmoid.

## The limiting family

$$
\boxed{
\begin{array}{ccc}
S_k(u)&\xrightarrow{k\to\infty}&\operatorname{ReLU}(u)\\
{\scriptstyle d/du}\downarrow&&\downarrow{\scriptstyle d/du}\\
\sigma_k(u)&\xrightarrow{k\to\infty}&H(u)\\
{\scriptstyle d/du}\downarrow&&\downarrow{\scriptstyle d/du}\\
\sigma'_k(u)&\xrightarrow[k\to\infty]{\mathcal D'}&\delta(u)
\end{array}
}
$$

The upper limit is uniform; the middle limit is pointwise with the
symmetric convention $H(0)=1/2$ (and also distributionally); the bottom
limit is distributional. The derivatives in the right column are
distributional. ReLU is continuous with a kink, not a jump discontinuity.
Heaviside is discontinuous at zero. Other choices for its value at zero
do not change its distributional derivative.

## Why the derivative becomes a delta

The steepened sigmoid derivative is nonnegative and has peak $k/4$ at
zero. Its total mass is independent of steepness:

$$
\int_{\mathbb R}\sigma'_k(u)\,du
=\sigma_k(+\infty)-\sigma_k(-\infty)=1.
$$

For a smooth compactly supported test function $\varphi$,

$$
\begin{aligned}
\int_{\mathbb R}\sigma'_k(x-x_0)\varphi(x)\,dx
&=\int_{\mathbb R}\sigma'_1(v)\varphi(x_0+v/k)\,dv\\
&\longrightarrow\varphi(x_0).
\end{aligned}
$$

Here $v=k(x-x_0)$ and dominated convergence applies since $\sigma'_1$
is integrable and $\varphi$ is bounded. This is exactly the defining
action of $\delta(x-x_0)$. The familiar picture of zero away from $x_0$,
an infinite spike at $x_0$ and unit integral is a useful mnemonic,
not a definition as an ordinary real-valued function.

Distributionally,

$$
\frac{dH(x-x_0)}{dx}=\delta(x-x_0),
\qquad
\frac{d^2}{dx^2}\operatorname{ReLU}(x-x_0)=\delta(x-x_0).
$$

## Wave packets and probability density

A second delta sequence is the normalized Gaussian

$$
\rho_\epsilon(x)=\frac{1}{\sqrt{2\pi}\epsilon}
  e^{-(x-x_0)^2/(2\epsilon^2)}.
$$

Its integral is one, and as $\epsilon\to0^+$ it approaches the
delta distribution. A normalized quantum wave packet can have
$|\psi_\epsilon(x)|^2=\rho_\epsilon(x)$, illustrating increasingly
sharp position localization. The limiting probability density is a
delta; the wavefunction amplitude is a distinct mathematical object.
An ideal position eigenket is a generalized state, not a normalizable
$L^2$ wavefunction. The limiting construction is not by itself a
dynamical theory of measurement or wavefunction collapse.

For these packets $\Delta x=\epsilon$; the uncertainty relation
$\Delta x\,\Delta p\ge\hbar/2$ requires increasingly large momentum
uncertainty as localization increases.

## What this means for PPNN

For finite steepness, the sigmoid has a useful ordinary derivative,
but increased steepness narrows the region where a substantial
gradient is available. Saturation is small derivative, not necessarily
small activation. A distribution such as the delta is not an ordinary
gradient that can simply be used for standard backpropagation at a jump.

See [sigmoid in physics and Fourier space](sigmoid_in_physics.md) for
the hyperbolic, thermodynamic, statistical and spectral connections.
See also the [original tutorial excursion](../notes/first_training_experiment.md#optional-mathematical-physics-excursion-sigmoid-step-and-dirac-delta).

No numerical gradients or parameter updates for Dave's physical
one-neuron experiment are calculated here.
