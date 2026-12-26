# Roadmap

Four completed experiments answer "what can these models do on this hardware" at the level of answering from given text, reasoning, document grounding and demanding practical work. The next experiment asks whether larger models, or a model-plus-solver workflow, overcome the weakness the fourth one found. All of it feeds one deliverable: an evidence-based routing system that chooses not only which model answers a request but which verified tool or workflow the task requires.

## Version 1.4 update (December 2026)

- **Live cascade: tested, no gain.** With a rule that cannot see the answer key, small-model-first routing scored 32 of 40, the same as the 4B model alone, in about 2.4 times the time ([live-cascade.md](live-cascade.md)). One run, on the questions the rule was designed on; not a held-out test.
- **Images: 12 follow-up pictures,** including the first three at 1024 x 1024 ([image-generation-results.md](image-generation-results.md)).
- **Experiment 1 scores corrected** ([experiment-1-bakeoff.md](experiment-1-bakeoff.md)).
- **Big-model trial: one model run, not reported here.** A larger model that was not on the original list, Qwen3.8 27B, was run on G3-4 in December 2026; its results are not part of this version.

## Version 1.3 update (December 2026)

- **Image generation: first measured results.** Two open-weights image models rendered 107 of 107 pictures on all six HP nodes; counting and long text are the weak points ([image-generation-results.md](image-generation-results.md)). This is an exploratory survey; the formal visual generation experiment has not been scored or completed.

## Version 1.2 update (November 2026)

- **Two experiments designed, not run.** A quantization quality curve for one model on one node ([quantization-curve-design.md](quantization-curve-design.md)) and local visual generation for business visuals, which is paused ([visual-generation-design.md](visual-generation-design.md)). Neither has results.
- **Model preservation: the Dell cold archive is complete** and the archive ledger is written.
- **Big-model trial: still planned, not run.**

## Version 1.1 update (October 2026)

- **Retrieval method: decided provisionally.** Keyword search (BM25) is the working retriever, with a hybrid of keyword and embedding search as the alternative; the three methods tested were not distinguishable on 60 questions, and cross-language questions are the weak point. Full report in [retrieval-bakeoff.md](retrieval-bakeoff.md).
- **Sustained load and a real tool pipeline: measured.** Hours of unattended load with no failed requests, and a small model driving a slide-deck builder end to end. Full report in [soak-and-deck-pipeline.md](soak-and-deck-pipeline.md).
- **Big-model trial: planned, not run.** Qwen3 30B-A3B and Gemma 4 26B on G3-4 (32 GB DDR4-2400) and gpt-oss 20B on G3-1 (32 GB DDR4-2400) are planned. No results exist yet and none are claimed. The big-model trial is a load-and-fit check only (does the model load, how much memory it uses); it is separate from Experiment 3, which has its own design.

## Where things stand

| Workstream | Status | Next milestone |
|---|---|---|
| Experiment 1, bake-off | Complete | None |
| Live cascade (v1.4) | Complete, one run on the questions the rule was designed on (not held-out); no gain over the small model alone | A repeat needs held-out questions and a wider gap between the two models; not scheduled |
| Experiment 2, reasoning | Complete, exploratory | None |
| R5, document intelligence | Pilot complete | 24-case held-out evaluation, deferred pending decision |
| Operational Depth-1 | Pilot complete, verified, exploratory | Expand D3 to three or more validated recovery scenarios per model (folded into Experiment 3) |
| Experiment 3, larger models and model-plus-solver | Protocol drafted, awaiting operator review; not run | Resource-fit trial on G3-1 (32 GB DDR4-2400), then the three-capability comparison |
| Model preservation | Dell cold archive complete and hash-verified (23 October); ledger written | Copy the ledger into the archive (its own approval); place a second copy of the one large model held only on the control machine |
| Sustained load and chat-to-deck pipeline (v1.1) | Measured | Find why one expected text string is missing from some PDFs; explain the slower second G3-6 run |
| Retrieval bake-off (v1.1) | Closed; keyword search chosen provisionally | Score the two remaining embedding models when a monitored run is approved; improve cross-language retrieval |
| Big-model trial | One model outside the original list run in December 2026, not yet reported; the listed models planned, not run | Runs on G3-4 and G3-1, each under its own approval |
| Quantization quality curve (v1.2) | Designed, not run | Confirm the four model files and their provenance, then the first monitored run |
| Local visual generation (v1.2) | Designed, paused, not scored or completed (a 30 November render test used its briefs); exploratory image survey measured (v1.3), with 12 follow-up pictures (v1.4) | Qualify the vision reviewer before any automated scoring |
| Control-machine independence from the staging drive | Evidence folder copied and count-verified (23 October); installer folder copy started and paused incomplete, not claimed; of 37 references, 32 repointable, 4 gated, 1 historical; repointing not yet recorded as complete | Approve the gated items, then a controlled drive-absent test |

## What Operational Depth-1 established

The pilot ran all three tracks on all four models: 12 sessions, 6 independently verified successes, no timeouts or safety stops. Full report in [operational-depth-1.md](operational-depth-1.md). Three things carry forward:

- **All four models failed the same feasible 12-constraint schedule** (a deterministic checker had proved it feasible). The evidence supports investigating a model-plus-solver workflow: the model extracts the constraints, a deterministic solver computes and a verifier checks the plan, and the model explains the verified result. This is an observed limitation on one problem and a design opportunity, not a general claim about models of this size, and the workflow itself has not been tested yet.
- **All four models handled incident diagnosis and revision.** Consistent with every earlier experiment: these models update well on new evidence.
- **Recovery separated the models on one workflow with three faults** (Qwen fixed all three on its first attempt, Llama succeeded on its second, Hermes and Gemma not within three). One workflow, not three independent scenarios. A signal to expand, not a ranking.

