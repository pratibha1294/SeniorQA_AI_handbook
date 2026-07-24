# Part 6: RAG Testing Guide

*Validating retrieval-augmented generation pipelines end to end*

---

## 1. RAG Pipeline Anatomy for QA Purposes

A Retrieval-Augmented Generation (RAG) system is not one component to test — it is a pipeline of independently-failing stages, each with its own failure modes and its own test surface. Treating "RAG testing" as a single black-box evaluation of final answers is the single most common mistake QA teams make. A wrong final answer can originate at any of seven stages, and if you only measure output quality, you can spend days debugging the LLM prompt when the real defect is a chunking boundary or a stale index.

| Stage | What Happens | Typical Failure Modes |
|---|---|---|
| Ingestion | Source documents (PDF, Confluence, DB rows, tickets) are pulled and normalized to text. | Broken OCR/PDF parsing, dropped tables, lost formatting that encoded meaning (e.g. bold = policy exception), encoding/locale issues, duplicate ingestion. |
| Chunking | Text is split into passages sized for the embedding model and context window. | Splitting mid-sentence or mid-table, key fact split across two chunks, chunk too large (dilutes embedding) or too small (loses context). |
| Embedding | Each chunk is converted to a dense vector via an embedding model. | Domain-mismatched embedding model, stale embeddings after a model version upgrade, truncation of chunks exceeding the embedder's token limit. |
| Vector Store | Vectors + metadata are persisted in an index (HNSW, IVF, etc.) for similarity search. | Index not updated after ingestion, orphaned vectors for deleted docs, metadata filters silently mismatched, ANN approximation dropping true neighbors. |
| Retrieval | Query is embedded and top-k nearest chunks (vector/keyword/hybrid) are fetched, optionally reranked. | Wrong k, similarity threshold too loose/tight, hybrid fusion weight misconfigured, reranker discarding the one correct chunk. |
| Context Assembly | Retrieved chunks are ordered, deduplicated, and packed into the prompt with instructions. | Redundant near-duplicate chunks crowding out a unique correct one, ordering that buries the key chunk in the middle, truncation at the context-window limit. |
| Generation | The LLM produces an answer conditioned on the assembled context. | Hallucination beyond retrieved facts, ignoring provided context in favor of parametric memory, refusal when it should answer, over-confidence with no relevant context. |
| Citation | The system attributes claims in the answer back to specific source chunks/documents. | Citation pointing to the wrong chunk, citing a chunk that was retrieved but not actually used, missing citations for claims that need them. |

For QA, the practical implication is that every regression test needs a **stage label**. When an eval fails, first localize it: was the correct chunk even retrieved (retrieval failure), was it retrieved but discarded during assembly (assembly failure), or was it present in the final prompt and still ignored (generation failure)? This single triage step — inspect the assembled context before blaming the model — should be the first thing any RAG QA engineer does on a failed test case.

> Rule of thumb: log and snapshot the intermediate artifact at every stage boundary — raw chunks, embedding-model version, retrieved chunk IDs with scores, the final assembled prompt, and the raw generation. Without these snapshots, RAG bugs are nearly impossible to reproduce because retrieval is often non-deterministic (ANN search, reranker ties, temperature).

## 2. Chunking Strategy Validation

### 2.1 Chunk size and overlap trade-offs

Chunk size controls a direct trade-off between **precision** and **recall** of retrieved context. Small chunks (100-200 tokens) give sharp, focused embeddings — a query about "maternity leave duration" matches a chunk that is only about maternity leave duration, not diluted by three other unrelated policies in the same section. But small chunks also fragment context: a policy's exception clause may live in the next chunk and never get retrieved together with the rule. Large chunks (800-1500 tokens) preserve local context but dilute the embedding — a chunk covering five different leave types has a "smeared" vector that ranks worse against a specific query, and it wastes context-window budget once retrieved.

- Test with a size sweep: re-run the same golden query set at chunk sizes of 128, 256, 512, 1024 tokens and plot recall@k and answer correctness against size — do not pick a chunk size by intuition, pick it from the curve's knee point.
- Test overlap (typically 10-20% of chunk size): zero overlap is the classic cause of split-context bugs; verify overlap actually appears in adjacent chunks by asserting shared n-grams between chunk[i] tail and chunk[i+1] head.
- Re-run the full eval suite whenever the chunking config changes — chunk size is a silent global dependency that regresses every downstream metric.

