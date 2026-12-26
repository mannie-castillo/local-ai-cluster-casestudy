# Quantization quality curve: experiment design (version 1.2)

**Status:** design only. **This experiment has not been run.** None of the three new model files (Q5, Q6, Q8) has been downloaded or registered, and no result exists. Everything below describes what is planned. Where a number appears, it is labelled MEASURED (from an earlier public experiment) or CALCULATED (derived from stated assumptions or from earlier verdicts).

## Question

For one model, how much answer quality is lost when its weights are compressed from 8-bit (Q8_0) down to the 4-bit format already used in the earlier bake-off (Q4_K_M), and what is gained in file size and speed?

The experiment uses one model (Llama 3.1 8B) on one node (G3-5), so that quantization is the only thing that changes. It is a separate experiment from the model-family bake-off in [experiment-1-bakeoff.md](experiment-1-bakeoff.md), because mixing the two would blur what each one answers.

## The four quantizations

| Quantization | Role | Approximate file size (as listed, not measured) |
|---|---|---|
| Q8_0 | Reference | 8.5 GB |
| Q6_K | Arm | 6.6 GB |
| Q5_K_M | Arm | 5.7 GB |
| Q4_K_M | Arm (the format already measured in Experiment 1) | 4.9 GB |

File sizes are as listed in the public model library (Q5, Q6, Q8) and as recorded for the Q4 build used in Experiment 1. The reference is the least compressed arm, so every other arm is judged by how often it differs from it.

## What is held fixed

- The same physical node for every arm. Running one quantization on one machine and another elsewhere would mix hardware and thermal differences into the result.
- The same 40-question frozen set and the same frozen grader as Experiment 1 (Phase A, defined below).
- Temperature 0, seed 42, 400-token answer cap, 8192-token context, thinking off, the same system prompt, and one unscored warm-up question per arm.
- No other workload on the node during a run.
- Arm order is not fixed with Q4 first. It is either randomized or run as mirrored halves, so that time-of-day drift does not favour one arm. The model is fully unloaded between arms, and the next arm starts only after the CPU has returned close to its idle temperature.

## Provenance check before any model is used

A quantization comparison is only meaningful if the four files differ in nothing but the quantization. Before any full model file is copied or used, a header-only check compares the four:

- The metadata of the four files must be identical except for the declared file type.
- Tensor names and shapes must be identical, so only tensor storage types differ.
- The tokenizer and chat template must be identical.
- The template and parameter layers in the four published manifests must be identical.
- A cryptographic hash of every file is recorded.
- The Q4 arm must be the same build already used in Experiment 1, confirmed by its manifest digest.

Any mismatch blocks the experiment. The fallback would be to quantize all four from one higher-precision source, which would need its own decision. The check reads only the first few tens of megabytes of each file, so it cannot pull a full model by mistake.

## What is measured, and how arms are compared

Overall percentage correct is not enough: two arms can score the same while hiding several offsetting differences. Each non-reference arm is compared with the reference question by question:

- **Regression:** the reference answers correctly and the arm does not.
- **Improvement:** the arm answers correctly and the reference does not. Recorded separately, never netted away.
- **Exact McNemar test** on the regressions and improvements (the discordant pairs), two-sided, with a paired bootstrap 95 percent interval on the difference in percentage points.
- **Agreement:** for each question, whether the arm's answer text matches the reference exactly, and where the two first diverge. This needs no extra inference and is more sensitive than correct or incorrect.
- A per-question-type breakdown, plus speed and memory per arm.

One additional control: the Q4 arm uses the same build, node and settings as the 12 October run. Its 40 answers will be compared word for word with that run. If they are identical, decoding is deterministic and arm differences are due to quantization. If they differ, run-to-run noise is measured and regressions must exceed it to count.

## Context: the Q4 baseline from Experiment 1 (MEASURED, 12 October 2026)

In [experiment-1-bakeoff.md](experiment-1-bakeoff.md), Llama 3.1 8B on G3-5 (the Q4_K_M build) answered **17 of 40** correctly (42.5 percent, a CALCULATED percentage). By question type: absent answer 5 of 5, combining facts 2 of 10, factual recall 6 of 15, false premise 0 of 5, numeric 4 of 5.

This matters for the design. The baseline is low, not near 90 percent, so many questions will be wrong in every arm, and only the questions near the model's edge can show a quantization effect. That is the reason for the second phase below.

## What the 40-question set can and cannot detect

The table is **CALCULATED**, not measured. It is a simulation of the exact two-sided McNemar test at the 0.05 level under assumed scenarios of how often an arm regresses and improves against the reference. It shows the probability of detecting the stated loss at each number of paired questions.

