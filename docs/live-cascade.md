# Live cascade: does small-model-first routing pay without the answer key? (version 1.4)

**Status: complete, one run, 2 December 2026.** This tests, live, the routing idea from [Experiment 1](experiment-1-bakeoff.md). Times are measured; scores are calculated by a fixed grader. The routing rule was designed on these same 40 questions, so this is a check on a development set, not a held-out test.

**Result in one line:** the live cascade scored 32 of 40, the same as the small model alone, and took about 2.4 times as long.

![Live cascade: correct answers and model time for four strategies](../figures/live-cascade.svg)

## Question

In Experiment 1, a cascade that tried Qwen3 4B first and passed failures to Qwen3 14B scored 34 of 40, against 32 for the small model alone and 30 for the large one. But the grader, which knows the answers, decided when to escalate. A real system has no answer key. Can signals available at run time capture the same gain?

## Design

- **Questions:** the same 40 as Experiment 1, with the same prompts, graded against the same answer key. Each question comes with a few short passages, and the model is told to answer only from them.
- **Models:** Qwen3 4B Instruct on G3-2 (16 GB DDR4-2400) and Qwen3 14B on G3-4 (32 GB DDR4-2400), the Experiment 1 pairing.
- **The rule, written down and hashed before the run:** escalate to the 14B model if either
  - the small model says the answer is not in the material, or
  - three answers from the small model disagree (the main answer plus two more at a higher temperature), judged by answer type, numbers and shared wording.
- **How it was computed:** both models answered all 40 questions, and each strategy was then scored from those answers. Its time is the sum of the calls it needs, including the two extra small-model answers. No live router chose between the models during the run, and the key was used only for grading and for the upper bound.
- **Two passes:** the first is the result; the second checks repeatability.

## Results (first pass)

Scores here use the corrected answer key described in [experiment-1-bakeoff.md](experiment-1-bakeoff.md). The run was first scored with the uncorrected key, which gave 31, 29, 31 and 33 in the order of the table; the correction adds one to every strategy and changes no comparison.

| Strategy | Correct of 40 | Model time | Correct per minute | Questions escalated |
|---|---|---|---|---|
| Always the 4B model | 32 | 517 s | 3.72 | none |
| Always the 14B model | 30 | 1,884 s | 0.96 | not applicable |
| **Live cascade** | **32** | **1,232 s** | **1.56** | **13** |
| Cascade that knows the answers (upper bound) | 34 | 873 s | 2.34 | 8 |

All 402 model calls in the run succeeded.

- **No gain over the small model.** Of the 13 escalated questions, one wrong answer became right and one right answer became wrong. The rule captured none of the upper bound's two-question gain.
- **Slower than the small model, faster than the large one.** The cascade took about 2.4 times the small model's time and about two thirds of the large model's.
- **Two criteria were set in advance.** The rule met "worth a production trial" as written (at least as many correct per minute as the 14B model, with no loss against the 4B model). It did not meet "better than the small model alone", which needed at least two more correct answers. The first criterion did not compare speed with the small model, which matched the cascade's score in less than half the time.
- **Other signals did little better.** These were exploratory, compared after the fact on the same questions:

| Exploratory rule | Correct of 40 | Model time |
|---|---|---|
| Escalate only when the small model says the answer is not there | 33 | 983 s |
| Escalate when its self-rated confidence is below a cut-off (any from 50 to 90) | 33 | 1,064 s |
| Escalate only when its three answers disagree | 31 | 766 s |

No signal tested recovered more than one of the two questions the upper bound recovered.

## Repeatability

- First-pass answers matched the October answers word for word on all 40 questions, for both models. The 32, 30 and 34 therefore repeat Experiment 1; they are not new independent evidence. What is new is the live signals and their cost.
- The second pass gave the same verdict on all 40 questions for each model, and the same wording on 39 of 40. It ran faster; the cause was not established, so its times are not used here.
- The hottest core reading on both nodes was 80 C, the sensor's reporting ceiling, and the run had no fault stops.

## What this means

- **For this type of question, the 4B model alone remains the proposed default.** Nothing here justifies paying for escalation; a routing decision waits for a held-out test.
- **It does not show that routing cannot work.** Forty questions carry a standard error of about three, so differences of one or two are within noise. The upper bound itself was only two questions better.
- **The next useful test** needs new questions that the rule has never seen, and a wider gap between the small and large models than this pair showed.

## Limitations

One run, one model pair, one question type, 40 questions, and a rule designed on those same questions. The control machine may also have been doing other work during the run, which could have affected the times it measured; the times above are measured on the nodes. The three-model cascade from Experiment 1 (35 of 40, upper bound) was not tested live.