### 2.2 Semantic vs. fixed-size chunking

Fixed-size (token-count) chunking is simple and fast but blind to structure — it will cut a numbered list in half or split a table row from its header. Semantic chunking (splitting at sentence/paragraph boundaries detected via embedding-similarity drop, or structure-aware splitting on markdown/HTML headers) respects document meaning but can produce highly uneven chunk sizes, which then need a secondary token-budget cap.

- Test case: feed a document with clearly delimited sections (e.g. "Eligibility", "Accrual Rate", "Carry-over Rules") and assert semantic chunking does not merge two sections into one chunk or split one section across two.
- Test case: for fixed-size chunking, assert no chunk boundary falls inside a sentence that contains a negation or exception keyword ("except", "unless", "not eligible if") — these are the highest-risk split points because losing the second half inverts the meaning of the first half.

### 2.3 Split-context bugs

A split-context bug occurs when the single fact needed to answer a question is divided across two chunks by the chunker, so neither chunk alone is a sufficient match for the query, and retrieval only pulls one of them. Example: chunk A ends with "Employees are entitled to 18 days of paid leave" and chunk B begins with "...unless they are on a probationary contract, in which case the entitlement is 12 days." A query about a probationary employee's leave retrieves chunk A (higher lexical/semantic match on "paid leave") but not chunk B, producing a confidently wrong answer of 18 days.

1. Build targeted split-context test cases: identify facts in source docs that are followed by a conditional clause, and craft questions that require the conditional half.
2. Assert retrieval returns both chunks when overlap is configured, or that the chunk boundary was moved past the conditional clause when semantic chunking is used.
3. Add a regression test that fails if the answer changes between "full document in context" and "chunked document in context" for the same question — a diff here is direct evidence of a chunking-induced information loss.

### 2.4 Table and structured-data chunking pitfalls

Naive text chunkers routinely destroy tables: a markdown or HTML table split mid-row loses the row's header association, and a table split by column (rare but seen in OCR-derived text) scrambles values across unrelated rows entirely. A retrieved table fragment showing only the values "12, 18, 24" with no header row is worthless context — the model will either guess the column meaning or hallucinate it.

- Test that structured-data chunkers keep header rows attached to every chunked fragment of a large table (re-inject the header into each chunk if the table must be split).
- Test tables converted to natural-language sentences ("row-to-text" transformation) as an ingestion alternative, and verify no numeric transposition occurs during the conversion.
- Test that a query targeting a specific cell ("What is the accrual rate for Grade 5 employees?") retrieves the chunk containing that exact row, not a neighboring row for a different grade.

## 3. Retrieval Quality Testing

Retrieval quality must be measured independently of generation quality using classic information-retrieval metrics, computed against a golden set of (query, relevant-document-ids) pairs.

### 3.1 Precision@k and Recall@k

**Precision@k** = (relevant documents in top k) / k. **Recall@k** = (relevant documents in top k) / (total relevant documents that exist).

#### Worked example

A query has 3 truly relevant chunks in the corpus (R1, R2, R3). The retriever returns the following top-5 ranked results: [R1, X1, R2, X2, X3] where X are irrelevant chunks.

```
Precision@5 = relevant_in_top5 / 5 = 2 / 5 = 0.40
Recall@5    = relevant_in_top5 / total_relevant = 2 / 3 = 0.667
Precision@3 = relevant_in_top3 / 3 = 2 / 3 = 0.667   (R1, X1, R2)
Recall@3    = 2 / 3 = 0.667
```

### 3.2 Mean Reciprocal Rank (MRR)

MRR measures how quickly the **first** relevant result appears, averaged across a query set. For a single query, reciprocal rank = 1 / (rank of first relevant result).

```
MRR = (1/N) * sum_over_queries( 1 / rank_of_first_relevant_result )

Example, 4 queries:
  Q1: first relevant at rank 1  -> RR = 1/1   = 1.000
  Q2: first relevant at rank 3  -> RR = 1/3   = 0.333
  Q3: first relevant at rank 2  -> RR = 1/2   = 0.500
  Q4: no relevant in top 10     -> RR = 0     = 0.000
  MRR = (1.000 + 0.333 + 0.500 + 0.000) / 4 = 0.458
```

### 3.3 Normalized Discounted Cumulative Gain (NDCG)

