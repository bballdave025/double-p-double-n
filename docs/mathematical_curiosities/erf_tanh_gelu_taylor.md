# The error function, tanh, and the GELU approximation

*December 26–27, 2026 (Mountain Time). The final mathematical excursion
before Dave returned to hand-worked backpropagation.*

Dave remembered that the GELU approximation involved a hyperbolic tangent
and a Taylor expansion. The Taylor calculation below explains the
shape and approximate cubic coefficient; it is not a claim to reproduce
the authors' exact coefficient-selection procedure.

## Exact GELU and the error function

$$
\operatorname{GELU}(x)=x\Phi(x)
=\frac{x}{2}\left[1+\operatorname{erf}(x/\sqrt2)\right].
$$

The familiar tanh approximation presented by Hendrycks and Gimpel is

$$
\boxed{
\operatorname{GELU}(x)\approx
\frac{x}{2}\left[
1+\tanh\left(\sqrt{\frac2\pi}
\left(x+0.044715x^3\right)\right)
\right].
}
$$

## Derive the local Taylor match

Start with

$$
\operatorname{erf}(u)=\frac2{\sqrt\pi}\int_0^u e^{-t^2}\,dt.
$$

Expand the exponential and integrate term by term (its power series
converges uniformly on every bounded interval):

$$
\operatorname{erf}(u)=
\frac2{\sqrt\pi}\sum_{n=0}^{\infty}
\frac{(-1)^n u^{2n+1}}{n!(2n+1)}
=\frac2{\sqrt\pi}
\left(u-\frac{u^3}{3}+\frac{u^5}{10}
-\frac{u^7}{42}+\cdots\right).
$$

After substituting $u=x/\sqrt2$,

$$
\operatorname{erf}(x/\sqrt2)
=\sqrt{\frac2\pi}
\left(x-\frac{x^3}{6}+\frac{x^5}{40}
-\frac{x^7}{336}+\cdots\right).
$$

Since $\tanh v=v-v^3/3+2v^5/15+O(v^7)$ near zero,
try $\tanh(a(x+cx^3))$. Both this odd function and erf are
monotone sigmoidal curves for $a,c>0$, with symmetric saturation
at $\pm1$.

$$
\tanh(a(x+cx^3))=
ax+\left(ac-\frac{a^3}{3}\right)x^3+O(x^5).
$$

Matching the linear and cubic coefficients to the scaled erf gives

$$
a=\sqrt{\frac2\pi},\qquad
ac-\frac{a^3}{3}=-\frac{a}{6}.
$$

Therefore

$$
\boxed{c=\frac{a^2}{3}-\frac16
=\frac{2}{3\pi}-\frac16\approx0.0455399.}
$$

| Coefficient selection | Cubic coefficient |
| --- | ---: |
| Local Taylor matching about zero | 0.0455399 |
| Published GELU tanh approximation | 0.044715 |

The difference matters: the local match gives agreement through cubic
order for erf (error $O(x^5)$ near zero, or $O(x^6)$ for GELU).
The published approximation uses a slightly different coefficient,
and the source does not establish its precise fitting procedure.
Do not conflate local Taylor matching with optimization over a wider range.
Using tanh itself, rather than truncating its Taylor series as a
polynomial, also retains the correct saturated limits at infinity.

## Full circle: the sigmoid and Swish

The authors also describe the simpler approximation

$$
\operatorname{GELU}(x)\approx x\sigma(1.702x),
$$

which is Swish at steepness 1.702. The authors' repository describes
the tanh approximation as more accurate than the sigmoid approximation.
Exact mathematical forms and numerical approximations should be
distinguished when implementing GELU.

## References and related notes

- Dan Hendrycks and Kevin Gimpel (2016), [Gaussian Error Linear Units (GELUs)](https://arxiv.org/abs/1606.08415).
- [Authors' GELU implementation and approximation discussion](https://github.com/hendrycks/GELUs#gelu-approximations).
- [Smooth ReLU alternatives and self-normalizing activations](smooth_relu_and_self_normalization.md).
- [The sigmoid in physics and Fourier space](sigmoid_in_physics.md).
- [From Softplus to the Dirac delta](softplus_to_dirac_delta.md).

This derivation is optional mathematical enrichment, not a step in the
physical PPNN experiment. No numerical backpropagation or parameter
updates are performed.
