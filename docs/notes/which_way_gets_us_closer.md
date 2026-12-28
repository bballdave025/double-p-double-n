# Which way gets us closer?

*PPNN · One neuron · Preparing for backpropagation · 2026-12-27*

Leave the [completed forward pass](figuring_out_forward_propagation_mathematically.md) on the laminated sheets. Keep the numbers where they are. Pick up a different color for the arrows.

> Which way would $w$ and $b$ need to go, more positive or more negative, for our prediction to **get closer** to the target?

[Print the arrow worksheet](../worksheets/PPNN-arrow-practice.pdf) to try this away from the laminated sheets. The first arrow is in place. Fill in the remaining boxes before reading on.

## Start at the right end of the table

Dave got as far as “We are 8 too small” and realized he could start drawing the arrows himself. The prediction is below the target. So the first arrow is $a\uparrow$.

Read the sheets from right to left. An up arrow means *I want this quantity a little larger*. A down arrow means *I want it a little smaller*. Neither says how big a step to take.

| Left · A · Weight and bias | Middle · B · Activation | Right · C · Start here |
| :---: | :---: | :---: |
| $z=wx+b$ | $a=g(z)=z$ | $\hat y=a$ and $y$ stays fixed |
| $w$ ? &nbsp; $b$ ? | $z$ ? &nbsp; $a\uparrow$ | $\hat y\uparrow$ |
| Look at the weight on the wire and the bias on its own lobe. | The identity lets us carry the arrow straight through. | Compare the prediction in the parallelogram with the target in the trapezoid. |

On sheet C, keep the signed residual $r=\hat y-y$ separate from the gap $|r|$. A negative residual moves **up** toward zero while the gap goes **down**. That is one reason to keep the signed box on the sheet.

## Why the arrows were unsatisfying

> I'm not extremely satisfied with my $w$ and $b$ directions explanation, because there really are options.

Dave wrote this **before reading the hints**. He had already noticed that the sign of $x$ mattered and that either $wx$ or $b$ could contribute more of the increase. The Maxwell’s demon analogy came later.

For this positive input, both up arrows work. Now cover one of them with a finger. Could the other change alone still help? Could one term even fall if the other rose enough?

| $w$ | $b$ | What happens to $a$ for fixed $x>0$? |
| :---: | :---: | :--- |
| ↑ | ↑ | Increases |
| ↑ | fixed | Increases |
| fixed | ↑ | Increases |
| ↑ | ↓ | Depends on how much $wx$ rises and $b$ falls |
| ↓ | ↑ | Depends on how much $wx$ falls and $b$ rises |
| ↓ | ↓ | Decreases |

The troublesome word was **need**. What needs to rise here is the prediction. Several combinations of parameter changes can do that. A small enough rise brings the prediction closer. A large rise can carry it past the target and farther away.

Even perfect arithmetic for one proposed move would leave the other possibilities open.

## Change the question on sheet A

Try the two questions separately, starting each time from the same ink on the sheet.

1. Cover the bias lobe. With $b$ fixed, which way would $w$ need to go to get closer?
2. Uncover the bias and hold the weight fixed. Which way would $b$ need to go to get closer?

Keep $x$ and $y$ fixed throughout. Trace each proposed nudge forward again to check it. Holding one parameter fixed is a thought experiment. Both parameters can still be updated together later.

That little word *partial* now has a job to do. We can ask how sensitive the result is to each parameter separately. An arrow alone cannot tell us how strongly a nudge matters.

## Where did “evaluated at x = 8” go?

Dave had already used the positive sign of the input to reason about the weight. Where would the same information enter the equations?

Write the example label $[s]$ and the parameter-update iteration $(t)$ back in.

$$
z[s;t]=w(t)x[s]+b(t).
$$

Here is the local derivative Dave identified.

$$
\boxed{\frac{\partial z}{\partial w}=x}
$$

**Held fixed does not mean irrelevant.** The same input that stays put on the left of the sheet sets the slope with respect to the weight. The symbol $x$ carries the sign. The example label tells us which input to use when it is time to evaluate that slope. There is no need to write the numeral into the general rule.

## A moment as Maxwell’s demon

Imagine stationing a little demon at the weight and another at the bias. Each can see its own piece of the apparatus. How would either one know whether a tiny change there would help the prediction at the far end?

With one neuron, we can see the whole table. Now imagine having to try each knob separately, running the whole network forward again for every trial. Who would volunteer for that job?

Dave’s analogy suggests a way to pose the problem of **credit assignment**. Backpropagation uses the chain rule to share work along common parts of the path. Each local operation can combine information from farther downstream with values from the forward pass. Asking one question per parameter does not require a separate forward experiment per parameter.

## Where the minus sign belongs

For the unregularized mean on this one-example batch, $J_B=\ell[s]$. The full dataset can have a different cost. Backpropagation gives us the gradient of the objective we choose. Plain gradient descent takes the opposite direction, $-\nabla_\theta J_B$.

Our convention $r=\hat y-y$ keeps the sign of the miss. When we asked “Which way would get us closer?” we had already chosen the helpful direction for the prediction. An arrow beside $a$ records that choice. It says nothing by itself about the sign of the slope of $J_B$ with respect to $a$.

Leave the markers here. We have three different questions to carry into the hand-worked pass.

1. Which way would each parameter help if moved alone?
2. How sensitive is the result to each one?
3. Among equally small steps in the $(w,b)$ plane, what direction gives the steepest local decrease? How are we measuring step length?

Continue to [Figuring out backpropagation, mathematically](figuring_out_backpropagation_mathematically.md) for the symbolic pass. The choice of how far to step comes later.

## How are we measuring step length?

<details>
<summary>Optional geometry note · The total differential, the metric and the gradient</summary>

Dave’s joke about the two partial derivatives having the same numerator points to something they really do share. At a given point in the $(w,b)$ plane, there is **one total differential** of the cost $J$.

$$
dJ = \frac{\partial J}{\partial w}\,dw
   + \frac{\partial J}{\partial b}\,db.
$$

That differential is a **covector**. Give it a displacement vector $v$ and it returns the first-order change in cost, $dJ(v)$. Feed it two different directions and the same covector can give two different answers.

To compare *equally small* displacements, we need a way to measure length. In parameter coordinates $\theta=(w,b)$, a positive-definite metric $G$ gives the squared line element

$$
ds^2 = G_{\mu\nu}\,d\theta^\mu d\theta^\nu.
$$

In orthonormal Euclidean coordinates this reads

$$
ds^2 = \delta_{\mu\nu}\,d\theta^\mu d\theta^\nu
     = dw^2 + db^2.
$$

Here $ds$ measures distance in parameter space. The $s$ in $[s]$ elsewhere on the sheets labels a training example.

Keep the cost function, point and coordinates fixed. Change only the metric. The differential remains

$$
(dJ)_\nu = \partial_\nu J,
$$

but the gradient vector becomes

$$
\boxed{(\operatorname{grad}_G J)^\mu = G^{\mu\nu}\partial_\nu J}.
$$

**We have to raise the index.** The inverse metric $G^{\mu\nu}$ turns the covector into the vector satisfying $G(\operatorname{grad}_G J,v)=dJ(v)$ for every $v$. In orthonormal Euclidean coordinates the components look identical, so it is easy to miss that step.

</details>