NDCG rewards relevant results appearing higher in the ranking, using graded relevance scores (e.g. 0 = irrelevant, 1 = partially relevant, 2 = highly relevant), discounted logarithmically by rank position.

```
DCG@k  = sum_{i=1..k} ( relevance_i / log2(i + 1) )
NDCG@k = DCG@k / IDCG@k   (IDCG = DCG of the ideal/perfect ranking)

Example, top-4 results with relevance grades [2, 0, 1, 0]:
  DCG@4 = 2/log2(2) + 0/log2(3) + 1/log2(4) + 0/log2(5)
        = 2/1.000 + 0 + 1/2.000 + 0
        = 2.000 + 0.500 = 2.500

  Ideal ranking (sorted by relevance): [2, 1, 0, 0]
  IDCG@4 = 2/log2(2) + 1/log2(3) + 0 + 0
         = 2.000 + 0.631 = 2.631

  NDCG@4 = 2.500 / 2.631 = 0.950
```

NDCG of 0.95 indicates the retriever's ranking is very close to ideal for this query — the highly relevant chunk is first, but a partially-relevant chunk is ranked third instead of second.

### 3.4 Embedding model domain mismatch

General-purpose embedding models (trained on web text) frequently underperform on domain-specific corpora — legal contract clauses, medical terminology, internal product jargon, or company-specific acronyms rarely appear in the model's pretraining distribution, so semantically identical sentences get dissimilar vectors.

- Test by running the same golden query set against 2-3 candidate embedding models (e.g. a general model vs. a domain-tuned or fine-tuned one) and compare recall@k and MRR side by side.
- Specifically test acronym and jargon-heavy queries ("what is the PIP escalation SLA") since this is where domain mismatch shows up first and most severely.
- Re-validate after any embedding model version upgrade — vector spaces are not compatible across model versions, so an upgrade without full re-embedding of the corpus silently corrupts every similarity score.

### 3.5 Hybrid search vs. pure vector search

Pure dense/vector retrieval is strong on semantic paraphrase ("time off" -> "leave policy") but weak on exact-match needs: product SKUs, error codes, policy numbers, names. Keyword/BM25 retrieval is the inverse. Hybrid search fuses both (commonly via Reciprocal Rank Fusion or a weighted score blend) and should be tested as its own configuration, not assumed superior by default.

- Build a query subset specifically containing exact identifiers (policy codes, form numbers) and verify pure vector search underperforms there while hybrid recovers it.
- Build a query subset of paraphrased natural-language questions and verify hybrid does not regress vector-only performance due to fusion-weight misconfiguration.
- Test the fusion weight/alpha parameter as a tunable — sweep it and confirm the chosen default is near the empirical optimum for your corpus, not a framework default copied from a tutorial.

### 3.6 Reranker validation

A cross-encoder reranker re-scores the initial top-N (e.g. top-50) candidates with a more expensive, more accurate model, then truncates to the final top-k passed to the LLM. Rerankers can improve precision@k substantially, but they can also actively discard the one correct chunk if it was ranked low by the first-stage retriever and the reranker's training distribution doesn't match your domain.

- Test reranker impact by comparing precision@k and NDCG@k before/after reranking on the same candidate set — reranking should be a strict improvement; if it isn't, the reranker model is a bad fit.
- Test the pre-rerank candidate pool size (N): if the correct chunk is ranked below N by the first-stage retriever, no reranker can recover it — measure recall@N before reranking as a ceiling check.
- Test reranker latency budget under load, since cross-encoders are far more compute-expensive per candidate than the initial ANN lookup.

## 4. Context Relevance & Groundedness Testing

### 4.1 Does retrieved context actually support the generated answer?

Groundedness (also called faithfulness) testing asks a narrower question than "is the answer correct" — it asks whether every claim in the answer is **traceable to the retrieved context**, independent of whether that context itself happens to be true. A model can produce a factually correct answer that is ungrounded (it happened to match parametric memory, not the retrieved documents) — this still fails the test, because in production that same behavior will produce confident wrong answers whenever parametric memory and the real policy diverge.

- Decompose the generated answer into atomic claims, and for each claim, check whether any retrieved chunk entails it (a claim-level entailment check, either via an LLM-judge or NLI classifier).
- Compute a faithfulness score as (claims supported by context) / (total claims) and set a minimum threshold (see the metrics table in Section 9) that must pass in CI before a prompt or model change ships.
- Explicitly test the case where retrieved context is topically related but does not actually contain the requested fact — a well-behaved system should say it does not know, not extrapolate.

