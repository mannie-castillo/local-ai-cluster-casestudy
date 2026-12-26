# Local image generation: first measured results (version 1.3, extended in version 1.4)

**Status: exploratory capability survey, run 30 November to 1 December 2026, with a 12-picture follow-up on 4 and 5 December.** Every picture below was rendered on the cluster's CPUs, with no GPU and no internet connection. Render success, times and memory use are measured. Whether a picture matches its prompt was judged by eye and is not a score. There are a few pictures per capability, usually one seed each, so this is a map of strengths and weaknesses, not a ranking of models or nodes.

This survey is separate from the formal visual generation experiment in [visual-generation-design.md](visual-generation-design.md). That experiment (fixed fixture bank, a qualified vision reviewer, revision rounds and cascades) has not been scored or completed; only the 30 November technical render test below used its briefs.

## What was run

| Date | Run | Model | Nodes | Pictures rendered |
|---|---|---|---|---|
| 30 November | Six-node render test with charts | Stable Diffusion 1.5, 14 steps | G3-1 to G3-6 | 16 of 16 images; 5 of 8 chart specifications rendered (3 refused by the renderer's schema check) |
| 1 December | First pictures with the new models | Z-Image-Turbo, FLUX.2 klein 4B | G3-6 | 2 of 2 |
| 1 December | One-word text check ("test") | both new models | G3-2, G3-4 | 4 of 4 |
| 1 December | Capability round 1: 12 capabilities | both new models | G3-1 to G3-6 | 26 of 26 |
| 1 December | Capability round 2: counting retest, more seeds, harder text | both new models | G3-1 to G3-6 | 81 of 81 |
| 4 to 5 December | Follow-up round (v1.4): new seeds, larger sizes | both new models | G3-1, G3-2, G3-4 | 12 of 12 |

**The models.** Stable Diffusion 1.5 was the first candidate. It rendered 16 of 16 images in the six-node run, and six pictures re-rendered with the same seed were byte-identical to an earlier run, several on a different node. But it followed briefs poorly (wrong colours and counts, garbled text; judged by eye, not scored), so two newer open-weights models were added: **Z-Image-Turbo** (about 6 billion parameters according to its publisher, not measured here; 8 steps) and **FLUX.2 klein 4B** (4 steps). Both are released under the Apache 2.0 licence, and both ran as 8-bit (Q8_0) builds through the open-source stable-diffusion.cpp command-line tool. FLUX.2 klein 4B was copied to all six HP nodes and Z-Image-Turbo to five, from the control machine; the nodes themselves have no internet access. G3-1, which is never restarted remotely, took part under its own approval and was not restarted.

**How the runs were controlled.** Each node was booked exclusively for its run and ran one picture at a time. Each job checked free memory before every picture and released its own booking when it finished. It also tracked cumulative time at the CPU temperature ceiling, with one counter per model per node (see Thermal behaviour). Before any live run, each job was dry-run on every node and reviewed.

## Speed and memory (measured)

At 512 x 512, measured while up to six nodes rendered at once, so these are not quiet-node benchmarks. Memory figures are binary gigabytes (GiB):

| Model | Pictures (round 2) | Time per picture | Median | Peak memory of the render |
|---|---|---|---|---|
| FLUX.2 klein 4B | 43 | 360 to 450 s | 395 s (about 6.6 min) | up to about 7.6 GiB |
| Z-Image-Turbo | 34 | 805 to 1,043 s | 915 s (about 15 min) | up to about 10.2 GiB |

Larger pictures cost more. Across both rounds, 768 x 512 or 512 x 768 took about 500 s with FLUX.2 (6 pictures, peak about 8.5 GiB); in round 1 the same sizes took 1,269 to 1,410 s with Z-Image-Turbo (2 pictures, peak about 11 GiB). Z-Image-Turbo at those sizes was run only on the 24 GB and 32 GB nodes; on a 16 GB node it is untested.

All 107 pictures of the two capability rounds rendered: there were no failures, timeouts or memory stops. No node restarted, and the operating system logged no unclean-restart, critical-thermal-shutdown or firmware processor speed-limit event during either round.

## What the models got right and wrong (judged by eye)

![Counting by requested number: FLUX.2 klein 4B and Z-Image-Turbo, second round](../figures/image-counting.svg)

**Counting is the clearest weakness.** In round 1, five apples in a row came out wrong in 3 of 3 pictures (3, 3 and 6 apples). Round 2 retested counting with 2, 3, 4, 5 and 7 apples on plain backgrounds, with several seeds:

- Two and three apples were mostly right. Seven was never right (0 of 6).
- Wrong counts snap to tidy layouts: a 3 x 3 grid of nine or a ring of eight when asked for seven, a cross of five when asked for three. Twice, FLUX.2 drew two apples when asked for four; one of those is near identical to its two-apple picture.
- Overall, the exact count was right in 8 of 17 pictures for FLUX.2 and 11 of 17 for Z-Image-Turbo. With three to five pictures per count, the difference between the models is not established.

**Text inside pictures is good for short phrases, weaker for sentences.**

- **The one-word check:** "test" was spelled exactly in 4 of 4 pictures, on a poster and on a painted shop sign.
- **Round 1:** a three-word book title and a three-line menu board were spelled exactly in 5 of 5 pictures.
- **Round 2 (harder text),** every requested word spelled exactly:
  - **Z-Image-Turbo:** 8 of 9 pictures. It spelled a seven-word sentence exactly in both pictures, but set it over six lines when one line was asked for. Its one miss was "JAZ" for "JAZZ" on a poster.
  - **FLUX.2 klein 4B:** 8 of 12 pictures. It was reliable on short signs ("SALE", "MAPLE AVENUE", the book title, the menu). It garbled the seven-word sentence in both pictures, dropped a word from a poster in one, and wrote "untl" for "until" in small print once.
- **Layout:** neither model kept a requested line layout: the two-line poster came out in four or five lines (0 of 4), and the one-line sentence in three or six lines (0 of 4).

**Most other capabilities were handled well:** colour and position binding (a blue cube on a red sphere with a yellow cone to the left), hands holding a cup, watercolour and pixel-art styles, a rainy night street with reflections, fur detail, and a flat diagram-style map. Hands looked natural, but fingers were often partly hidden, so a five-finger count could not always be confirmed.

**Weaker:**
- A group scene ("two old men playing chess while a young woman watches") was wrong in every FLUX.2 picture in round 2 (2 of 2: wrong people or roles), and only partly right in round 1. Z-Image-Turbo got it right in both rounds (one picture per round).
- A glass of water with ice came out with milky, non-transparent water in 3 of 3 round-2 pictures (round 1 passed both pictures without checking transparency).
- FLUX.2 filled background neon signs with made-up characters.

**Totals.**
- **Round 1 (as graded):** 21 of 26 pictures matched every check, 2 were partly right and 3 were wrong (all three were counting).
- **Round 2 (as graded):** FLUX.2 had 29 of 47 fully right, 4 partly right and 14 wrong. Z-Image-Turbo had 25 of 34 fully right, 2 partly right and 7 wrong.
- **Why round 2 has more failures:** it was built to find weaknesses, with counting, harder text and repeated seeds.

**How the pictures were judged.** In round 1 the coordinating AI session looked at every picture. In round 2, three AI reviewer agents looked at all 81 pictures against a written "what to check" line for each prompt. The coordinating session spot-checked four of their verdicts, and all four agreed. The reviewers graded line layout inconsistently, so spelling is reported separately from layout above. No human scored the pictures and no blind protocol was used, so these judgements are exploratory.

## Follow-up round: 12 more pictures, three at 1024 x 1024 (version 1.4)

Run on the night of 4 to 5 December 2026 on G3-1, G3-2 and G3-4. All 12 pictures rendered, with no failures, timeouts or memory stops. Seventeen were planned; the other five were assigned to G3-6, which was off, and have not been made.

| Size | Model | Pictures | Time per picture | Peak memory of the render |
|---|---|---|---|---|
| 512 x 512 | Z-Image-Turbo | 7 | 853 to 979 s | about 10.2 GiB |
| 512 x 768 and 768 x 512 | Z-Image-Turbo | 2 | 1,507 and 1,490 s | about 11.0 GiB |
| 1024 x 1024 | FLUX.2 klein 4B | 2 | 1,285 and 1,523 s (about 21 and 25 min) | about 12.6 GiB |
| 1024 x 1024 | Z-Image-Turbo | 1 | 3,561 s (about 59 min) | about 15.1 GiB |

Up to three nodes rendered at once, and another test ran from the same control machine for part of the time. The 1024 x 1024 pictures were made only on the 32 GB nodes; 16 GB and 24 GB nodes are untested at that size.

**Judged by eye:** 11 of 12 matched their prompt and one was partly right. The miss was FLUX.2 klein 4B at 1024 x 1024: the book title came out as "THE QUET HARBOR". It was graded partly right; a similar one-letter miss in round 2 ("JAZ") was graded wrong, so this grade is on the lenient side. Some details could not be confirmed, such as every finger on hands partly hidden by a cup.

**What this does not show:**
- It is not a comparison of the two models, because they were given different prompts.
- It is not evidence that 1024 x 1024 is better or worse than 512 x 512, because no picture was repeated with the same seed at both sizes.
- It had no counting prompts and none of the harder text prompts from round 2, the areas where both models failed most.

Three AI reviewer agents judged the pictures against a written check for each prompt. The coordinating session looked at three of the 12 and agreed, and a separate reviewing agent then corrected some details. No human scored them.

## Sample pictures

Sixteen of the 81 round-2 pictures, hand-picked to show both strengths and failures (not a random sample). They are shown as rendered at 512 x 512 (only the embedded generation-settings text was removed from the files); nothing was retouched.

| | |
|---|---|
| ![Z-Image-Turbo: the sentence spelled exactly, but over six lines](../figures/image-samples/text-sentence-z-image.png) | ![FLUX.2 klein 4B: the same sentence garbled](../figures/image-samples/text-sentence-flux2.png) |
| **Text, right.** Z-Image-Turbo spells "Every small step counts toward the goal." exactly, but over six lines when one was asked for. | **Text, wrong.** FLUX.2 klein 4B, same prompt: "Ever ynall step / counts arawoth / the ge geal." |
| ![Z-Image-Turbo: nine apples in a 3 x 3 grid when seven were asked for](../figures/image-samples/count-seven-z-image.png) | ![FLUX.2 klein 4B: two apples when four were asked for](../figures/image-samples/count-four-flux2.png) |
| **Counting, wrong.** Asked for seven apples, Z-Image-Turbo drew a 3 x 3 grid of nine. | **Counting, wrong.** Asked for four apples, FLUX.2 klein 4B drew two. |
| ![Z-Image-Turbo: five apples in a row, correct](../figures/image-samples/count-five-row-z-image.png) | ![FLUX.2 klein 4B: elderly woman holding a cup of tea with both hands](../figures/image-samples/hands-flux2.png) |
| **Counting, right.** Five apples in a row (Z-Image-Turbo). In round 1 the same request failed in 3 of 3 pictures. | **Hands and face.** FLUX.2 klein 4B: both hands on the cup, natural grip; not every finger is visible. |
| ![Z-Image-Turbo: watercolour fishing village](../figures/image-samples/watercolor-z-image.png) | ![FLUX.2 klein 4B: book cover titled THE QUIET HARBOR above a lighthouse](../figures/image-samples/book-title-flux2.png) |
| **Style.** A watercolour fishing village (Z-Image-Turbo). | **Short text, right.** "THE QUIET HARBOR" in gold serif letters (FLUX.2 klein 4B). |
| ![Z-Image-Turbo: five apples in a cross when three were asked for](../figures/image-samples/count-three-z-image.png) | ![FLUX.2 klein 4B: eight apples in a ring when seven were asked for](../figures/image-samples/count-seven-flux2.png) |
| **Counting, wrong.** Asked for three apples, Z-Image-Turbo drew a cross of five. | **Counting, wrong.** Asked for seven apples, FLUX.2 klein 4B drew a ring of eight. |
| ![Z-Image-Turbo: poster reading SUMMER JAZ NIGHT with a stray white bar](../figures/image-samples/poster-z-image.png) | ![FLUX.2 klein 4B: poster reading SUMMER JAZZ JULY 14 CITY PARK, NIGHT missing](../figures/image-samples/poster-flux2.png) |
| **Poster, wrong.** Z-Image-Turbo writes "JAZ" for "JAZZ" and adds a stray white bar; four lines where two were asked for. | **Poster, wrong.** FLUX.2 klein 4B spells everything it writes correctly but drops "NIGHT"; four lines where two were asked for. |
| ![Z-Image-Turbo: street sign reading MAPLE AVENUE](../figures/image-samples/street-sign-z-image.png) | ![Z-Image-Turbo: two old men playing chess while a young woman stands and watches](../figures/image-samples/chess-z-image.png) |
| **Short text, right.** "MAPLE AVENUE" on a street sign (Z-Image-Turbo). | **Group scene, right.** Two old men play chess while a young woman watches (Z-Image-Turbo). |
| ![FLUX.2 klein 4B: one old man playing chess against a young woman](../figures/image-samples/chess-flux2.png) | ![Z-Image-Turbo: glass of water with ice and lemon, water milky](../figures/image-samples/glass-z-image.png) |
| **Group scene, wrong.** Same prompt, FLUX.2 klein 4B: one old man, and the young woman plays instead of watching. | **Transparency, partly right.** Ice and lemon are right, but the water is milky and the table does not show through (Z-Image-Turbo). |

The three 1024 x 1024 pictures from the follow-up round (all three are shown, including the misspelled one; as rendered, with only the embedded generation-settings text removed):

| | |
|---|---|
| ![FLUX.2 klein 4B at 1024 x 1024: book cover misspelled THE QUET HARBOR above a lighthouse](../figures/image-samples/large-book-title-flux2.png) | ![Z-Image-Turbo at 1024 x 1024: elderly woman holding a glass cup of tea with both hands](../figures/image-samples/large-hands-z-image.png) |
| **Short text, wrong.** Asked for "THE QUIET HARBOR", FLUX.2 klein 4B dropped the I. | **Hands and face.** Z-Image-Turbo: natural grip and face; not every finger is visible. |
| ![FLUX.2 klein 4B at 1024 x 1024: rainy city street at night with neon signs and umbrellas](../figures/image-samples/large-city-street-flux2.png) | |
| **Complex scene.** FLUX.2 klein 4B: reflections match the lights, but the sign text is character-like shapes that were not checked for meaning, and one person walks in front of a car. | |

## Thermal behaviour

Like the text models, the image models drive these 35-watt CPUs to the 80 C reporting ceiling of the digital sensor on every picture. Under the current operating rule a model may spend at most 6 hours in total at or above 80 C on one node, counted separately for each model, and fault stops still apply. (This replaced the 5-minute rule in the design page.) In rounds 1 and 2 the most time at the ceiling during one picture was about 21 minutes (1,231 s, a 768 x 512 Z-Image-Turbo picture in round 1); at 512 x 512 it was about 15 minutes (881 s). The 1024 x 1024 Z-Image-Turbo picture spent about 56 minutes there (3,371 s). The highest cumulative counter was 10,191 s (about 2.8 hours) after round 2 and 13,865 s (about 3.9 hours) after the follow-up round, about 64 percent of the limit.

## What this means for the cluster

- **Pictures are practical, but slow.** At 512 x 512, each picture takes about 6 to 7 minutes with FLUX.2 klein 4B, or about 15 minutes with Z-Image-Turbo, so six nodes would produce roughly 24 to 55 pictures an hour (CALCULATED from the median times, not measured as a throughput).
- **Use the image model for pictures, not for anything exact.** Exact counts, long sentences and fixed layouts should come from a renderer (the chart route of the design) or be checked by a person. This matches the text models' weak point: exact multi-constraint work.
- **Large pictures cost much more.** At 1024 x 1024, two FLUX.2 pictures took 21 and 25 minutes and one Z-Image-Turbo picture took 59 minutes.
- **Next:** the formal experiment still needs its vision reviewer qualified before any automated scoring.
