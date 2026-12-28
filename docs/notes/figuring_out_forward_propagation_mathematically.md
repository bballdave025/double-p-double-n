# Figuring out forward propagation, mathematically

**Experiment:** PPNN 1 → 1, number-guesser / copy-input regression  
**Checkpoint:** 2026-12-26 (Mountain Time)  
**Status:** First documented forward pass complete; backward pass and parameter update not yet performed in this run.

This is an experiment note, not a continuation LN or a polished tutorial. The objective is to discover the arithmetic and the reasons behind neural-network conventions from the smallest possible physical network. The results below are Dave's own hand-worked values, transcribed from his photographs, not a simulated run.

## From paper to experiment

Dave showed his father the RAND digit table and explained why the deliberately chosen all-zero initialization would be instructional. The conversation also turned to why affine layers alone cannot model general nonlinear mappings, the ReLU kink, the limitations of the hard step, and the logistic sigmoid. The intent was to begin as if learning rates and nonlinear activations were not yet understood, and let later experiments motivate their use.

The physical apparatus consists of reusable laminated sheets: input/weight and affine calculation, activation, and output/prediction–target–signed residual; separate writable notes for the dataset, direction of propagation, and loss/cost. The bias belongs to the neuron, even when drawn as a separate attached lobe. The input is not a neuron. Wet-erase markers let the same sheets be used for subsequent passes.

The 14 setup photographs end with a handwritten READY sign. The five following photographs show the first formal forward pass. A prior preliminary December 24 demonstration used input and target 3; do not confuse it with the first formal run below, which uses 8. No personal photographs or RAND reproduction pages are included in this public note.

## 1. Initialize parameters and choose the data

- Task: output the input, $y=x$ (not yet the later secret-number classifier).
- Initial weight and bias: $w=b=0$, taking the first two digits of book-layout RAND row 00031 (deliberately chosen, not a blind random draw).
- Training examples: successive digits from row 00021, with each target equal to its input. The visible sequence on the card is 8, 0, 3, 3, 6, 9, 4. This is the visible portion, not a claim of the complete dataset.
- Activation: identity, $g(z)=z$.
- Loss: half-squared error, with signed residual prediction minus target.
- Batch size: one, confirmed by Dave's written notes.
- Learning rate: initially $\eta=1$, deliberately exploratory, not a recommended universal setting.
- All-zero initialization is the question to explore, not a reason to abandon the trial.

Source and historical sampling procedures: [Random-digit sampling](random_digit_sampling.md). RAND's book (originally 1955, reissued 2001, MR-1418) and the online edition were both photographed as references; the book-table row is the one used here. The opening pages document the source and its digit-generation history. See [RAND publication page](https://www.rand.org/pubs/monograph_reports/MR1418.html).

## 2. Forward propagation on the three sheets

### Sheet A — affine calculation

The pre-activation combines the input, connection weight, and bias:

$$z=wx+b.$$

This is affine, not strictly linear unless the bias is zero. The weight performs a linear map; the bias translates its output. For the actual first example, Dave wrote input 8, weight 0, bias 0, and pre-activation 0.

### Sheet B — activation

The selected activation is the identity:

$$a=g(z),\qquad g(z)=z.$$

Dave carried the 0 from the preceding sheet through the identity activation and recorded activation 0. The final activation becomes the prediction, $\hat y=a$; these are the same numerical value in different roles.

### Sheet C — prediction, target, residual, loss, cost

The parallelogram represents the prediction; the trapezoid represents the known target. Their signed difference is

$$r=\hat y-y.$$

The loss is

$$\ell=\tfrac12r^2=\tfrac12(\hat y-y)^2.$$

The half factor is a convention; the signed residual remains available separately, even though the loss is nonnegative. For an ordinary unregularized mean over the examples in a batch $B$,

$$J_B=\frac{1}{|B|}\sum_{s\in B}\ell[s].$$

With one example in the batch, $J_B=\ell[s]$. This follows from the reduction and batch size, not the number of output neurons. It need not equal the cost over the entire dataset. Regularization or a different aggregation can change the equality.

### Recorded first pass (Dave's handwritten results)

| Quantity | Recorded value |
| --- | ---: |
| Input | 8 |
| Weight | 0 |
| Bias | 0 |
| Pre-activation | 0 |
| Activation | 0 |
| Prediction | 0 |
| Target | 8 |
| Signed residual | −8 |
| Per-example loss | 32 |
| Current singleton batch cost | 32 |

The measured/recorded forward arithmetic is consistent with the equations. The batch cost is the confirmed interpretation of the written loss; the last photo left the cost box awaiting the explanation. No backward gradients, new weights, biases, or second-pass values are computed in this note.

## 3. Generalizing to Einstein notation