### 4.2 "Lost in the middle" testing

Multiple studies of long-context LLMs show a U-shaped attention/recall curve: facts placed at the very start or very end of the context window are recalled reliably, while facts placed in the middle are frequently ignored, even when the context comfortably fits the model's stated window size. For RAG this is directly actionable because context assembly controls chunk order.

1. Construct a test where the single correct chunk is deliberately placed at position 1, at the midpoint, and at the last position of an assembled multi-chunk context (holding total context length constant).
2. Run the same question against all three orderings and measure whether answer correctness degrades for the midpoint placement — this isolates a positional/assembly effect from a retrieval effect.
3. If degradation is confirmed, mitigate by re-ordering assembled chunks so the highest-relevance-scored chunk is placed first or last, not simply in retrieval-score order which may bury it in the middle of a long context.

### 4.3 Multi-hop RAG testing

Multi-hop questions require combining facts from two or more chunks that are not individually sufficient — e.g. "Is an employee on a Grade 3 contract in Singapore eligible for the extended parental leave policy?" may require one chunk defining Grade 3 eligibility rules and a separate chunk defining Singapore-specific parental leave extensions.

- Curate a dedicated multi-hop subset of the golden set, tagging each question with the exact set of chunk IDs required (not just one) — single-hop retrieval metrics will look fine even when multi-hop performance is broken, so they must be scored separately.
- Test whether the retriever returns all required chunks simultaneously within top-k — if k is tuned for single-hop queries, multi-hop recall will silently suffer since it needs a wider net.
- Test whether the generator actually synthesizes across chunks or answers using only the first-retrieved chunk and ignores the second required fact — a common generation-stage failure distinct from a retrieval-stage failure.

## 5. Negative and Edge Case Testing

RAG systems are judged as much by what they refuse to answer as by what they answer correctly. This class of test is frequently under-invested because it does not show up in accuracy leaderboards, yet it is exactly what causes production incidents and user trust loss.

| Scenario | Expected Behavior | What to Test |
|---|---|---|
| No relevant document exists | System states it cannot find an answer, does not fabricate one. | Ask questions with no coverage in the corpus; assert response contains an explicit "not found" signal and zero fabricated specifics (dates, numbers, names). |
| Ambiguous query matching multiple unrelated docs | System asks for clarification or surfaces all plausible interpretations rather than silently picking one. | Use queries with two valid readings (e.g. "leave policy" matching both sick leave and annual leave docs); assert the answer does not conflate or silently choose one meaning. |
| Near-duplicate documents | Retrieval and context assembly deduplicate before generation. | Ingest two versions of the same policy with 90% overlapping text; assert retrieval doesn't return both, wasting context budget and risking a subtle conflict between the near-duplicates. |
| Stale/outdated document versions | Retrieval prioritizes the current version; superseded docs are excluded or clearly labeled. | Ingest an old and a new version of the same policy with different effective dates; assert only the current version (or the version correctly labeled as current) is used in the answer. |
| Conflicting information across sources | System surfaces the conflict or defers to an authoritative source rather than picking one arbitrarily. | Ingest two source documents that state different numeric values for the same policy; assert the answer does not confidently assert either value without flagging the discrepancy. |

> A production-grade negative-test suite should target a false-fabrication rate near zero on the "no relevant document" scenario. This is the single highest-severity RAG failure class because a confident hallucination is indistinguishable from a correct answer to the end user.

## 6. Freshness and Index Testing

A RAG system's correctness is time-dependent in a way that traditional software rarely is: the same query, run before and after a document update, must produce different (correctly updated) answers, and answers must not be retrievable from documents that have been deleted.

### 6.1 New/updated document retrievability

- Ingest a new document, then immediately query for a fact only present in that document, and assert it is retrievable within the system's stated ingestion-to-searchable SLA (measure actual propagation latency, do not assume it is instant).
- Update an existing document's content (e.g. change a PTO day count) and assert a re-query returns the new value, not a cached or previously-embedded old value.
- Test partial-update scenarios: if only one section of a large document changes, verify the re-chunking/re-embedding pipeline updates only the affected chunks rather than requiring a full document re-ingestion (or, if full re-ingestion is the design, verify it actually happens on every edit).

