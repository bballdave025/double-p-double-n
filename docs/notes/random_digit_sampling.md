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
