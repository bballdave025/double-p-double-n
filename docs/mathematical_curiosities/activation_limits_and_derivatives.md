# Smooth activations and their distributional limits

$$
\boxed{
\begin{array}{ccc}
S_k(x)&\xrightarrow{\;k\to\infty\;}&\operatorname{ReLU}(x)\\[4pt]
{\scriptstyle d/dx}\downarrow&&\downarrow{\scriptstyle d/dx}\\[4pt]
\sigma_k(x)&\xrightarrow{\;k\to\infty\;}&H(x)\\[4pt]
{\scriptstyle d/dx}\downarrow&&\downarrow{\scriptstyle d/dx}\\[4pt]
\sigma_k'(x)&\xrightarrow[k\to\infty]{\;\mathcal D'\;}&\delta(x)
\end{array}
}
$$

*Differentiate downward. Take the steepness limit to the right.*

The upper horizontal limit is uniform, the middle is pointwise with $H(0)=1/2$ and distributional, and the lower is distributional. The right-hand derivatives are distributional; the left-hand derivatives are classical. Here $S_k(x)=k^{-1}\ln(1+e^{kx})$ and $\sigma_k(x)=e^{kx}/(1+e^{kx})$, for $k>0$.