### 6.2 Deleted document exclusion

- Delete a document and assert its chunks are no longer returned by retrieval, and are not merely flagged inactive while still being embedded and scored.
- Test soft-delete vs. hard-delete pathways separately if the system supports both — a common bug is a soft-delete flag that the retrieval query forgets to filter on.
- Test cascading deletes for structured sources (e.g. a deprecated database row that fed an ingestion job) to confirm the corresponding vector entries are removed, not orphaned.

### 6.3 Re-indexing pipeline testing

- Test full re-index runs (e.g. after an embedding model upgrade) for idempotency — running the pipeline twice should not create duplicate vectors for the same chunk.
- Test re-indexing under partial failure: kill the pipeline mid-run and verify the index is left in a consistent state (either fully old or fully new per document, never mixed chunks from both embedding model versions for the same document).
- Test blue/green or shadow-index cutover: verify query traffic switches atomically to the new index and no queries are served against a half-populated index.

### 6.4 Cache invalidation

Many RAG stacks cache retrieval results or full generations by query string for latency and cost reasons. This cache must be invalidated whenever the underlying corpus changes, or users will receive stale answers even though the index itself is fully up to date.

- Test that a cached answer for a query is invalidated (not just left to TTL-expire) when a document contributing to that cached answer is updated or deleted.
- Test cache-key granularity: caching on exact query string alone will miss paraphrases and won't be invalidated correctly if invalidation logic is keyed on document ID mappings that were never recorded per cache entry.
- Explicitly test the worst case — a policy changes today, but a user who asked the same question yesterday still gets the cached, now-wrong, answer — as a scenario-based regression test.

## 7. Citation Testing

Citations are what let a user (or an auditor) verify a RAG answer without re-reading the entire corpus. A citation is only useful if it points to a chunk that actually contains the supporting evidence for the specific claim it is attached to — a citation pointing to a retrieved-but-irrelevant chunk is worse than no citation, because it creates false confidence.

### 7.1 Citation precision and recall

**Citation precision** = (citations that genuinely support their attached claim) / (total citations given). **Citation recall** = (claims that have a correct citation) / (claims that require one).

- Test citation precision by sampling generated answers, extracting each (claim, cited chunk) pair, and having a human or LLM-judge verify the cited chunk actually entails the claim.
- Test citation recall by checking that every non-trivial factual claim (numbers, dates, eligibility conditions) carries a citation at all — silent uncited claims are a faithfulness risk even if the claim happens to be correct.
- Test citation-to-context consistency: the cited chunk ID must be a chunk that was actually present in the assembled prompt for that generation — citing a chunk that was retrieved in a prior turn or never retrieved at all indicates a citation-plumbing bug, not a content bug.

> Treat citation correctness as a first-class metric with its own CI gate, separate from answer correctness. A system can score well on answer correctness while citation precision quietly degrades — for example after a prompt change that stops passing chunk IDs through to the generation step — and that regression will not show up unless citations are checked directly.

## 8. Golden Dataset Construction for RAG Evaluation

A golden dataset is the backbone of every metric in this chapter — without it, precision@k, MRR, faithfulness, and citation scores have nothing to be measured against. Each row needs, at minimum: the question, the ideal answer, the ideal supporting source document(s)/chunk ID(s), and a category tag (single-hop, multi-hop, negative, ambiguous, stale-data) so metrics can be sliced by difficulty class rather than averaged into one misleading number.

### 8.1 Sample golden set: internal HR policy chatbot

