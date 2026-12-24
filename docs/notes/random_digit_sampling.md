# Random-digit sampling and parameter initialization — PPNN working notes

**Checkpoint:** 2026-12-24 (Mountain Time)  
**Status:** Historical reconstruction and proposed methods, not a finalized initialization standard.  
**Project:** Paper–Pencil Neural Networks (PPNN); chat short ID: `ppnn`.

## Purpose and provenance

Preserve Dave's paper-based random-number procedures, the December 24 brainstorming, and the mathematical discussion of improvements without delaying the first hand-worked neural-network training run.

Two distinct sources must not be conflated:

1. **Historical annotated screenshot/printout, photographed in November 2026.** [image-1795459831760.jpg](https://drive.google.com/file/d/1_Km9do17yPc3y0zQorvj2Kut_i1SiU4E/view), in the restricted Drive folder [low_quality_for_inventory](https://drive.google.com/drive/folders/1CUscz4mun3rSY7aD7e8NeuPK-bqfJ1U3). The sheet shows the opening rows of the RAND digit table with handwritten earlier experimental rules. Some marginal handwriting is uncertain.
2. **Book-layout RAND digit table used in the December 24 photographs.** Dave printed the first four pages of digits (rows 00000–00199), as well as introductory material. Row 00031 is from this book version, not the November annotated screenshot. It is visible in the newly supplied photographs of the physical materials. Independently verified against [MR1418.digits.pdf](https://drive.google.com/file/d/1OZwUaoGnQYfPlfidMl8FY8ukqmNMKUCx/view), printed table page 1 (PDF page 5): row 00031 begins `00549 97654 …`. The current setup photograph and the historical annotated photograph serve different provenance roles.

Other source PDFs in the existing restricted [PPNN Drive folder](https://drive.google.com/drive/folders/1vgHwM8zisOm1rzsQir6JARGiPAV9ngKV):

- [MR1418.introduction.pdf](https://drive.google.com/file/d/1l8t2J_2COKSyKaqNwfatUQ4ATJRu9bED/view)
- [MR1418.deviates.pdf](https://drive.google.com/file/d/1tj-u2NEdoYd53Ha-l8L1VEZdYi23UFua/view)
- [MR1418.errata.pdf](https://drive.google.com/file/d/1XzW0gZab5RHlUXD2igEWOItp932hJXDE/view)

No source photographs are embedded or republished here. The Drive references retain their existing access restrictions.

## 1. Historical procedure (November photograph)

Tentative reading of the handwritten sequence, not a claim of a complete transcription:

| Step | Historical instruction |
| --- | --- |
| 1 | Get initial weights/parameters; odd-row convention, row 00000 for magnitudes. |
| 2 | Corresponding number/exponent of \((-1)\); even-row convention, row 00002 for signs. |
| 3 | Generate dataset values; row 00001. |
| 4 | Generate dataset signs; row 00005. |
| 5 | Make an input (\(x^0\)) and output (\(y\)) table. |
| 6 | Choose \(\eta=0.01\) as learning rate. |
| 7 | Plan for learning using \(g(x)=x\). |

The margins appear to discuss alternating odd/even row usage, skipping columns, a one-digit input range (possibly signed), and 20 training and 10 test examples. The exact initial indexing/skip rules, whether those counts and range are definitive, and some algebraic examples need Dave's confirmation or a clearer photograph. Do not silently replace them with today's proposed rules.

## 2. First actual one-neuron experiment (December 24)

Task: number-guesser / identity regression, where \(y=x\). Use the next single digit from book-table row 00031 as the connection weight, and the next single digit as the bias. Thus the chosen starting pair is \(w=0,b=0\), deliberately selected for a pedagogical, reproducible experiment. Under ideal independent digits, an unselected pair would be 00 with probability \(1/100\); this row was selected intentionally, not claimed to be a blind random draw.

Identity activation \(g(z)=z\), preactivation \(z=wx+b\). All-zero initialization is reasonable here; there are no identical parallel hidden neurons whose symmetry needs breaking. More than one distinct input is needed to identify both parameters. The photographed forward pass appears to use \(x=y=3\), yielding prediction 0 and signed residual \(-3\). The established PPNN convention is \(r=\hat y-y\); for half-squared error, \(\ell=r^2/2\), its derivative with respect to the prediction is \(r\). The training run itself is for Dave to work through.

## 3. Dave's December 24 integer sampler (brainstorm; not uniform)

Desired range: signed integers \(-99,\ldots,99\), including zero, excluding magnitudes of 100 and above.

Use separate consumable streams from designated rows; \(d_j\) denotes the next digit in row \(j\). Cross out every digit used, including rejected/skipped digits.

- Row 2: selector modulo 3, with a special case for the literal digit zero.
- Row 6 and row 0: special checks when the selector is zero.
- Row 7: digit(s) for pre-weight magnitude.
- Row 5: sign after returning a nonzero magnitude, 0–4 negative and 5–9 positive.

Pseudocode, with the ambiguous fall-through explicitly interpreted as described below:

~~~text
START:
    d = consume(row 2)
    if d == 0:
        t = consume(row 6)
        if t > 3:
            s = consume(row 0)
            if s is even:
                GOTO START
            # odd: fall through to ordinary remainder-zero branch
        else:
            magnitude = 0
            GOTO RETURN

    if d % 3 == 0:
        consume_and_discard_next_digit(row 7)
        GOTO START
    if d % 3 == 1:
        magnitude = consume_one_digit(row 7)
        GOTO RETURN
    if d % 3 == 2:
        magnitude = consume_two_digits_as_decimal_integer(row 7)
        GOTO RETURN

RETURN:
    if magnitude == 0:
        return 0
    sign_digit = consume(row 5)
    return -magnitude if sign_digit <= 4 else magnitude
~~~

This captures Dave's stated nested conditional. The treatment of the odd row-0 digit when \(d=0\) and \(d_6>3\) was not explicit in the prose; the fall-through above is the interpretation used for analysis. Leading zeros in the two-digit magnitude are allowed for the analysis; if Dave intended rejection of them, the distribution changes. The discarded row-7 digit on the ordinary mod-3-zero branch advances that stream but does not alter the ideal independent-digit distribution.

### Theoretical analysis, not an empirical validation of RAND

Assume each consumed digit is independent and uniform over 0–9 (and replacement rows provide fresh digits). Selector residue classes have probabilities \(4/10,3/10,3/10\). The direct zero branch has probability \((1/10)(4/10)=0.04\) on each attempt. The one- and two-digit branches each have probability 0.30. All other paths restart, with total probability 0.36. Conditional on returning, divide by 0.64.

For one *individual signed value* \(k\):

| Outcome | Probability formula | Probability |
| --- | --- | ---: |
| \(k=0\) | \((0.04+0.30/10+0.30/100)/0.64\) | 11.40625% |
| \(1\le \lvert k\rvert\le9\) | \((0.30/10+0.30/100)/(2\cdot0.64)\) | 2.578125% |
| \(10\le \lvert k\rvert\le99\) | \((0.30/100)/(2\cdot0.64)\) | 0.234375% |
| Uniform target, any \(k\) | \(1/199\) | approx. 0.502513% |

Check: \(P(0)+18P(1)+180P(10)=1\).

Dave correctly anticipated approximately an order-of-magnitude preference for individual small over large integers: the exact factor with these assumptions is 11. The special zero branch plus both leading-zero opportunities instead makes zero overrepresented, not underrepresented. A magnitude-independent sign is balanced among nonzero outcomes. There are 90 double-digit magnitudes (10 through 99 inclusive), nine nonzero single-digit magnitudes, and one zero. For uniform signed sampling, the three classes have masses \(180/199,18/199,1/199\). Dave proposed introducing a further row-based comparison/rejection to increase the frequency of double-digit draws or reduce the single-digit draws; this motivation is correct, even though the exact implementation was not yet settled.

## 4. Simpler uniform integer sampler (kamMA proposal)

Keep separate magnitude and sign streams but eliminate the variable digit-count machinery:

1. Consume two digits from row 7, interpreting 00 through 99 uniformly as an integer magnitude.
2. Consume one sign digit from row 5: 0–4 means negative, 5–9 positive. Consume it even for zero.
3. If the magnitude is zero **and** the sign was negative, reject the entire candidate and restart. Otherwise return the signed value.

There are 200 equally likely magnitude/sign pairs under the ideal assumption. Rejecting one of the two representations of zero leaves 199 equiprobable signed outcomes, one per integer in the target range:

\[
P(W=k\mid\text{accepted})=\frac1{199}.
\]

Acceptance probability \(199/200=99.5\%\); expected attempts \(200/199\). This is rejection sampling. Merely combining sign + two magnitude digits and mapping both signed zeros to zero would give zero twice the probability of every other result. Rejecting *both* zeros would exclude zero, contrary to the desired range.

This is an alternative, not a retroactive revision of Dave's historical or brainstorming procedures. No new digit table or empirical test is required before the first run.

## 5. Dave's two quotient-based proposals for floating-point weights (brainstorm)

### A. Move between rows; decimal numerator over signed denominator

1. Move to the row immediately following the one just finished; if just starting or at row 00199, wrap/start according to the paper-table convention.
2. Consume its next digit and skip that number of rows; call the resulting row \(N\).
3. Take the next two digits of row \(N\) as a decimal numerator (00 = 0, 07 = 7, 25 = 25).
4. Sample a signed integer from \(-99\) to \(99\) as denominator, using the intended integer sampler. Cross out and repeat if denominator is zero.
5. Divide numerator by denominator. Dave proposed subtracting a maximum if the value is too large, or adding it for overly negative values.

The exact row-skip convention (including wraparound for multi-row jumps), maximum/boundary rule and repeated wrapping if needed have not been specified. Do not standardize those details without confirmation.

### B. Random digit counts for numerator and denominator

1. Pick a row \(P\) and set \(Q=P+1\).
2. From row \(P\), consume digits until a nonzero digit occurs; call it \(n\).
3. Consume the next \(n-1\) digits as the numerator and the following \(n\) digits as the denominator (presumably from row \(Q\); confirm stream).
4. Divide, retaining all desired significant figures, and repeat, either using a fresh selector from row \(P\) or reusing the prior selection, as Dave suggested.

Open details: signed versus unsigned quotient; handling \(n=1\), when the numerator is a zero-length digit sequence; zero denominators; leading zeros and their effect on the effective length; chosen precision/rounding; whether a fresh \(n\) is used each time.

### Analysis of both quotient proposals

- Uniform digits do not imply uniform ratios. Many numerator/denominator pairs represent the same rational value (e.g. \(1/2,2/4,3/6,25/50\)), while others have fewer representations.
- Small denominators generate comparatively large absolute quotients. Method A inherits any nonuniformity of its denominator sampler.
- Zero-numerator events accumulate probability at zero; zero denominators need explicit rejection.
- A randomly selected digit count produces a mixture of distributions with different resolutions and different frequencies of repeated rational values.
- Leading zeros mean nominal digit counts need not be actual significant digit counts. A denominator such as 001 can produce an unexpectedly large quotient.
- Adding/subtracting bounds can fold unequal masses onto overlap; this is not a guarantee of uniformity.
- These are discrete distributions on rational values, not continuous uniform distributions.

### Simple discrete uniform real-valued alternative (kamMA proposal)

Use the accepted uniform signed integer \(K\) from section 4, then define \(W=K/100\). This is precisely uniform on the 199-point decimal grid \(-0.99,-0.98,\ldots,0.99\), not continuous uniform sampling. Choose a different scaling or grid only as an experiment requires. Decimal grid weights are paper-and-pencil friendly. Exact rational construction and floating-point representation/rounding are separate issues.

## 6. Paper-table consumption and exhaustion

Dave's rule: cross out every digit consumed, whether used for an accepted value or rejected, or deliberately skipped. When a logical row (e.g. row 00003) runs out, repurpose the next *empty/unused* physical row, potentially an earlier-numbered row, and label it with the logical row number. Keep a single current cursor per logical stream; avoid reusing consumed digits or letting two logical streams claim the same physical digits. Stop or obtain more pages if no unused rows remain. This last collision/exhaustion handling is a suggested operational clarification, not part of the original verbatim rule.

## 7. Decision / open questions

- First training run: use the deliberately chosen row 00031 and identity activation; no additional sampler development is necessary to start.
- Preserve the original November source as historical evidence; do not overwrite it with a revised procedure.
- Preserve both December quotient ideas and the original integer algorithm as brainstorming, including unresolved branches.
- Later: if a uniform symmetric integer or decimal grid is desired, use the two-digit magnitude + sign rejection method.
- A future analysis may compare empirical frequency distributions using a long enough digit stream against theoretical ideal-digit probabilities. No such empirical test has been performed.
- Uniform sampling is not automatically the best neural-network initialization; the layer dimensions, activation, scale, and learning-rate choice can be considered later when experimenting with additional architectures.
- Dave identified a future sampling-theory course as an interest, not a current prerequisite.

**Q&R / lean-to decision:** document the runway; then fly. Do not turn these notes into an additional implementation requirement before completing the first hand-worked training run.

## 8. December 24 follow-up: one explicit zero-return state

Dave clarified that the December integer sampler was a spontaneous illustrative exploration of old-style sampling, not the carefully considered November protocol. He intentionally located the RAND edition and its errata after encountering a discussion of random-number tables/errata in a mathematics or physics reference (exact book not yet recalled). Retain this as provenance and pedagogical motivation. He would like the eventual tutorial to offer optional sampling-theory depth, rather than require it before training a network.

In particular, Dave intended **one and only one reachable program state that returns zero**: a special selector-zero branch, potentially after many restarts. All ordinary one- and two-digit magnitude branches must reject zero. He recalled a subsequent threshold possibly involving a digit greater than two, but has not confirmed the exact nested tests. The previous section 3 distribution remains correct for its explicitly stated leading-zero/zero-return interpretation, not for this clarified intent.

### Tentative reconstruction with an unspecified zero gate

- Consume fresh selector \(d\) from row 2.
- If \(d=0\), enter the special zero gate. Return zero if it succeeds; otherwise restart (including any intentionally discarded digits specified by the final rule).
- If \(d\in\{3,6,9\}\), consume/discard one digit from row 7 and restart.
- If \(d\bmod3=1\), draw one digit from row 7; reject zero and restart.
- If \(d\bmod3=2\), draw two digits from row 7; reject 00–09 and restart, so this branch produces genuinely two-digit magnitudes only.
- For each accepted nonzero magnitude, consume a fresh sign digit from row 5 (0–4 negative, 5–9 positive).
- The special zero gate is the sole return-zero location.

Let \(q\) be the probability that the zero gate succeeds conditional on the literal selector digit 0. Under the independent uniform digit model (one fresh attempt after each restart), before optional correction of the branch frequencies,

\[
\begin{aligned}
P(\text{return }0\text{ on one attempt}) &= 0.1q,\\
P(\text{return a particular signed one-digit integer}) &= 0.3(0.1)(0.5)=0.015,\\
P(\text{return a particular signed two-digit integer}) &= 0.3(0.01)(0.5)=0.0015,\\
P(\text{return any result}) &=0.54+0.1q.
\end{aligned}
\]

Divide each per-attempt outcome probability by \(0.54+0.1q\) to obtain probabilities among accepted results. The per-value one-digit/two-digit ratio is now exactly 10, independent of \(q\). Setting \(q=0.15\) would match zero to each signed one-digit result, while \(q=0.015\) matches zero to each signed two-digit result. No setting of \(q\) alone makes the full range uniform. For example, if a gate consisted solely of the condition \(d_6>2\), its success probability would be 0.7; that is an illustration, not a claim about Dave's final rule.

### Optional exact-uniform version preserving the multi-row modulo/loop idea

One new construction by kamMA, *not* attributed to Dave's original unspecified gate:

- Keep the tentative reconstruction above. On the one-digit branch, require an additional fresh digit from row 6 to equal zero (accept that branch at rate \(1/10\)); otherwise restart.
- For the selector-zero gate, take a fresh row-6 digit, requiring 7–9; then a fresh row-0 digit, requiring 0; then another fresh row-0 digit, requiring even parity. Only when all three tests pass return zero. Otherwise restart.
- Keep the two-digit branch unchanged (reject 00–09), and the balanced nonzero sign choice unchanged. Mark all consumed digits; do not return zero from any other state.

The success probability \(q=(3/10)(1/10)(1/2)=0.015\). The extra thinning makes each signed one-digit candidate have per-attempt probability \(0.015/10=0.0015\), equal to each signed two-digit candidate and the explicit zero return \(0.1q=0.0015\). The acceptance probability is \(199(0.0015)=0.2985\), and every returned integer has probability \(1/199\); expected attempts are about 3.35. This is an explanatory example of rejection sampling, not a recommendation to use the more elaborate method in the first training run.

For efficiency, section 4 remains the preferable paper sampler: read a uniform two-digit magnitude, read one sign digit, and route the magnitude 00 to a dedicated zero gate. One sign outcome returns zero, the other restarts. Only the nonzero branch returns a signed nonzero value. This is an explicit single zero-return state, with the same 99.5% acceptance probability and exactly uniform accepted distribution.

### Do we need to forbid zero in neural-network initialization?

No. The desired distribution and the trainability of a particular architecture are different questions. For the initial one-neuron identity problem, \(\hat y=wx+b\) and \(\ell=\tfrac12(\hat y-y)^2\) give

\[
\frac{\partial \ell}{\partial w}=(wx+b-y)x,\qquad
\frac{\partial \ell}{\partial b}=wx+b-y.
\]

At \(w=b=0\), with \(y=x\), these become \(-x^2\) and \(-x\). For a nonzero input the weight gradient is nonzero. Zero initialization does not prevent learning here. This symbolic analysis does not carry out Dave's actual numerical update.

By contrast, a multi-layer network initialized entirely at zero can have blocked gradients through zero downstream weight matrices, or symmetry between identical hidden neurons. For ReLU at preactivation zero, the usual zero derivative convention can also block learning. Zero biases with appropriately nonidentical, scaled initial weights are often reasonable. An individual zero weight is not itself proof of a vanishing gradient; a small gradient at a genuine minimum differs from gradients attenuated through depth. There is no general need to exclude zero from a uniform integer sampler. If a later architecture needs nonzero initial weights, define that different distribution explicitly rather than silently modifying this one.

The optional tutorial can teach this distinction. Actual priority: carry out the first one-neuron identity experiment, and revisit the unresolved gate details only if useful later.

## 9. December 24 follow-up: distinguish restart destinations, digit strings, and symmetry

### Historical provenance refinement

Dave recalls originally choosing a row beginning with a nonzero digit followed by two zeros, possibly consuming the first digit for another purpose or deliberately skipping it to initialize both parameters at zero. The November photograph and the book-layout digit PDF both visibly begin row 00000 with `10097`, consistent with that recollection. It is unconfirmed that row 00000 was the original chosen row or what the first digit controlled. The November printout displays the digital document's viewer chrome; do not infer that its digits differ from the book just because its presentation differs. On December 24 the deliberately selected book-layout row 00031 begins `00549` and is distinct from this historical recollection.

### Explicit control-flow comparison for the selector-zero branch

The ordinary remainder-zero branch in section 3 means **consume and discard one next row-7 magnitude digit, then jump to START**, not return zero. For selector 0, retain the earlier interpretation: a row-6 digit 0–3 returns zero via the special gate; a digit 4–9 triggers a row-0 parity check. An even row-0 digit restarts immediately. The odd case is ambiguous. Possible choices to compare, not a declaration of Dave's original intent:

| Version | After selector 0, row-6 digit 4–9, row-0 digit odd |
| --- | --- |
| A — original fall-through | Go to the ordinary remainder-zero branch: discard one row-7 digit, then START. |
| B — direct restart | START immediately; do not consume an extra row-7 digit. |
| C — extra selector skip | Discard one additional row-2 digit, then START (no additional row-7 digit). |

All three read a fresh selector at START. They have the same ideal accepted-value probabilities if the consumed digits are independent and uniformly distributed, because every one of these paths is a restart, not a return. They may produce different reproducible sequences on a fixed table, consume different quantities of each row, and cause different exhaustion behavior. If Dave meant to retain the selector or move to a different branch rather than restart, the model must be analyzed again.

~~~mermaid
flowchart TD
    A[START: consume next row-2 digit] --> B{Selector is zero?}
    B -->|Yes| C[Consume row-6 digit]
    C --> D{0 through 3?}
    D -->|Yes| Z[Return zero via special gate]
    D -->|No| E[Consume row-0 digit]
    E --> F{Even?}
    F -->|Yes| A
    F -->|No: choose variant| V{Restart variant}
    V -->|A: fall through| R[Discard next row-7 digit]
    V -->|B: direct restart| A
    V -->|C: extra selector skip| S[Discard next row-2 digit]
    S --> A
    R --> A
    B -->|No| M{Selector mod 3}
    M -->|0| R
    M -->|1| N[Consume one row-7 digit]
    M -->|2| P[Consume two row-7 digits]
    N --> T{Magnitude valid?}
    P --> T
    T -->|Reject| A
    T -->|Accept nonzero| H[Consume row-5 sign digit]
    H --> W[Return signed nonzero integer]
~~~

For the clarified sole-zero-exit version, reject zero from the one-digit branch and reject 00–09 from the two-digit branch if true two-digit magnitudes are intended. In the original section 3 interpretation, 0 and 00 were accepted as magnitudes as well, so the additional zero exits are deliberately not shown in this clarified chart. If nonzero leading-zero strings such as 01 are allowed, they return small nonzero magnitudes and alter their frequency.

Under the original special zero gate of success probability \(q=0.4\) conditional on selector 0, the distributions depend on which magnitudes are accepted, **not** which of the three pure restart destinations is selected:

| Magnitude handling | \(P(0)\) | \(P(\text{specific signed }1\text{–}9)\) | \(P(\text{specific signed }10\text{–}99)\) |
| --- | ---: | ---: | ---: |
| Original: accept 0 and 00 and nonzero leading zeros | 0.073/0.64 | 0.0165/0.64 | 0.0015/0.64 |
| Only special zero gate; still accept 01–09 from two-digit stream | 0.04/0.607 | 0.0165/0.607 | 0.0015/0.607 |
| Only special zero gate; true one- and two-digit magnitudes | 0.04/0.58 | 0.015/0.58 | 0.0015/0.58 |

An alternate zero gate that changes acceptance rather than merely stream consumption: after selector 0, require row-6 digit 7–9 (probability 0.30, near one-third), then require a fresh row-0 digit even (probability 0.50). If either fails, restart; if both pass, go to the sole zero-return state. This gives \(q=0.15\), so the per-attempt mass of zero is 0.015, matching an individual signed nonzero single-digit result when genuine digit lengths are enforced. This provides a concrete potential purpose for the row-0 parity digit, not a historical claim. The two-digit individual results are still ten times less probable than the one-digit individual results until the branch correction from section 8 is applied. If the goal were equal probability of zero and each **unsigned** single-digit magnitude, the target gate would instead be \(q=0.3\), since a nonzero magnitude has two possible signs. Dave recalls a one-third or two-tenths factor, but its intended location is not yet known. One exact one-third factor is already present: conditional on the selector being nonzero, its three modulo-3 classes contain three digits each, so each has probability 3/9 = 1/3 (unconditionally, each nonzero class has probability 3/10).

### Fixed-width digit strings: why leading zero does not change probability

For ideal independent digits, any *specified* \(n\)-digit string has probability \(10^{-n}\). Thus 00, 01 and 21 each have probability 1/100; 001 and 345 each have probability 1/1000. The event “first two digits are zero, any third digit” has probability 1/100, but specifying that the third digit is 1 contributes another factor 1/10. A group of many strings is a different event from one specified string. In a fixed two-digit magnitude representation, 01 is the unique representation of 1, not a less-probable formation. The earlier variable-length algorithm assigned overlapping ways to produce some magnitudes; fixed-width sampling avoids that multiplicity. Adding a balanced independent sign gives 200 equiprobable pairs, and exactly one zero pair is rejected as in section 4; all 199 accepted integer values are equiprobable.

### Symmetry breaking teaching note

For the initial single affine neuron the zero-initialization result in section 8 still holds. For a two-hidden-neuron network with scalar output

\[
\hat y=v_1g(w_1x+b_1)+v_2g(w_2x+b_2)+c,
\]

and half squared error, let \(r=\hat y-y\). Then

\[
\frac{\partial\ell}{\partial v_j}=r\,g(w_jx+b_j),\quad
\frac{\partial\ell}{\partial w_j}=r\,v_j\,g'(w_jx+b_j)x,\quad
\frac{\partial\ell}{\partial b_j}=r\,v_j\,g'(w_jx+b_j).
\]

If both neurons start with equal incoming weights, biases **and** corresponding outgoing weights, their activations and gradients match. Identical deterministic update rules preserve that symmetry, leaving redundant hidden units instead of learning different features. Merely identical incoming parameters are insufficient to guarantee equal incoming gradients if downstream weights differ. All-zero initialization in many layered architectures also blocks error propagation; with output bias trainable its gradient may remain nonzero even when hidden gradients are zero. Random or otherwise suitably distinct, scaled weights break this symmetry; initial biases may still be zero. A pedagogical slide/optional exercise contrasting the single-neuron zero start with two identical hidden neurons would demonstrate understanding without requiring the first exercise to expand into a larger network.

Keep this as teaching/provenance material, not as an additional requirement for the initial hand calculation.


## 10. Confirmed purpose of the row-0 check and first-run choices

Dave confirmed that the odd/even row-0 check was intended to balance the special zero-return probability against individual signed single-digit outcomes, as discussed in section 9. This confirms the purpose, not every historical threshold or control-flow detail. The separate [first hand-worked experiment notes](first_training_experiment.md) now record his confirmed identity activation, half-squared-error loss, deliberately chosen initial learning rate of 1 (rather than the historical 0.01), and provisional per-example-update preference. No numerical training results are asserted.
