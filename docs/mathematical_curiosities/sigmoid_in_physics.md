# The sigmoid in physics and Fourier space

*Mathematical curiosities, December 26, 2026 (Mountain Time).*

Dave prefers the representation

$$
\boxed{\sigma(z)=\frac{e^z}{1+e^z}}
$$

over the reciprocal form $1/(1+e^{-z})$. He wondered whether this came
from hyperbolic functions, ODEs, Fourier analysis, statistical mechanics,
thermodynamics or a preference for the same exponent in numerator and
denominator. The discussion identifies mathematical reasons for that
preference, not a claim about its actual psychological origin.

## Hyperbolic functions and symmetry

$$
\sinh z=\frac{e^z-e^{-z}}{2},\quad
\cosh z=\frac{e^z+e^{-z}}{2},\quad
\tanh z=\frac{e^{2z}-1}{e^{2z}+1}.
$$

Immediately,

$$
\sigma(z)=\tfrac12(1+\tanh(z/2))
=\frac{e^{z/2}}{2\cosh(z/2)}.
$$

The sigmoid obeys $\sigma(z)+\sigma(-z)=1$, including at zero.
The sign in the exponent is a matter of representation; the exponent's
value $z$ itself can be negative.

## ODEs and logistic growth

The logistic ODE $dy/dz=ky(1-y)$ on $0<y<1$ separates:

$$
\frac{dy}{y(1-y)}=k\,dz,
\qquad
\ln\frac{y}{1-y}=kz+C.
$$

Then for $A=e^C>0$,

$$
y=\frac{Ae^{kz}}{1+Ae^{kz}}.
$$

This directly produces Dave's preferred form. The constant solutions
$y=0$ and $y=1$ were excluded by separation. The sigmoid and tanh obey
$\sigma'=\sigma(1-\sigma)$ and $(\tanh)'=1-\tanh^2$, respectively:
both are special Riccati equations.

## Statistical mechanics: two states, one normalized weight

For two nondegenerate states with energies $E_0,E_1$, at temperature
$T>0$ in canonical equilibrium, let $\beta=1/(k_BT)$.

$$
Z=e^{-\beta E_0}+e^{-\beta E_1},\qquad
P_1=\frac{e^{-\beta E_1}}{Z}.
$$

Factoring out the weight of state zero and setting
$z=-\beta(E_1-E_0)$ gives $P_1=\sigma(z)$. The preferred expression
exhibits a statistical weight divided by a partition function.
Degeneracy would introduce multiplicities in the statistical weights.

### Fermi–Dirac occupation

For ideal fermionic occupation of a single-particle energy level in
grand-canonical equilibrium,

$$
f(E)=\frac{1}{1+e^{\beta(E-\mu)}}
=\sigma(\beta(\mu-E)).
$$

For fixed chemical potential $\mu$, as $T\to0^+$ the distribution tends
to $H(\mu-E)$, with value $1/2$ at $E=\mu$ for every finite temperature.
The inverse temperature is the steepness in energy space:

$$
-\frac{\partial f}{\partial E}
=\frac{\beta}{4}\operatorname{sech}^2(\beta(E-\mu)/2)
\xrightarrow{\mathcal D'}\delta(E-\mu).
$$

The derivative has unit mass over the full real energy axis. This anchors
the delta-sequence discussion in low-temperature Fermi-surface physics.
If $\mu$ depends on temperature, the position of the limiting step
requires its own limiting analysis.

### Spin in a magnetic field

For a simple independent two-state magnetic moment with energies
$-mB,+mB$, take the dimensionless orientation $s\in\{-1,+1\}$ and
$m>0$. Then

$$
Z=2\cosh(\beta m B),
\quad
P_+=\sigma(2\beta m B),
\quad
\langle s\rangle=P_+-P_-=\tanh(\beta m B).
$$

Here $+$ denotes the orientation with energy $-mB$ (lower energy for
$B>0$). These are the same normalized exponential weights again.

## Softmax as a partition function

For $N$ logits $z^j$ with temperature $\tau>0$,

$$
a^i=\frac{\exp(z^i/\tau)}
{\displaystyle\sum_{j=0}^{N-1}\exp(z^j/\tau)}.
$$

The superscripts label components in the chosen class coordinates;
normalization uses an explicit sum, not an Einstein contraction of
an upper index alone. Softmax depends on the chosen class coordinates.
For two logits $(0,z)$ and $\tau=1$, $a^1=\sigma(z)$ and
$a^0=1-\sigma(z)$. More generally the sigmoid argument is the difference
of the logits divided by $\tau$.

The partition-function analogy is mathematical: logits need not be
physical energies. Softmax temperature controls the distribution's
sharpness. A tie at the largest logit shares mass among tied maxima in
the zero-temperature limit.

## Fourier analysis

Use the angular-frequency convention

$$
\widetilde f(\omega)=\int_{\mathbb R}f(x)e^{-i\omega x}\,dx,\qquad
f(x)=\frac{1}{2\pi}\int_{\mathbb R}\widetilde f(\omega)e^{i\omega x}\,d\omega.
$$

With the appropriate distributional interpretations,

$$
\mathcal F\{\delta\}=1,\qquad
\mathcal F\{H\}=\pi\delta(\omega)+\operatorname{PV}\frac1{i\omega}.
$$

The second formula follows, for example, by regularizing $H(x)$ with
$e^{-\epsilon x}H(x)$ for $\epsilon>0$; its transform is
$(\epsilon+i\omega)^{-1}$, with the stated distributional limit.
Under symmetric Fourier inversion at an appropriate jump, the
reconstructed value is the average of the one-sided limits, hence
$1/2$ at the symmetric step. This convention does not impose a unique
point value on the distribution itself.

For the centered logistic $\sigma_k(x)=\sigma(kx)$, the Fourier transform
of its ordinary derivative has a particularly nice form:

$$
\boxed{
\mathcal F\{\sigma'_k\}(\omega)
=\frac{\pi\omega/k}{\sinh(\pi\omega/k)}
}
$$

One verification: substituting $v=e^{kx}$ into the Fourier integral
gives $\int_0^\infty v^{-i\omega/k}(1+v)^{-2}\,dv
=B(1-i\omega/k,1+i\omega/k)$, where $B$ is the beta function.
The gamma reflection identity reduces this to the displayed formula.
At zero frequency the continuous extension is one, consistent with
unit mass. For fixed $\omega$ as $k\to\infty$, the ratio tends to one
because $\sinh u/u\to1$. This agrees with the distributional limit
$\sigma_k'\to\delta$. Translating the center to $x_0$ adds the Fourier
phase $e^{-i\omega x_0}$.

## Numerical representations

Both standard sigmoid expressions are algebraically equivalent but
evaluating a very large positive exponential can overflow. A stable
floating-point branch uses

$$
\sigma(z)=
\begin{cases}
1/(1+e^{-z}),&z\ge0,\\
e^z/(1+e^z),&z<0.
\end{cases}
$$

This avoids evaluating an exponential with a large positive argument.
It does not eliminate finite-precision rounding to exact zero or one.

The positive-exponent form is our preferred pedagogical definition.
See [From Softplus to the Dirac delta](softplus_to_dirac_delta.md) for
smooth activation limits and localized wave packets.
