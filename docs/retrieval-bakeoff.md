# Retrieval bake-off: keyword search, hybrid and embeddings (version 1.1)

**Dates:** 23 and 24 October 2026.
**Status:** measured; comparison closed by the operator on 24 October 2026. Decision provisional.

## Question

R5 (version 1.0) found that retrieval was not the bottleneck in its pilot. Before building more on retrieval, this test asks which retrieval method should be the working default on this hardware: classic keyword search, embeddings, or a hybrid of both.

## Design

- **Collection:** the private knowledge corpus, split into 10,578 indexed passages. It is not published.
- **Questions:** 60 test questions, each with one known target document: 48 in English and 12 in Spanish asking about English text. The 60 questions, their target documents and the index were frozen and hashed before the scored runs. One earlier keyword-search preview on the same questions ran before the freeze; it is kept, and the scored keyword result had the same aggregate scores.
- **Methods compared:** keyword search (BM25); embeddings only (nomic-embed-text, the embedding model already used on the retrieval host); and a hybrid that combines keyword and embedding results.
- **Score:** recall at 5, strict: the question counts as found only if the exact target document is among the top 5 results. 95 percent Wilson intervals per method.
- **Decision rule, set before the run:** differences under about 10 points at this sample size are treated as not distinguishable.

## Results

![Retrieval bake-off: recall at 5 for keyword search, hybrid and embeddings only](../figures/retrieval-bakeoff.svg)

| Method | All 60 (95% interval) | English, 48 | Spanish about English text, 12 |
|---|---|---|---|
| Keyword search (BM25) | 83.3 (72.0 to 90.7) | 95.8 | 33.3 |
| Hybrid (BM25 + embeddings) | 80.0 (68.2 to 88.2) | 91.7 | 33.3 |
| Embeddings only | 75.0 (62.8 to 84.2) | 87.5 | 25.0 |

- **The three methods are not distinguishable at n=60.** Keyword search is on top on this set, but the gaps are inside the plan's rule. A paired per-question test (exact McNemar), run once after the comparison was closed and treated as diagnostic only, found no pair below p 0.05.
- **Cross-language retrieval is the weak point for every method.** On English questions all three found the target in the top 5 about 88 to 96 percent of the time; on Spanish questions about English text, 25 to 33 percent. With only 12 Spanish questions that range is wide; even so, it is the larger signal in this test.

## Decision

- **Keyword search (BM25) is the provisional working retriever,** with the hybrid kept as the alternative. Provisional means it can be replaced when better evidence arrives.
- **Two further embedding models were not scored.** One run was stopped partway and held for a longer, monitored window; the other model was registered but not run. The operator closed the comparison without them.

## Reproduction on the retrieval host

The keyword index was then copied to G3-3, the retrieval host, and the same 60 questions were run there. The ranked results (document ids and ranks, top 10 for each question, 600 rows) were identical to the control machine's, and recall at 5 was again 83.3. Scores differed by at most about 0.00001, consistent with floating-point rounding differing between CPUs (an estimate of the cause, not proven); no rank changed. For this test one Python package was installed offline into an isolated environment on G3-3; no service, port or web interface change was made, and wiring it into the chat interface needs its own approval.

## Limits

- 60 questions, 12 in Spanish: too few to distinguish differences under about 10 points.
- One corpus. Results on other collections may differ.
- Recall measures whether the right document was found, not whether a model then answered correctly from it.
- The hybrid used one way of combining the two methods; other combinations were not tried.
