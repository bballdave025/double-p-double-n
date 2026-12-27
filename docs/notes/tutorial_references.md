# PPNN tutorial reference index

Updated 2026-12-26. This is the maintained bibliography and viewing guide for the
paper-pencil neural network (PPNN) tutorial, not a worked solution. It preserves
Dave's original research leads independently of the current lesson or continuation
context documents.

## Provenance

- Original source: [PPNN Notebook 02](../original_notebooks/Main_Paper_Pencil_Neural_Network_Notebook_02-2026-11-16-17-08.pdf), handwritten in 2024, scanned in 2026.
  PDF pages 5–6 (overall notebook pages 26–27), 17–22 (38–43), and 24–25
  (45–46) contain the main reference trail. Reviewed all 32 PDF pages visually
  on 2026-12-26, with detailed inspection of the reference pages.
- The paired working Drive sources are the Notebook 02 scan and the
  `Screenshots_from_YouTube_Tutorials/nice_simplest` folder (with a companion
  `nice_more_neurons` folder). Dave confirmed the first folder and supplied
  screenshots of the Laine video and notebook pages 6 and 19 on 2026-12-26.
  These working materials may have restricted access; their private Drive URLs
  are not needed in the public bibliography.
- **Verified** means a matching public title/author or independent source was
  located, not that every video has been watched or every mathematical claim
  checked. **Notebook lead** means a historical transcription, not a verified
  live link. Case-sensitive YouTube IDs can be difficult to read; uncertain
  candidates are kept verbatim as leads rather than silently corrected.

## Start here: the smallest networks

