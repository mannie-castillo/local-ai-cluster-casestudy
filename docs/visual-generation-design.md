# Local visual generation: experiment design (version 1.2)

**Status: designed, paused, not run.** This page describes a planned experiment. No image or chart has been generated for it, no result exists, and none is claimed. Everything below is a design and a set of proposed thresholds, not a finding.

**Version 1.3 note.** A separate, exploratory image generation survey has since been run (two newer image models, six nodes, 107 pictures, plus 12 follow-up pictures added in version 1.4); see [image-generation-results.md](image-generation-results.md). It does not use this page's fixture bank, reviewer or decision rules, so it is not a result of this experiment. The status sentences on this page predate a technical run on 30 November 2026 that rendered this page's briefs with an older image model (16 of 16 images rendered, 5 of 8 chart specifications rendered; not scored, no reviewer, no revision rounds). That run is a render test, not a result of this experiment; no score exists and none is claimed. Two further details below are out of date: the thermal cap is now 6 hours in total at or above 80 C per model per node, and the proposed node roles were not used by the survey.

## Question

Which installed local model-and-tool combinations produce useful business graphics, detailed pictures and cartoons? Does controlled refinement improve them? And does a cascade (one model plans, another critiques) add value beyond giving a single model the same amount of extra work?

"Refinement" here means revising prompts, chart specifications or generated images. Training weights or building adapters is outside the experiment.

The intended output is a recommendation by task: best accurate charts, best detailed images, best cartoons, best revision workflow, and whether a cascade earns its extra time. It is deliberately not a single overall winner.

## Two routes

| Route | What the model does | What produces the artifact | Primary question |
|---|---|---|---|
| Charts and exact graphics | Writes a structured chart or layout specification | A fixed renderer that is the same for every model | Are the numbers, labels, layout and revisions correct? |
| Photographs, illustrations and cartoons | Generates pixels, or writes a prompt for an image model | A local open-weights image model | Is the image useful, coherent, detailed and faithful to the brief? |

For the chart route every text model gets the same schema and the same renderer. The specification is validated before rendering, the original data is never altered, and no model-written code is run to accommodate one model.

A text model that writes an excellent image prompt is a prompt planner. The resulting image is scored as the whole planner-plus-image-model system, not as native image generation by the text model.

## Fixture bank

Every brief uses invented business data and fictional subjects. Prompts, data, aspect ratio and required features are frozen before any candidate runs. Evaluator notes (what to check) are kept apart from the briefs and are never shown to a candidate.

The bank has ten fixtures in five categories:

- **Charts from data:** a grouped bar chart, a line chart with a missing value that must stay visibly missing (not zero, not interpolated), and a sales funnel with conversion rates.
- **Infographic:** a three-stage diagram where exact text, order and count are checked.
- **Poster:** a square poster with an exact headline and date and no other lettering.
- **Detailed photographic images:** a single product, a person using both hands on a tool, and a spatial scene with counted objects and left/right relationships.
- **Cartoons:** a single original mascot with specified accessories and colours, and a three-panel comic that needs a consistent character.

Later, and only after the main test, some fixtures would be reused in other styles (watercolor, isometric, clay-like 3D) as new cases, not as replacements for unsuccessful originals.

## Development and held-out split

Three fixtures (one chart, one product image, one cartoon) are **development** fixtures. Settings, prompts and workflows are tuned on these. Six other fixtures (two charts, the poster, and the person, spatial and comic briefs) are **held-out**: they are not used to tune settings or to choose cascade roles, and their content is not published here (they are described above only by type). The settings that win on the development set are frozen, then tested on the held-out set. The infographic is in neither group.

## Refinement types

On the development fixtures the first output is preserved as V0, then two fixed revision rounds are applied (V1, V2). Each round changes one named feature and names what must stay unchanged, for example recolouring one object while keeping composition and lighting, or enlarging chart labels while keeping every value. Each revision is checked for what changed, what should have stayed fixed, and any regression.

Three kinds of revision are kept distinct:

- **Prompt regeneration:** a fresh image from a revised prompt. It is never called an edit.
- **Image-to-image refinement:** the previous image is actually supplied to a model that accepts an image as input.
- **Masked edit:** a mask limits the region that may change.

If the installed tool cannot do an edit, that condition is recorded as not supported, and the regeneration condition runs instead. Prompt changes and settings changes are never mixed, so improvement is not credited to the wrong cause.

## Pilot

The first execution would be an inventory with a small completion check on each candidate, then a pilot of eight scored outputs: two text models on the development chart, twice each (4 outputs), and one image model on the development product and cartoon briefs with two fixed seeds each (4 outputs). A separate warm-up image runs first and is not scored. Run-time ceilings (20 minutes per image, two hours for the pilot) are proposed execution budgets, not speed expectations. A model that is missing or cannot do a mode is recorded as blocked or not supported; nothing is substituted or downloaded to fill the gap.