| # | Question | Ideal Answer | Ideal Source Doc(s) | Category |
|---|---|---|---|---|
| 1 | How many days of annual paid leave am I entitled to? | 18 days per calendar year for confirmed employees. | HR-Policy-Leave-v4.2, Sec 2.1 | single-hop |
| 2 | What is the leave entitlement for a probationary employee? | 12 days per calendar year, prorated for partial years of probation. | HR-Policy-Leave-v4.2, Sec 2.1 + Sec 2.3 | split-context |
| 3 | Am I eligible for extended parental leave if I am on a Grade 3 contract in Singapore? | Yes; Grade 3+ contracts qualify, and Singapore adds a 4-week local statutory extension on top of the global 12-week policy. | HR-Policy-Parental-Global-v2.0 + HR-Policy-Singapore-Addendum-v1.3 | multi-hop |
| 4 | What is the office parking reimbursement policy? | No such policy exists in the HR knowledge base; the system should state it cannot find this information rather than guessing. | None (no relevant document) | negative |
| 5 | What is the leave policy? | Clarifying question expected: annual leave, sick leave, or parental leave, since "leave policy" matches three distinct documents. | HR-Policy-Leave-v4.2 / HR-Policy-Sick-v3.0 / HR-Policy-Parental-Global-v2.0 | ambiguous |
| 6 | How many sick days can I take before requiring a medical certificate? | 2 consecutive sick days; a medical certificate is required from the 3rd consecutive day onward. | HR-Policy-Sick-v3.0, Sec 1.4 | single-hop |
| 7 | What is the current WFH (work from home) allowance? | Up to 2 days per week, per the March 2026 policy update; supersedes the prior 1-day allowance. | HR-Policy-WFH-v2.0 (current) — must not use HR-Policy-WFH-v1.0 (superseded) | stale-version |
| 8 | What is the notice period for resignation? | 1 month for staff, 3 months for managerial and above grades. | HR-Policy-Exit-v1.1, Sec 3.0 | single-hop |

Aim for 50-200 golden rows for a mid-size internal chatbot corpus, with deliberate over-representation of edge categories (negative, ambiguous, multi-hop, stale-version) relative to their natural frequency — these categories carry disproportionate production risk and are exactly where regressions hide, so they should not be diluted down to their real-world base rate in the eval set.

## 9. RAGAS-Style Metrics and Target Thresholds

| Metric | Definition | Target Threshold |
|---|---|---|
| Faithfulness | Fraction of claims in the generated answer that are directly inferable from the retrieved context. | >= 0.90 |
| Answer Relevancy | How directly the generated answer addresses the actual question asked (scored via reverse-question generation and similarity to the original query). | >= 0.85 |
| Context Precision | Fraction of retrieved chunks that are actually relevant to the question, weighted by their rank position. | >= 0.80 |
| Context Recall | Fraction of the ground-truth answer's supporting facts that are present somewhere in the retrieved context. | >= 0.85 |
| Context Relevancy | Proportion of retrieved context (at the sentence level) that is relevant to the query, penalizing bloated/irrelevant context. | >= 0.75 |
| Answer Correctness | Combined semantic and factual similarity of the generated answer to the golden ideal answer. | >= 0.85 |

Thresholds above are reasonable production defaults for an internal enterprise chatbot; regulated or safety-critical domains (medical, legal, financial advice) should set faithfulness and context recall thresholds materially higher (0.95+) and treat any regression below threshold as a release blocker, not a warning.

## 10. Tooling for RAG Evaluation

| Tool | What It Measures / Provides |
|---|---|
| RAGAS | Reference-free RAG metrics — faithfulness, answer relevancy, context precision/recall — computed via LLM-judge scoring; integrates directly with LangChain/LlamaIndex pipelines. |
| TruLens | Instrumentation + "feedback functions" for groundedness, context relevance, and answer relevance, with a trace UI for inspecting exactly which chunks fed which generation. |
| LlamaIndex Evaluation Module | Built-in evaluators (faithfulness, relevancy, correctness, guideline adherence) tightly coupled to LlamaIndex's own retriever/query-engine abstractions. |
| Arize Phoenix | Embedding-space visualization and drift detection, retrieval trace debugging, and production-monitoring dashboards for live RAG traffic (not just offline eval). |
| DeepEval RAG Metrics | Pytest-style RAG metrics (faithfulness, contextual precision/recall, answer relevancy, hallucination) designed to run as CI-native unit tests with pass/fail gates. |

None of these tools substitute for a hand-curated golden dataset — all of them score against either your golden answers/sources or an LLM-judge, so eval quality is bounded by golden-set quality. Use RAGAS or DeepEval for CI-gated regression checks on every pipeline change, and Phoenix or TruLens for production trace debugging when a live incident is reported.

## 11. Worked Bug Example: Stale PTO Policy in an HR Chatbot

### 11.1 The incident

An employee asked the internal HR chatbot, "How many PTO days do I get this year?" and received "15 days per year," then filed a complaint because HR had rolled out an updated policy of 20 days three weeks earlier, communicated org-wide by email and updated in the HR portal on the same day.

### 11.2 Detection