The original 12-session scorecard, cases and evidence are immutable. They will not be rescored because a different architecture would have solved D1.

## Experiment 3: larger models, and the model-plus-solver workflow

The central design question, set by Depth-1: for rule-governed tasks, does a larger model help, does a solver help, or both? The experiment separates three capabilities and scores each independently as well as the end-to-end task:

1. **Constraint extraction.** Can the model translate natural-language requirements into correct structured constraints, including dependencies, prohibitions and exceptions? This is the step where the model adds value and where it can silently get a requirement wrong. Smaller and larger models are compared on extraction before any pipeline improvement is attributed to model size.
2. **Constraint solving and verification.** Can a deterministic solver produce a feasible plan from those constraints, and can an independent verifier validate it? The solver guarantees satisfaction whenever extraction was correct and the solver represents the constraints faithfully.
3. **Explanation.** Can the model accurately explain the verified solution without changing or misrepresenting its requirements?

Three arms are compared: smaller models attempting difficult planning directly; larger models attempting the same problems directly; and extraction plus verified solver plus explanation. The original 12-constraint D1 case is a starting diagnostic, not fresh held-out material. Additional independently validated planning cases at graded difficulty, and at least three validated D3 recovery scenarios per model covering distinct failure modes, are prepared before the comparison runs.

Candidates in the 20B to 32B range, each with a hash-verified staged copy on the cluster (gpt-oss 20B and DeepSeek-R1 32B were recorded on G3-1 in the 6 October inventory, to be re-read before use; the others would be placed there under their own approval): gpt-oss 20B, DeepSeek-R1 32B, Mistral Small 24B, Qwen3 30B-A3B, and optionally Qwen3.8 27B. The test node is G3-1 (32 GB DDR4-2400), with matched smaller-model baselines run on the same node so hardware differences cannot be mistaken for model differences. An existing baseline informs the feasibility plan: gpt-oss 20B already ran on G3-1 (32 GB DDR4-2400) in Experiment 1, scoring 27 or 28 of 40 at 6.6 tokens per second, so it is a known-feasible first candidate for the resource-fit phase rather than a first attempt at a large model on that machine.

Phases, each with its own approval gate:

1. **Readiness.** Read-only assessment of the node's memory, storage, thermal telemetry and software state, using existing records.
2. **Resource fit.** One model at a time: does it load, how much memory does it use, does it page, what is its practical context ceiling, how fast does it generate. A short bounded run, then a verified clean stop of the inference process (the machine is not shut down or restarted by an agent or remote command). No benchmarking yet.
3. **The three-capability comparison** on the planning and recovery cases, small and large models on the same node.
4. **Practical value.** Verified task completion per wall-clock minute for every arm. The question is not whether the big model is more accurate but whether it, or the solver workflow, completes more verified work per minute, or enough more correct work to justify being several times slower.

Two constraints shape this experiment. The test node is never restarted by an agent or remote command, so the plan uses a portable, non-installed inference runtime run as a temporary process, which must be shown to start, stop and clean up without touching the existing installation. And the node currently lacks the thermal logging the monitoring policy requires, which must be resolved before any monitored inference.

Generation speed for 20B to 32B models on this node is not yet measured; the resource-fit phase measures it. The resource-fit phase exists to find out which of these models are usable at all before investing a benchmark in them.

## The routing system

The destination. Based on what has been measured so far, the shape is:

- a fast small model (the 4B model in Experiment 1, the 8B models in Experiment 2), where it was among the fastest and most accurate on those sets, as the default for straightforward requests;
- escalation to a 12B or 14B model only for request types where a live cascade test shows it pays; the first test, on Experiment 1's questions, did not ([live-cascade.md](live-cascade.md));
- the retrieval pipeline for anything that should be grounded in the private corpus;
- a model-plus-solver workflow for exact planning and scheduling, because no model tested did it alone;
- a larger model for the hardest reasoning, or for constraint extraction, only if Experiment 3 shows a measurable gain in verified work;
- and a human approval step for tasks where a wrong answer matters, because the models did not resolve the one conflicting-evidence case tested.

Each rule in that table should trace to a measured result. That is the standard the whole project is held to.

## Model preservation

A side workstream (status verified through 28 October 2026). The goal is that every operational model has at least one hash-verified copy on a cluster node other than the original download drive, with a cold archive on the Dell (16 GB DDR4-2400) holding the models that had no other durable copy. The Dell archive is complete: the transfer that was interrupted at 17 of 83 files on 14 October resumed and finished on 23 October 2026, and all 83 files were independently re-hashed on the node. An archive ledger listing every model and where its verified copies are was written the same day; copying the ledger into the archive is its own approval step. Every copy-allowed model from the original download set now has at least one hash-verified copy on a cluster machine. One large model downloaded later, a candidate for a future load test, is still held only on the control machine's storage; a second copy needs its own approval. Further cold copies were added on 27 October; a cold copy is stored, not registered or used. The staging drive is the original download drive. Its evidence folder was copied to another drive and count-verified on 23 October 2026; the copy of its installer folder was started the same day and paused incomplete, so no verified copy of that folder is claimed. Its copy-allowed models each have at least one hash-verified copy on a cluster machine, as stated earlier in this section. A related sweep found 37 active references to that drive on the control machine and none on the cluster nodes inspected (G3-1 was not inspected; changes there need their own approval); 32 can be repointed with reversible, hashed changes, 4 are gated pending approval, and 1 is a historical record that needs no change (32 + 4 + 1 = 37). Independence from the drive is claimed only after the repointing is complete and a controlled drive-absent test passes.
