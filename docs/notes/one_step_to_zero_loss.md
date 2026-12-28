# One step to zero loss. What did the neuron learn?

*PPNN · Optional geometry note · 2026-12-28*

> If our neural network can achieve zero training loss in a single update, why do we need another training example?

Stay with the repeated pair $(8,8)$ from the [bounce experiment](experimental_progression.md#only-then-introduce-the-learning-rate). Set the RAND sequence aside. On the laminated sheets we have one input, one identity neuron and two independently adjustable parameters, $\theta=(w,b)$.

## Turn the parabola sideways

The graph of $J=\tfrac12 r^2$ has one bottom at $r=0$. Now look down on the **parameter plane**. Which pairs of marker entries for $w$ and $b$ would put us at that bottom?

$$
J(w,b)=\tfrac12(8w+b-8)^2,
\qquad J=0\iff 8w+b=8.
$$

An entire line of them. The graph of $J$ over the parameter plane is a parabolic trough. We can walk along its floor and change both parameters without changing the prediction on this example.

![The shortest step from the origin meets the line of zero loss at a right angle. Doubling that step reflects the origin across the line. The copy rule is a different point on the same line.](../images/PPNN-projection.png)

The teal point and the purple point both pass the test on the sheet. Only the purple point gives the rule we intended to teach.

## What the right angle tells us

Write the ordered pair of parameters as a column and put a constant input beside $x$ to account for the bias.

$$
\boldsymbol\theta=\begin{pmatrix}w\\b\end{pmatrix},
\qquad
\mathbf u=\begin{pmatrix}x\\1\end{pmatrix},
\qquad
r=\mathbf u^\mathsf{T}\boldsymbol\theta-y.
$$

The [hand-worked derivatives](figuring_out_backpropagation_mathematically.md) say that $\nabla J=r\mathbf u$. The vector $\mathbf u$ is perpendicular to the line of exact fits. The gradient therefore points along the one direction that takes us straight across the trough.

How far should we go? Write the proposed point as $\boldsymbol\theta-\alpha\mathbf u$. To land on the line, its residual must vanish.

$$
0=\mathbf u^\mathsf{T}(\boldsymbol\theta-\alpha\mathbf u)-y
=r-\alpha\,\mathbf u^\mathsf{T}\mathbf u.
$$

Solving for $\alpha$ gives the **orthogonal projection** from any starting point onto the fit line.

$$
\boxed{
P(\boldsymbol\theta)=\boldsymbol\theta-
\frac{\mathbf u^\mathsf{T}\boldsymbol\theta-y}
     {\mathbf u^\mathsf{T}\mathbf u}\,\mathbf u
}
$$

Compare this with a gradient step. The required learning rate is $\eta_\star=1/(\mathbf u^\mathsf{T}\mathbf u)=1/(x^2+1)$. The residual already supplies the sign and the scale of the miss.

Projecting onto the solution hyperplane for one equation at a time is also the basic operation in the **Kaczmarz method** for linear systems. See [Strohmer and Vershynin, *A randomized Kaczmarz algorithm with exponential convergence*](https://arxiv.org/abs/math/0702226).

## Twice the step is a reflection

Put a finger at the origin in the diagram. Move to the teal point, then continue the same distance in the same direction. You land at the red point. The fit line is the perpendicular bisector of that trip.

| Learning rate for this pair | What happens on the diagram |
| --- | --- |
| $0$ | Stay at the starting point. |
| $1/130$ | Go halfway to the line. |
| $1/65$ | Land on the line. |
| $2/65$ | Reflect across the line. |
| $1$ | Overshoot far beyond the reflected point. |

The reflection is $R(\boldsymbol\theta)=2P(\boldsymbol\theta)-\boldsymbol\theta$. Repeating it across the **same** line gives $R(R(\boldsymbol\theta))=\boldsymbol\theta$. That explains the two-point bounce in exact arithmetic. The loss stays constant while the signed residual alternates. A loss-only plot hides the motion.

Try those settings in the [offline explorer](../interactive/PPNN-bounces.html). Download the raw HTML file and open it locally.

## Two normal modes and one curvature

The Hessian is constant for this quadratic.

$$
H=\mathbf u\mathbf u^\mathsf{T}
=\begin{pmatrix}x^2&x\\x&1\end{pmatrix}.
$$

| Direction in the parameter plane | Hessian eigenvalue | Motion |
| --- | --- | --- |
| $(1,-x)$ | $0$ | Along the trough |
| $(x,1)$ | $x^2+1$ | Across the trough |

For the repeated pair the only nonzero eigenvalue is $65$. That is where the denominator came from. A step with $\eta_\star=1/65$ removes the entire error in the curved direction and leaves the flat direction alone.

Three ways of choosing the step agree here.

- **Exact line search.** Minimize $J$ along the downhill ray. That ray meets the floor at the nearest fit whenever the starting residual is nonzero.
- **Orthogonal projection.** Find the smallest Euclidean displacement that satisfies the equation.
- **Minimum-norm Newton step.** The flat direction makes $H$ singular. Solve $H\Delta\boldsymbol\theta=-\nabla J$ with the Moore–Penrose pseudoinverse. Since $\mathbf u$ is an eigenvector with eigenvalue $x^2+1$, the step is

$$
\Delta\boldsymbol\theta=-H^+\nabla J
=-\frac{r}{x^2+1}\mathbf u.
$$

For a quadratic with several distinct positive eigenvalues, each active mode would need its own reciprocal eigenvalue to remove its error in one gradient step. An exact line search can still find the best point along that line, but the line may miss the minimum. In a nonlinear network the Hessian can also change from point to point. Accounting for curvature without forming and solving a full Hessian system motivates methods such as quasi-Newton optimization and preconditioning.

## Why another example?

Starting from the origin, the two marked solutions are

$$
\boldsymbol\theta_{\mathrm{nearest}}=
\begin{pmatrix}64/65\\8/65\end{pmatrix},
\qquad
\boldsymbol\theta_{\mathrm{copy}}=
\begin{pmatrix}1\\0\end{pmatrix}.
$$

The first fits this pair with the smallest Euclidean parameter norm. The second copies **every** input. Our single observation cannot distinguish them. The starting point and the geometry of the update selected one of many equally good fits. This is an example of **implicit bias** in optimization, distinct from the neuron’s bias parameter $b$.

Remember [the metric and the raised index](which_way_gets_us_closer.md#how-are-we-measuring-step-length)? Change the metric and the nearest point can move along the same line of minima. The training example and its loss function have stayed exactly the same.

**Back to the sheets.** What information could a different input provide that another perfect repetition of this pair never could?