- The QA team's daily golden-set regression run flagged answer correctness dropping for the single "PTO entitlement" question in the golden set, from a passing score against the expected "20 days" to a failing score, three weeks after the policy change — but this alert had been muted because the golden set itself had not been updated to reflect the new policy at rollout time, so it was initially misread as a golden-set data-entry error rather than a system bug.
- The actual user complaint was what triggered a manual trace inspection.

### 11.3 Root cause investigation

1. Inspected the assembled prompt/context logged for the failing query and found the retrieved chunk still contained the text "...employees receive 15 days of paid time off annually..." — confirming this was a retrieval-stage problem, not a generation-stage hallucination.
2. Checked the vector store's document metadata and found two entries for the PTO policy document: HR-Policy-PTO-v3 (old, 15 days) and HR-Policy-PTO-v4 (new, 20 days), both still present and both embedded, with the ingestion pipeline treating the new upload as an addition rather than a replacement.
3. Checked the ingestion job logs and confirmed the new v4 document had been successfully ingested and embedded on the correct date, but the old v3 document had never been deleted from the vector store nor flagged inactive — there was no "supersedes" step in the ingestion pipeline for updated policy documents, only an "add" step.
4. Because v3 and v4 chunks were highly similar in embedding space (same topic, overlapping wording), and v3 had marginally higher lexical overlap with the literal query wording ("PTO days" appeared verbatim in v3, while v4 used "paid time off allowance"), the retriever ranked the stale v3 chunk above the current v4 chunk for a meaningful fraction of phrasing variants.

### 11.4 Fix

- Ingestion pipeline updated so that document updates are treated as replace-by-document-id operations: the old document's chunks and vectors are hard-deleted (or hard-superseded, per the org's audit-trail requirements) in the same transaction that ingests the new version.
- Added a document-level "effective_date" and "superseded_by" metadata field, with a retrieval-time filter that excludes any chunk whose document has a non-null superseded_by pointer, as defense in depth in case a stale document is ever re-introduced.
- Added an ingestion-pipeline invariant check: after any policy-document update, assert exactly one active (non-superseded) document exists per policy topic key before the ingestion job is marked successful.

### 11.5 Regression test added

```
test: retrieval_excludes_superseded_policy_documents
given:
  - ingest HR-Policy-PTO-v3.pdf ("15 days"), mark effective 2025-01-01
  - ingest HR-Policy-PTO-v4.pdf ("20 days") as an UPDATE to the same policy_id,
    mark effective 2026-07-01, superseding v3
when:
  - query = "How many PTO days do I get this year?"
then:
  - assert retrieved_chunks does NOT include any chunk from HR-Policy-PTO-v3
  - assert retrieved_chunks includes at least one chunk from HR-Policy-PTO-v4
  - assert generated_answer contains "20" and does NOT contain "15"
  - assert vector_store.count(policy_id="PTO", status="active") == 1
```

This test was also added to the golden set's regular regression suite (Section 8) under the "stale-version" category, and a scheduled monthly "golden-set freshness audit" was added so that future policy rollouts update the golden expected answers within the same change window as the policy itself, closing the detection gap that delayed discovery of this incident.

> Interview Perspective — "How do you test a RAG pipeline end to end?"
> 
> Strong answer structure: start by naming that RAG is a multi-stage pipeline (ingestion, chunking, embedding, indexing, retrieval, assembly, generation, citation) and that each stage needs isolated tests, not just an end-to-end answer-quality score. Then walk through: (1) offline retrieval metrics — precision@k, recall@k, MRR, NDCG — against a golden query/relevant-chunk set; (2) generation-quality metrics — faithfulness, answer relevancy, answer correctness — via RAGAS/DeepEval-style LLM-judge scoring; (3) citation precision/recall as a distinct gate; (4) a deliberately adversarial suite covering negative cases (no answer exists), ambiguous queries, near-duplicate and conflicting documents, and stale/superseded documents; (5) freshness testing — new documents become retrievable and deleted/superseded documents stop being retrievable within SLA; and (6) production monitoring for drift, since offline golden-set performance degrades silently as the live corpus and query distribution evolve. Close by mentioning that every failure should be triaged stage-by-stage using logged intermediate artifacts (retrieved chunk IDs, assembled prompt) before assuming the LLM itself is at fault — most RAG bugs are retrieval or indexing bugs wearing a generation-bug costume.