| Resource | PPNN use | Status / provenance |
| --- | --- | --- |
| Mikael Laine, [The Absolutely Simplest Neural Network Backpropagation Example](https://www.youtube.com/watch?v=8d6jf7s6_Qs) | 1–1, first backward pass; 9:21 video | Verified; PDF p.19 and 2024 screenshot |
| Mikael Laine, [Another Simple Neural Network Backpropagated](https://www.youtube.com/watch?v=Bdrm-bOC5Ek) | 2–1, next case; part 2 of the simple network series | Verified; PDF p.19 |
| Mikael Laine, [Neural Network Backpropagation Example With Activation Function](https://www.youtube.com/watch?v=CoPl2xn2nmk) | Sigmoid; notebook also records single-neuron chains (1–1 and 1–1–1–1–1) | Verified; PDF p.19. **Read the author's derivative correction in the video description** before copying its formulas. |
| [Mikael Laine channel](https://www.youtube.com/@mikaellaine9490) | More examples; companion code implementation | Channel handle from notebook; code video candidate ID `rcngEZ4iJDA` (unverified handwriting) |
| 3Blue1Brown / Grant Sanderson, [Backpropagation calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) | 0:38 chain of one neuron per layer; 6:42 multiple neurons per layer | Verified; added December 2026 |
| 3Blue1Brown, [neural networks series](https://www.3blue1brown.com/topics/neural-networks), [Backpropagation, intuitively](https://www.3blue1brown.com/lessons/backpropagation/) | Visual intuition before formal calculation | Added December 2026 |

Recommended sequence for the current physical exercise: Laine simplest first,
then one-neuron chains (3Blue1Brown), then the two-input case and nonlinear
activation examples as the hand-worked exercises grow. Check each resource's
definitions of bias, loss, activation, and learning rate against our own before
borrowing notation or numbers.

## Preferred mathematical notation: Jason Osajima

Dave identified these two posts in the June 23, 2024 notes (PDF pp.5–6) as an
early mathematical reference and rediscovered them in December 2026 as particularly
close to his preferred indexed notation. They use layer labels, component/example
indices, and matrix formulas; they are not themselves fully Einstein notation.

| July 18, 2018 article | Current public address | Historical archive recorded in the notebook |
| --- | --- | --- |
| The Math behind Neural Networks – Forward Propagation | [Forward propagation](https://www.jasonosajima.com/forwardprop) | [2024-06-23 snapshot](https://web.archive.org/web/20240623234736/https://jasoniwojima.com/forwardprop) |
| The Math behind Neural Networks – Backpropagation | [Backpropagation](https://www.jasonosajima.com/backprop) | [2024-06-23 snapshot](https://web.archive.org/web/20240623234753/https://jasoniwojima.com/backprop) |

The original page writes `jasonosajima.com/forwardprop` and
`jasoniwojima.com/backprop`, with the latter domain in both archive URLs.
The current article titles and `www.jasonosajima.com` URLs were verified;
the archive snapshot contents were not independently checked.

For PPNN, compare the source notation rather than adopting it mechanically:
layer labels below in parentheses, free and contracted component indices,
example label `[s]` and optional optimization-step label `[s;t]`,
and an explicitly identified scalar loss/cost. See
[First training experiment and notation](first_training_experiment.md) and
[Figuring out forward propagation, mathematically](figuring_out_forward_propagation_mathematically.md).
Jason's worked binary classification example uses a different loss from our
initial half-squared-error exercise.

## Beyond a single neuron: historical references

| Creator / resource | Architecture or purpose in the notebook | Provenance / status |
| --- | --- | --- |
| Bevan Smith Data Science, [channel](https://www.youtube.com/@bevansmithdatascience9580), [Back Propagation in training neural networks step by step](https://www.youtube.com/watch?v=-zI1bldB8to) | 3–2–1, realizable by selecting nodes from PPNN's 3–4–2–1 | PDF pp.17–18, June 25; Dave explicitly annotated each ambiguous ID character. Notebook lead, live video not verified. |
| Defend Intelligence, [Backpropagation algorithm: a step-by-step demonstration](https://www.youtube.com/watch?v=YOlOLxrMUOw) | 2–2–2; cites Matt Mazur | PDF p.19, verified title and attribution |
| Matt Mazur, [A Step by Step Backpropagation Example](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/) | 2–2–2, numerical cross-check | PDF p.19, verified |
| Kevin Lubick, [channel](https://www.youtube.com/@KevinLubick) | Spreadsheet-based networks: [2–1](https://www.youtube.com/watch?v=fjfZZ6S1ad4), [2–2–1](https://www.youtube.com/watch?v=1zwnPt73pow) | PDF p.19; IDs corroborated by [Real Statistics](https://real-statistics.com/neural-networks/training-a-neural-network/), direct video playback not verified |
| Dr Data Science | 1–1–1 | PDF p.19, candidate `wqPt3gjB6uA` (uncertain) |
| CodeWrestling | 2–2–2 | PDF p.19, candidate `GJXKOrqZauk` (O/0 ambiguous) |
| Other candidate videos | 2–2–2 marked near second ID | PDF p.19, `Qiit43M-f1s`, `gdNdJ32xKXE` (uncertain) |
| EZlearnAI23, [channel lead](https://www.youtube.com/@EZlearnAI23) | Whole channel worth referencing | PDF p.19, June 26, candidate `QflXxNfMCXo` (uncertain) |
| far1din | Hand-worked CNN backpropagation | PDF p.21, candidate `z9hJzduHToc` (uncertain) |
| Artem Kirsanov | Longer potential reference | PDF p.21, candidate `SmZmBKc7Lrs` (uncertain) |
| The Coding Train, Neural Networks: Backpropagation Part 1 | Additional conceptual video | Recommended on the 2024 Laine screenshot; exact video ID not recorded there |

Dave's notes on June 25 emphasize that deriving the mathematics independently
was valuable before consulting the Bevan Smith video; use these sources for
comparison, not as substitutes for the hands-on experiment.

### Victor Lavrenko — XOR and derivatives

Notebook p.20 (overall p.41, June 26) records the [channel](https://www.youtube.com/@vlavrenko)
and credits **Nigel Goddard** as also acknowledged on the slides. The following
are notebook leads; direct video resolution was unsuccessful during this pass.

| Lecture as written | Candidate video ID | Use |
| --- | --- | --- |
| Neural Networks 6: Solving XOR with a hidden layer | `kNPGXgzxoHw` | Representability, before training |
| Neural Networks 9: Derivatives we need for backprop | `3p09AyD-eWI` | Calculus prerequisites |
| Neural Networks 10: Backpropagation: how it works | `An5z81R8asY` | Algorithm |
| Neural Networks 11: Backpropagation in detail | `dKu911Zveb0` | Starred in the handwritten notes; explicit differentiation |

## Books and calculus

- Michael Nielsen, [Neural Networks and Deep Learning](https://neuralnetworksanddeeplearning.com/),
  especially [Chapter 2: How the backpropagation algorithm works](https://neuralnetworksanddeeplearning.com/chap2.html).
  Notebook p.5 mentions the book; the chapter also appears among the 3Blue1Brown
  reading recommendations.
- Marvin Minsky (with Seymour Papert), *Perceptrons* is a likely historical
  reference to investigate; notebook p.5 names Minsky but does not specify a
  title. Do not treat the identification of the book as established provenance.
- OpenStax via LibreTexts, [14.5: The Chain Rule for Multivariable Functions](https://math.libretexts.org/Bookshelves/Calculus/Calculus_%28OpenStax%29/14%3A_Differentiation_of_Functions_of_Several_Variables/14.05%3A_The_Chain_Rule_for_Multivariable_Functions)
  (verified); [OpenStax version, Calculus Volume 3, §4.5](https://openstax.org/books/calculus-volume-3/pages/4-5-the-chain-rule).
  PDF pp.22–23, including generalized chain rule and implicit differentiation.
  Historical archive prefix recorded: `https://web.archive.org/web/20240515100259/`
  (corrected after rechecking the handwritten page; replay not independently verified).
- Wikipedia, [Chain rule](https://en.wikipedia.org/wiki/Chain_rule);
  [archived link recorded in PDF p.24](https://web.archive.org/web/20240604171240/https://en.wikipedia.org/wiki/Chain_rule)
  (archive not independently checked). PDF pp.24–25: dependent intermediate
  variables and nested compositions.

## Wayback preservation

The [Wayback archive queue](wayback_archive_queue.md) inventories explicit
non-YouTube links across all four notebooks (94 PDF pages), preserves original
URL variants and historical timestamps, and includes two supplementary named
Wikipedia references and a handoff for future archival work.

## Maintenance

Keep this index discoverable from the root README. Add original page numbers,
exact case-sensitive URLs, architecture, relevance, source conventions and
errata as they are verified. Preserve historical leads even if their links
are no longer reachable. Distinguish sources used by Dave in 2024 from resources
added in 2026, and mark unverified leads before using them in a published lesson.
No worked gradients or numerical parameter updates are included here; Dave
is completing the current backpropagation exercise himself.

## Verified Wayback replays

| Reference | Replay and UTC timestamp |
| --- | --- |
| Nielsen | [Replay](https://web.archive.org/web/20261227062721/https://neuralnetworksanddeeplearning.com/) · 20261227062721 |
| Osajima forward propagation | [Replay](https://web.archive.org/web/20261227062900/https://www.jasonosajima.com/forwardprop) · 20261227062900 |
| Osajima backpropagation | [Replay](https://web.archive.org/web/20261227062802/https://www.jasonosajima.com/backprop) · 20261227062802 |
| Mazur | [Replay](https://web.archive.org/web/20261227062902/https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/) · 20261227062902 |
| LibreTexts | [Replay](https://web.archive.org/web/20261227062825/https://math.libretexts.org/Bookshelves/Calculus/Calculus_%28OpenStax%29/14%3A_Differentiation_of_Functions_of_Several_Variables/14.05%3A_The_Chain_Rule_for_Multivariable_Functions) · 20261227062825 |
| LibreTexts, historical | [Replay](https://web.archive.org/web/20240515100259/https://math.libretexts.org/Bookshelves/Calculus/Calculus_%28OpenStax%29/14%3A_Differentiation_of_Functions_of_Several_Variables/14.05%3A_The_Chain_Rule_for_Multivariable_Functions) · 20240515100259 |
| Wikipedia Chain rule, historical | [Replay](https://web.archive.org/web/20240604003510/https://en.wikipedia.org/wiki/Chain_rule) · 20240604003510 |

See the [archive queue](wayback_archive_queue.md#archive-results--checked-december-26-2026-mountain-time) for original notebook URLs, redirect details, and pending Wikipedia captures.
