# Figuring out backpropagation, mathematically

*PPNN · One neuron · 2026-12-27 · Symbolic pass*

Start with the [forward pass](figuring_out_forward_propagation_mathematically.md) still on the laminated sheets and the green arrows from [Which way gets us closer?](which_way_gets_us_closer.md). Leave the numbers in their boxes. This time, follow the red arrows from right to left.

These are Dave’s hand-worked steps from BP pp. 0–4 and **A final Math & Notes**, typeset from the photographs. The last sheet poses a fair question about the whole exercise. Could we have skipped straight to the answer?

## BP p. 0 · From arrows to sensitivities

> Having established which directions would help us get closer, we now want to determine how sensitive the cost is to a change in each independently adjustable parameter.

The two choices are $w$ and $b$. Keep the example fixed. For the weight question, hold the bias fixed. For the bias question, hold the weight fixed.

The arrows recorded which way we wanted a value to move. A partial derivative tells us how the cost responds to a small increase in that value. Choosing how far to move comes later.

## BP p. 1 · Start at the cost

On the right-hand sheet, read the boxes in this order.

$$
J \longrightarrow \ell \longrightarrow \hat y
\longrightarrow a \longrightarrow z \longrightarrow (w,b)
$$

Here $J$ denotes the current batch objective. The batch contains one example and we take the mean loss without regularization, so $J=\ell$. The parallelogram gives the final activation its role as the prediction, $\hat y=a$. The trapezoid holds the fixed target $y$.

Dave’s first page follows those identifications back to the activation.

$$
\frac{\partial J}{\partial \ell}=1,
\qquad
\frac{\partial J}{\partial \hat y}
=\frac{\partial \ell}{\partial \hat y}
=\frac{\partial \ell}{\partial a}.
$$

$$
\frac{\partial \ell}{\partial a}
=\frac{\partial}{\partial a}\left[\frac12(a-y)^2\right]
=a-y.
$$

Write $\partial J/\partial a=a-y$ beside the activation box. The signed residual from the forward pass has turned up again. On the middle sheet the activation is the identity, so Dave also records $\partial J/\partial z=z-y$.

## BP p. 2 · “Let’s forget z for a second”

With $a=z=wx+b$, the short route reads

$$
\frac{\partial a}{\partial w}=x,
\qquad
\frac{\partial a}{\partial b}=1.
$$

The two questions on the left-hand sheet now share a piece of work from the right-hand sheet.

$$
\begin{aligned}
\frac{\partial J}{\partial w}
&=\frac{\partial J}{\partial a}\frac{\partial a}{\partial w}
=(a-y)x,\\
\frac{\partial J}{\partial b}
&=\frac{\partial J}{\partial a}\frac{\partial a}{\partial b}
=(a-y)\cdot 1.
\end{aligned}
$$

Point to the single place where you wrote $\partial J/\partial a$. You used it twice. On the original sheet, beside the two boxed results, Dave wrote **“MORE CHAIN COMING…”**

## BP p. 3 · Put the middle sheet back

Bring $z$ back into view. The route through the activation now has a visible place in both lines.

$$
\begin{aligned}
\frac{\partial J}{\partial w}
&=\frac{\partial J}{\partial a}
  \frac{\partial a}{\partial z}
  \frac{\partial z}{\partial w},\\
\frac{\partial J}{\partial b}
&=\frac{\partial J}{\partial a}
  \frac{\partial a}{\partial z}
  \frac{\partial z}{\partial b}.
\end{aligned}
$$

The factor $\partial a/\partial z$ is one because $g$ is the identity function. If we change the activation, we know exactly which piece of the diagram to revisit. That is worth a whole laminated sheet.

## BP p. 4 · “But why stop the fun there?”

Restore the prediction and the per-example loss as well. Read the two lines together and look for the first place they differ.

$$
\begin{aligned}
\frac{\partial J}{\partial w}
&=\frac{\partial J}{\partial\ell}
  \frac{\partial\ell}{\partial\hat y}
  \frac{\partial\hat y}{\partial a}
  \frac{\partial a}{\partial z}
  \frac{\partial z}{\partial w},\\
\frac{\partial J}{\partial b}
&=\frac{\partial J}{\partial\ell}
  \frac{\partial\ell}{\partial\hat y}
  \frac{\partial\hat y}{\partial a}
  \frac{\partial a}{\partial z}
  \frac{\partial z}{\partial b}.
\end{aligned}
$$

The final factor is where the two paths separate. Everything before it gives the same sensitivity at $z$.

**About those physicist’s cancellation marks.** On page 3 of the quick partial notes, Dave marks two whole factors as one. The mean of a single loss gives $J=\ell$, so $\partial J/\partial\ell=1$. The prediction copies the activation, so $\partial\hat y/\partial a=1$. Two boxes happening to contain the same number would be insufficient evidence. Dave leaves $\partial a/\partial z$ in both lines so we can see where the choice of activation enters.

> [!IMPORTANT]
> **Leibniz notation makes the chain rule look like cancellation. The chain rule is what justifies the apparent cancellation.**
>
> When following a computational graph, multiply derivatives along each path and add the contributions from all paths.

## A final Math & Notes

*“For this painfully step-by-step backprop.”*

> Why didn’t we just use

$$
J=\tfrac12(wx+b-y)^2=\tfrac12(wx+b-x)^2
$$

> Why?

We could have. For one neuron, that is a convenient way to check the work. The second equality uses the copy task, $y=x$. The first keeps the input and target in their separate roles.

The answer on the sheet unfolds in three stages.

**“Good habits.”** Keep the names of the intermediate quantities long enough to see what each contributes.

![Three inputs feed a larger network with four prediction and target pairs. The highlighted neuron receives several inputs and sends its activation to three other neurons.](../images/backprop_shared_activation.svg)

*Redrawing of Dave’s larger network on the final sheet. The teal highlight is added for this discussion.*

**“Hard to track.”** Put a finger on the filled circle. Looking right, several neurons use its output. Looking left, several connections helped produce it. If we expanded the whole objective and differentiated separately for each weight, how often would we revisit the same work?

At the bottom of the sheet Dave checked the **weight** result directly, adding “Oh, $x=y$” beside the first line.

$$
\frac{\partial J}{\partial w}
=(wx-x+b)x
=[(wx+b)-x]x
=(a-x)x.
$$

Compare that last expression with the weight line on BP p. 2. The two routes agree. Doing this check while the network still fits on a sheet gives us a way to catch a mistake in either route.

**“So it works, but gets complicated.”**

> [!IMPORTANT]
> **Could we have differentiated the entire objective function directly?**
>
> Yes. We did, and we obtained the same result for the weight.
>
> **Then why bother with backpropagation?**
>
> Because the network already tells us how its computation is organized. We can use that structure to **avoid repeated work**. At the highlighted neuron, combine the contributions from all the places that used its output. Reuse that combined sensitivity for every incoming connection.

That is the idea behind reverse-mode automatic differentiation. Backpropagation applies it to the network. On the laminated sheets, a quantity written once stays where the next calculation can find it.

> [!TIP]
> **We derive once. We evaluate repeatedly.**
>
> Leave the formulas for $\partial J/\partial w$ and $\partial J/\partial b$ on the laminated sheet. On each pass, evaluate them using the current example and the current parameter values.

**Next** · [What if we wait until we’ve seen all eight?](experimental_progression.md) Keep the update rule on the sheets and try the RAND examples one at a time.