A poor-looking but valid image is a quality result, not a reason to rerun. Two consecutive technical failures pause that route.

## Cascade arms

The cascade starts only after a working baseline and a revision path exist, on three held-out-type cases (a chart, a spatial image, a comic) with two matched runs each, which is six paired cases. The same renderer is used within each comparison, so the experiment isolates the planner and the critic.

| Arm | Workflow | Text-model calls / renders |
|---|---|---|
| A, direct | Plan, then render | 1 / 1 |
| B, self-refinement | Plan, render, same model critiques and revises, render | 3 / 2 |
| C, cross-model cascade | Plan, render, a different model critiques, first model revises, render | 3 / 2 |
| D, independent alternatives | Plan twice independently, render both, pick the better by blind review | 2 / 2 |

![The four workflows to be compared (design only, not run)](../figures/visual-generation-workflows.svg)

B against C asks whether a different critic helps. C against D asks whether iterating beats simply generating another option. Each cascade is limited to one critique and one revision, and rounds are never added because a favoured model lost. Critics must list at most three observable defects, cite the requirement involved, and propose the smallest fix; they may not change the business data.

## Review

Outputs are viewed under anonymous IDs, in random order, at the same display size, without model or arm names. The plan is for a local vision model to act as one reviewer alongside human checks, and no automated reviewer may be the sole judge of its own improvement. With only one human rater the results are labelled exploratory.

**The vision reviewer has to be qualified first.** Before it is trusted to review anything, it is tested on a small set of hand-checked images where the correct findings are known, and its reviews are not used unless it passes. A pre-registered alternative reviewer is named in advance in case it fails. A text-only critic can check numbers, schema and prompt coverage but cannot judge hands, spelling in pixels or composition, and is not given those jobs.

Scoring is out of 100. For charts: data and scale accuracy 40, required labels and units 20, readability and layout 20, visual consistency 10, usable editable source 10. For images: brief adherence 30, detail and anatomy 25, composition 20, requested style 15, exact text 10. A wrong value, false trend, invented missing value or misleading scale makes a chart unusable regardless of its visual score.

Pass, fail, timeout, blocked, not supported and pending are kept as separate outcomes, and failures are never dropped from speed summaries. Successful-run latency, completion rate and usable-output rate are reported separately.

**Review time (CALCULATED, not measured).** A fleet-scale version of the batch was drafted with 44 review jobs at a 900 second budget each. 44 x 900 s = 39,600 s, or 11 hours, which is more than a six-hour window. Real review time is unmeasured, so the plan treats this as a reason to measure it in the pilot before booking a long run.

## Proposed node roles

These are a proposed layout, not a record of anything run:

- Two image-generation workers (G3-6 and G3-5) with identical software and model files, so one replication serves both.
- A vision reviewer on G3-4, a 32 GB node with a vision model and live temperature logging. It is unproven until qualified.
- Text planning on G3-2.
- Orchestration and viewing on the control machine, which does no AI work.
- G3-1, G3-3 and the Dell have no role in this experiment. If an image model and a critic must share a node, they run one after the other.

## Thermal rule

Each model run is capped by cumulative time at the CPU temperature limit: at most 5 minutes in total at or above 80 C per run, read from the CPU digital sensor. The count is never reset, and the run resumes only on the operator's decision. Fault-based stops still apply. The same cap applies to every node used in this experiment, and an unattended run needs that node's temperature limit read and logging confirmed first.

## Why it is paused

Nothing has been generated; the experiment is paused before its first run because readiness is incomplete:

- Temperature readiness (limit readings and logging) is not complete on every node it would use.
- The image workers' replication and pre-checks are still open.
- The reviewer qualification has not been run.
- A run script was written and dry-run checked, but never launched live.

One earlier observation is relevant, and it is not a benchmark. An older single-node image generation attempt on a worker reportedly reached about step 17 of 20 when it hit its 10 minute time limit, and saved no image. That is why the proposed ceiling is longer, and why the experiment states that a full CPU image benchmark should not be promised for one afternoon.

## Decision rules (proposed)

A refinement is kept when it fixes the requested feature without breaking a hard constraint or losing essential content. A cascade is called promising only if, on the six paired cases, it introduces no new critical chart errors, its median blind quality gain over self-refinement is at least 10 points out of 100, and it wins at least four of six comparisons (ties reported). It must also improve the usable-output rate or give a gain worth the measured extra time. These are practical selection thresholds, not statistical significance claims. If a cascade cannot beat the equal-render alternatives, the simpler workflow is used.
