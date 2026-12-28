# What if we wait until we’ve seen all eight?

*PPNN · One-neuron training sequence · 2026-12-28*

> Maybe we’re changing the weight and bias too soon. What if we wait until we’ve seen every example?

Keep that question open. First use the update rule already on the laminated sheets. Give the batch-size experiment a chance to answer it before introducing an adjustable learning rate.

## Three runs, one starting point

Keep the identity activation, the copy task $y=x$, the signed residual $r=\hat y-y$ and the half-squared loss. Use the mean of the losses in the current batch $B$ for $J_B$. Both parameter changes use the same pre-update values.

$$
\theta(t+1)=\theta(t)-\nabla_\theta J_B,\qquad \theta=(w,b).
$$

| Run | Which example comes next? | When do we change $w$ and $b$? |
| --- | --- | --- |
| Repeat one pair | Use $(8,8)$ again. This isolates the bounce on a single example. | After each presentation. |
| **Next on the sheets · SGD** | Continue down RAND row 00021, one pair at a time. | After each example, keeping the current update rule. |
| Full batch | Restart from the same initial parameters and use those same eight pairs. | Hold the parameters fixed across all eight, average their gradients, then update once. |

The first pair belongs to both stories. If you already applied its first update, use that result **once** and move to the next RAND pair for the SGD run. Leave the later repeated-pair bounces in their own experiment.

The card shows seven digits. Dave will take the eighth from the same row. Keep repeated digits in their original positions. Each position is a separate training example $[s]$, even when its value occurs elsewhere on the card.

## A shorter record for the next passes

The [symbolic walkthrough](figuring_out_backpropagation_mathematically.md) contains the derivation. On later passes, keep the working on the laminated sheets and record one line per update. Use a batch identifier or a range of example labels for a full-batch line.

| Example(s) | Update $t$ | Starting $(w,b)$ | $J_B$ before update | Gradient pair | Ending $(w,b)$ |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

Keep the example label $s$ separate from the update counter $t$. An **epoch** is one trip through all eight examples. The two methods see the same examples in an epoch but take different numbers of steps.

## Compare before changing anything else

At the end of each run’s first epoch, freeze its parameters and score all eight pairs again, without updating. Compare the two **mean losses on the same eight examples**. During SGD the parameters changed between examples, so averaging the losses written along the way answers a different question.

- Did waiting until the end of the batch help?
- Does the answer depend on which example we inspect?
- What did we change by averaging, and what did we leave untouched?

## Only then introduce the learning rate

So far the multiplier on the gradient has implicitly been one. Now give that multiplier a name, $\eta$, and make it adjustable. Return to the single-example parabola first, then repeat both RAND runs from the same initialization. Change one setting at a time.

<details>
<summary>Repeated (8, 8) only · Open the plots and learning-rate experiment</summary>

[Download the interactive HTML](../interactive/PPNN-bounces.html) using GitHub’s **Download raw file** button and open it in a browser. It runs offline. The learning-rate buttons change the lower plot. The slider controls how many updates appear.

Watch the sign of the residual as well as the height on the parabola. Can you find a growing bounce, a bounce between two points of equal height, and a step that reaches the minimum in one go? What changes when the bounce shrinks?

![The first two jumps on the single-example loss parabola, with separate linear scales.](../images/PPNN-linear.png)

![Eight jumps on the same example, with logarithmic loss plotted against signed residual and update count.](../images/PPNN-log.png)

Here amplification occurs across successive parameter updates. The neuron moves to steeper parts of the parabola and the gradients grow with the miss. This is **step-size instability**. The classic exploding-gradient mechanism involves repeated amplification along a long chain of derivatives within a backward pass.

[One step to zero loss. What did the neuron learn?](one_step_to_zero_loss.md) The parameter-plane diagram connects the one-step fit and the two-point bounce to projection, reflection and the choice of metric.

</details>

[Experiment setup and notation](first_training_experiment.md) · [Printable arrow worksheet](../worksheets/PPNN-arrow-practice.pdf)
