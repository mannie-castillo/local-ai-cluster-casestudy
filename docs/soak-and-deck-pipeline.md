# Sustained load and the chat-to-deck pipeline (version 1.1)

**Dates:** 22 and 23 October 2026.
**Status:** measured, reviewed against the pulled evidence files, unattended runs. No temperature measured in any of these runs.

## Question

The four experiments in version 1.0 answered "can the models do the work". These runs ask two practical follow-up questions:

1. **Does the cluster hold up under hours of unattended load?** No failed requests, no slowdown, every model unloaded at the end.
2. **Can a local model drive a real tool end to end?** A request goes in, a finished slide deck (PowerPoint and PDF) comes out, with nobody watching, and a separate service checks the result.

## Overnight soak on G3-2 and G3-5

Two 16 GB DDR4-2400 nodes ran a mixed load from 02:00 to 05:39 (3 h 39 min) with several models taking turns: Qwen3 4B Instruct as the baseline, plus Qwen3 14B, Qwen3 4B, Hermes 3 8B, Llama 3.1 8B and Qwen2.5 Coder 7B.

![Overnight soak: hourly median throughput of Qwen3 4B Instruct on G3-2 and G3-5](../figures/soak-stability.svg)

| Measure | Result |
|---|---|
| Requests | 1,355 |
| Failed requests | 0 |
| Slowdowns under the plan's rule | 0 (rule: below 50 percent of the node's start-of-run median for 3 requests in a row) |
| Qwen3 4B Instruct, hourly median of long answers (100 or more output tokens) | G3-2 10.595 to 10.62 tokens per second; G3-5 10.58 to 10.59 |
| Models left loaded at the end | 0 on every node |

The throughput line is flat to within about 0.03 tokens per second across the run on both nodes. The hourly medians rest on 4 to 10 long answers per hour, so they show stability, not a precise speed.

**A correction made before publication.** An earlier internal status line gave hourly values of about 12.5 to 12.7 tokens per second. Those came from the soak script's summary table; a recompute from the raw request files did not reproduce them, and the cause is not established. The figures here are true medians (for an even count, the mean of the two middle values) recomputed from the raw request files, restricted to long answers. The internal record carries a correction line; the original line was left unchanged.

**A long-context check** ran in the same window: a 2,050-token prompt took about 53 to 54 seconds to read cold (about 38 to 39 prompt tokens per second) and about 0.2 seconds when repeated (prompt cache), on both nodes.

**One method artifact, recorded rather than hidden.** The plain Qwen3 4B model (the variant that writes out its reasoning) scored 0 of 35 on the soak's short quiz on G3-2. That is not a model failure: the quiz allowed 16 output tokens, and this model spends them on visible reasoning before it reaches an answer. Its timed long answers are valid.

Limits: only the short quiz questions were scored; the long answers were not checked for accuracy. No temperature was measured, so the absence of throttling is inferred from throughput only.

## Chat to slide deck, fully unattended

A local model on G3-4 (32 GB DDR4-2400) writes a structured deck outline from a short request. A processing service on G3-6 (24 GB DDR4-2400) builds the PowerPoint file and a PDF, then runs 12 automatic checks on the result, one of which confirms that the expected slide text appears in the PDF's text layer. Each model got 10 jobs.

![Chat to slide deck: results per model over 10 unattended jobs each](../figures/deck-pipeline.svg)

| Model, run | Passed all 12 checks | Built, 11 of 12 | No deck | Median per deck |
|---|---|---|---|---|
| Qwen3 4B Instruct, overnight | 10 | 0 | 0 | 68.1 s |
| Hermes 3 8B, overnight | 8 | 2 | 0 | 118.05 s |
| Qwen3 8B, extension run 1 | 10 | 0 | 0 | 126.55 s |
| Qwen3 8B, extension run 2 | 10 | 0 | 0 | 129.15 s |
| Qwen3 14B, extension run 1 | 4 | 4 | 2 | 238.5 s |
| Qwen3 14B, extension run 2 | 4 | 4 | 2 | 240.2 s |

What the numbers say:

- **Every deck that was built had 10 slides and a PDF.** In the overnight run, all 20 outlines were valid on the first attempt; no repair call was needed.
- **Every failed check is the same check.** All 10 failures (2 for Hermes 3 8B, 8 for Qwen3 14B across both runs) are one expected text string missing from the PDF's text layer: a title, a subtitle or a bullet that is in the slide but not found in the PDF text. The cause is not yet known.
- **The Qwen3 14B "no deck" jobs (2 in each run, the same 2 jobs both times)** produced outlines that were still invalid after the automatic repair attempt (for example, a subtitle longer than the 120-character limit).
- **The second extension run repeated the first one's pattern:** the same counts and the same kinds of failure, not identical files.
- **Smaller was better here.** The 4B model had a perfect record and the 14B model was the least reliable. The 14B times (about 3.5 times the 4B's, calculated from the medians) were measured while a soak loaded the build node, so the speed gap is not a like-for-like comparison.

Limits: slide content accuracy was not checked; only structure and the 12 automatic checks were. The extension timings were measured while a soak run loaded the build node, so they are not quiet-node benchmarks. Times are true medians of the total time per built deck. No temperature was measured.

## Extension soak on G3-6 with larger models

G3-6 (24 GB DDR4-2400) was not used in the overnight soak, so it ran two soaks of about 3.5 hours each with Qwen3 4B Instruct, Gemma 3 12B and Qwen3 14B taking turns. Run 1 was in the morning, run 2 overnight.

![Extension soak on G3-6: median throughput per model in run 1 and run 2](../figures/soak-g36-runs.svg)

| Model | Run 1 median, tokens per second | Run 2 median, tokens per second |
|---|---|---|
| Qwen3 4B Instruct | 8.19 | 7.62 |
| Gemma 3 12B | 3.015 | 2.71 |
| Qwen3 14B | 2.61 | 2.555 |

- 516 requests in run 1 and 509 in run 2, with 0 failures in either.
- **Every model was about 2 to 10 percent slower in run 2.** Within run 1, the 4B model's start and end checks fell from 7.89 to 6.81 tokens per second (2 long answers each); run 2 started near that lower level (6.77) and held it (6.78). The cause is not established. Without temperature data it cannot be attributed to heat.
- Part of each G3-6 run shared the machine with the deck build service, so these are not quiet-node benchmarks. They were measured with a different load mix and selection of answers, so they are not directly comparable with the overnight soak figures above.
- Short quiz only: the 4B model scored 42 of 47 and 41 of 46, Qwen3 14B 23 of 26 in both runs, Gemma 3 12B 26 of 26 and 25 of 25. Long answers were not checked for accuracy.

## What this adds to the capability map

- The cluster can run unattended for hours across several nodes and models with no failed requests, and in these runs every model was unloaded at the end (the cleanup step ran each time; that it always runs is not claimed).
- A small model can drive a real document-building tool end to end, with 10 of 10 decks passing all 12 checks, at a median of 68.1 seconds per deck on this hardware.
- Bigger models are not automatically better for structured output: on this task the 4B model was more reliable than the 14B, over 10 jobs each.
- The open items are specific: why one expected string goes missing from some PDFs, and why G3-6 was slower in its second run.