| Assumed scenario | 40 questions | 100 | 200 | 300 |
|---|---|---|---|---|
| 2.5 pp net loss (5% regress, 2.5% improve) | 1% | 7% | 18% | 28% |
| 5 pp net loss (7.5% regress, 2.5% improve) | 3% | 24% | 54% | 74% |
| 5 pp net loss (5% regress, 0% improve) | 1% | 38% | 94% | 100% |
| 10 pp net loss (12.5% regress, 2.5% improve) | 20% | 70% | 96% | 100% |

![Chance of detecting a quality loss, by number of paired questions (calculated, not measured)](../figures/quantization-power.svg)

The real regression and improvement rates are unknown until the experiment runs; the scenarios only show how sample size limits what can be confirmed. One question is worth 2.5 percentage points at 40 questions. As an example of the limit (CALCULATED): 6 regressions against 1 improvement gives an exact two-sided p of 0.125, which is not significant.

## Method check: a dry run on Experiment 1 data (CALCULATED from MEASURED verdicts)

The analysis method was tested on the recorded per-question verdicts from Experiment 1, treating Gemma 3 12B as the reference. This is a check that the method works, not a quantization result: it compares different model families, not quantizations.

| Comparison | Difference | Regressions | Improvements | Exact McNemar p |
|---|---|---|---|---|
| Hermes 3 8B vs Gemma 3 12B | -27.5 pp (22 vs 33 of 40 correct; 95% interval -42.5 to -12.5) | 12 | 1 | 0.003 |
| Llama 3.1 8B vs Gemma 3 12B | -40.0 pp (17 vs 33 of 40 correct) | 16 | 0 | below 0.001 |

Corrected in version 1.4: earlier versions showed 26 against 32 for Hermes (p 0.070) and 17 against 32 for Llama, from scores that have since been corrected ([experiment-1-bakeoff.md](experiment-1-bakeoff.md)).

The lesson: on 40 questions, gaps of 27 to 40 points between model families are clear by this test. The uncorrected 15-point gap was not, and the simulation above shows that smaller gaps usually are not either. Quantization gaps are expected to be smaller than gaps between model families, so Phase A alone cannot confirm a small loss. The same check also reproduced the pooled generation speeds in Experiment 1's private run record to two decimals (pooled figures, not the medians shown on the Experiment 1 page; CALCULATED).

## Two phases

- **Phase A:** the existing 40 frozen questions. 4 arms x 40 questions = 160 scored answers, plus four warm-ups. This keeps the result directly comparable with Experiment 1.
- **Phase B:** about 60 harder questions aimed at items where a small change in probability could flip the answer. They are written, with their grading rule, and hashed before any Phase A result exists, so they cannot be shaped by what Phase A shows. Any new question type needs its own grader extension with unit tests, applied identically to every arm. Phase A stays on the original grader.

Phase A plus 60 questions is 100 paired questions. By the table above, 100 questions detect a 5-point loss only about 24 to 38 percent of the time under the two 5-point scenarios shown. A significance claim at that size would need about 200 to 300 paired questions, or fewer arms (reference against Q4 only) in a larger Phase B. Until then, the agreement metric and the intervals carry the result, and the write-up will say so.

## Reading the result

Because one question moves the score 2.5 points, the first pass is read cautiously: zero or one question worse than the reference is inconclusive; two is a possible loss that needs Phase B; three or more is a signal worth investigating. The target finding is not "highest quality" but the lowest quantization with no operationally meaningful loss. The final table will report, per arm, score, difference from the reference, regressions, improvements, speed, memory and file size, with a quality against speed chart.

## Safety and temperature

Temperature will be logged from the CPU digital sensor throughout. The run stops on a sensor fault, stale or missing telemetry, an operating-system thermal event or the wall-clock limit, the same fault-based policy the 12 October Experiment 1 runs used; it does not use the cumulative-minutes-at-limit cap of the visual-generation design. No temperature figures are given here because none have been collected for this experiment. Speed and memory per arm will be measured, not estimated, and are not predicted on this page.

## Limits

- One model, one node, one prompt format: results may not transfer to other models or hardware.
- Phase A alone cannot confirm a small loss, as shown above.
- The question set hands the model the passages it needs, so it tests answering from given text, not finding documents (corrected in version 1.4); see the limitations in [experiment-1-bakeoff.md](experiment-1-bakeoff.md).
- Nothing on this page is a result. See [roadmap.md](roadmap.md) for how this fits the wider plan.