See [First training experiment — notation and teaching notes](first_training_experiment.md#ppnn-component-indices-layer-labels-and-parameter-space) for the detailed conventions.

Let the input be layer zero, $a^i_{(0)}\equiv x^i_{(0)}$. For a general layer,

$$z^j_{(l)}=w^j{}_{i\,(l)}a^i_{(l-1)}+b^j_{(l)},\qquad
a^j_{(l)}=g_{(l)}(z^j_{(l)}).$$

The $i$ contracts; $j$ is free and must occur in each additive term. The bias is an output-space vector, not another contracted quantity. The activation is componentwise in the chosen neuron coordinates, with no sum over $j$. The layer label $(l)$ is not a tensor index.

The structured collection of trainable parameters is the ordered tuple

$$\theta=(W_{(1)},b_{(1)},\ldots,W_{(L)},b_{(L)})\in\Theta\cong\mathbb R^P.$$

This keeps the physics-style structure but permits ordinary optimization in a flattened real parameter space. For the single neuron $P=2$; for the existing 3–4–2–1 network, $P=29$.

An indexed family $Q:\mathcal I\to\mathcal V$ assigns a mathematical quantity $Q[s]$ (scalar, vector, tensor, etc.) to example $s$. Use $Q[s;t]$ if dependence on the current parameter-update iteration must also be shown. The bracketed labels are not implicitly summed. $Q$ is a generic placeholder; $W$ is reserved for weights and $\Omega$ may be reserved for probability sample spaces.

## 4. Two reductions, two spaces

At the output layer $L$, $\hat y^j=a^j_{(L)}$ and $r^j=\hat y^j-y^j$. The residual is an output-space vector. In orthonormal Euclidean coordinates the metric is the Kronecker delta:

$$r_j=\delta_{jk}r^k,\qquad
\ell[s]=\tfrac12r_j[s]r^j[s].$$

The lowered residual is a covector (linear functional). Both objects are vectors in their respective dual spaces. There are no free output-component indices after contraction, so each loss is scalar in output space.

The individual scalar losses for many examples form a separate vector $\boldsymbol\ell=(\ell[1],\ldots,\ell[m])$. Their average yields scalar dataset cost $J$. If using actual example-space tensor components $\ell^s$ instead of bracket labels, the mean could be written $J=c_s\ell^s$ with $c_s=1/m$ for every component. That is a distinct contraction, in example space. Do not implicitly sum bracketed labels.

A loss implementation may retain unreduced output-component losses or separate objectives; the chosen per-example loss here is already scalar. The scalar cost is the objective for ordinary scalar gradient descent.

Optional extensions: an arbitrary symmetric positive-definite metric $G_{jk}$ gives $\ell_G=\tfrac12G_{jk}r^jr^k$. With $G=\Sigma^{-1}$, this is half the squared Mahalanobis distance, equivalent to squared Euclidean distance after whitening. See the detailed [metric and Mahalanobis notes](first_training_experiment.md#free-indices-as-a-type-check-residual-metric-and-mahalanobis-distance).

## 5. Questions arising from the discussion with Dad

Keep these as tutorial branches, not reasons to postpone the next physical calculation.

- Composing affine maps without nonlinear activation gives an affine map. A Taylor polynomial containing $x^2$ is not linear in $x$ just because it is linear in its coefficients. This distinction also explains why a differential equation can be linear in its unknown function despite nonlinear dependence of coefficients on the independent variable.
- ReLU is continuous but has a derivative discontinuity at zero. A hard step itself is discontinuous, with the value at zero a convention (0, 1/2 or 1). A finite ReLU network is continuous and can approximate continuous functions on compact domains; it cannot uniformly approximate a genuine jump arbitrarily accurately across the jump. Other modes of approximation may be possible.
- Example discussed: on the interval from 0 to 3, the function $\operatorname{ReLU}(x)+2\operatorname{ReLU}(x-1)+2\operatorname{ReLU}(x-2)$ is a piecewise-linear interpolant of $x^2$ at the integer knots, an illustration of how a kink enables nonlinear approximation.
- Logistic sigmoid $\sigma(z)=(1+e^{-z})^{-1}$, equivalently $e^z/(1+e^z)$. The tentative expression $e^{z-1}/(z-1)$ has a pole at 1 and is not the desired sigmoid. As steepness increases, the logistic approaches the symmetric step, and its derivative approaches the Dirac delta distributionally. The [existing excursion](first_training_experiment.md#optional-mathematical-physics-excursion-sigmoid-step-and-dirac-delta) preserves the details.
- Zero is not automatically fatal to learning in a single affine neuron. In hidden layers identical incoming and corresponding outgoing parameters can preserve permutation symmetry and prevent specialization; zero outgoing weights and saturated activations can also impede gradient flow. These are distinct phenomena. A deliberately removed/masked connection is different from a trainable parameter initialized to zero. See the [zero values and masks notes](first_training_experiment.md#zero-values-trainability-and-masks).
- The first exploratory learning rate and per-example update timing are chosen to motivate subsequent learning-rate and batch-size discussions, not to assert optimal settings.

## Next step

[Which way gets us closer?](which_way_gets_us_closer.md) picks up at the prediction box and follows the arrows back to the weight and bias.

Dave will work the first backward pass himself, with an external tutorial/reference as desired. Preserve parameter values unchanged until he has calculated and recorded the update. Then document his actual calculation and the following forward pass. No additional diagram polishing is needed first.

Q&R: back on the trunk, out of the branches.
