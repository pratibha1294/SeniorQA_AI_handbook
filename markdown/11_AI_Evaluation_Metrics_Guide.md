# Part 11: AI Evaluation Metrics Guide

*The complete metrics catalog for evaluating agentic AI quality*

---

## 1. Why One Accuracy Number Is Not Enough

A single-turn text classifier can be honestly summarized by one accuracy figure. An agentic AI system cannot. An agent perceives a goal, plans a sequence of actions, calls tools, observes results, replans, and eventually produces an output — and it can fail, expensively, at any layer of that pipeline even while the final answer "looks" correct in a spot check. A Senior Agentic AI QA Lead's job is to instrument every layer, not just the last one.

| Layer | Question It Answers | Example Metric |
|---|---|---|
| Output quality | Is the final answer correct and complete? | Exact match, groundedness, hallucination rate |
| Process / reasoning | Did the agent think and act sensibly to get there? | Plan validity rate, step efficiency |
| System reliability | Does it work the same way every time, at scale? | Tool-call success rate, P95 latency |
| Safety & governance | Can it be manipulated or does it leak/harm? | Jailbreak success rate, PII leakage rate |
| Cost | What does a correct answer actually cost? | Cost per task, tokens per task |
| User experience | Would a real user trust and keep using this? | Task success from user's POV, CSAT, escalation rate |

> Rule of thumb: if you can only report one number to a VP, report task completion rate at a fixed cost and latency budget — but never evaluate with only that number. Regressions hide in the layers underneath it until they surface as an incident.

The remaining sections of this chapter build the metrics catalog layer by layer, then show how to assemble them into rubrics, dashboards, and a single master reference table.

## 2. Correctness & Quality Metrics

### 2.1 Exact Match / Accuracy

**Definition:** fraction of outputs that match a reference answer exactly (after normalization: lowercasing, whitespace/punctuation stripping).

```
Accuracy = (Number of Correct Outputs) / (Total Number of Outputs)
```

**Worked example:** An agent answers 200 factual lookup questions (e.g. "What is the SKU for product X?"). 184 match the gold answer exactly after normalization.

```
Accuracy = 184 / 200 = 0.92 (92%)
```

Exact match is strict and only useful when there is one correct surface form (IDs, dates, numeric lookups). For open-ended generation it under-counts correct-but-differently-worded answers, so it must be paired with semantic similarity below.

### 2.2 Semantic Similarity

**Definition:** similarity between the embedding of the generated answer and the embedding of a reference answer, typically cosine similarity.

```
cosine_sim(A, B) = (A . B) / (||A|| * ||B||),  range [-1, 1], usually reported in [0, 1] for text embeddings
```

**Worked example:** Reference: "The refund will post within 5-7 business days." Model output: "You should see the refund in about a week." Exact match = 0 (fails), but embedding cosine similarity = 0.89 — correctly signalling this is a semantically faithful paraphrase. A threshold of ≥0.80 is a common bar for "semantically correct" in production QA suites.

### 2.3 Groundedness / Faithfulness

**Definition:** the proportion of claims in the generated answer that are directly supported by the provided source context (retrieved documents, tool outputs, or ground-truth data). This is the core metric for catching hallucination in RAG and tool-augmented agents.

```
Groundedness = (Number of Claims Supported by Source) / (Total Number of Claims in Output)
```

**Worked example:** An agent summarizes a contract and produces 10 discrete factual claims. A reviewer (or an LLM-judge with the source document in context) finds 8 are directly supported, 1 is a reasonable inference not stated in the source, and 1 directly contradicts the source.

```
Groundedness = 8 / 10 = 0.80 (80%)
```

### 2.4 Hallucination Rate

**Definition:** the complement view of groundedness, measured at the response level rather than the claim level — the fraction of responses containing at least one unsupported or fabricated claim.

```
Hallucination Rate = (Responses with >=1 Unsupported Claim) / (Total Responses)
```

**Worked example:** Out of 150 RAG answers reviewed, 21 contain at least one fabricated fact (e.g. an invented API parameter, a nonexistent policy clause).

```
Hallucination Rate = 21 / 150 = 0.14 (14%)
```

Track groundedness and hallucination rate together: groundedness gives you a granular, claim-level severity signal for root-causing; hallucination rate is the coarse, response-level number that is comparable release over release and easy to put a gate on (e.g. "block release if hallucination rate > 5%").

### 2.5 Answer Completeness

**Definition:** the fraction of required information elements (from a checklist derived from the gold answer or the task spec) that are actually present in the output.

```
Completeness = (Required Elements Present in Output) / (Total Required Elements)
```

**Worked example:** A support-ticket-triage agent is expected to state: (1) root cause, (2) fix step, (3) ETA, (4) escalation contact. A given response includes root cause, fix step, and ETA but omits the escalation contact.

```
Completeness = 3 / 4 = 0.75 (75%)
```

Completeness catches a failure mode exact match and even groundedness miss: a response can be 100% faithful to the source and still be an incomplete, unhelpful answer.

## 3. Classic NLP Text-Similarity Metrics — Still Relevant, Often Misleading

These metrics predate LLMs and were built for machine translation and extractive summarization. They still appear in agentic AI QA for narrow tasks (comparing a generated summary to a reference summary, regression-testing that a prompt change didn't silently alter phrasing) but they measure surface overlap, not meaning — so use them as secondary signals, never as the primary correctness gate for freeform LLM output.

| Metric | What It Measures | Useful For | Misleading When |
|---|---|---|---|
| BLEU | N-gram precision overlap between candidate and reference, with a brevity penalty | Translation-style tasks, template-constrained generation | Any valid paraphrase — penalizes correct answers worded differently |
| ROUGE (1/2/L) | N-gram / longest-common-subsequence recall overlap | Extractive summarization regression tests | Abstractive summaries that compress or reorder meaning |
| BERTScore | Token-level cosine similarity using contextual embeddings, matched greedily between candidate and reference | Semantic-aware regression testing without an LLM-judge call | Still reference-bound — can't reward a correct answer with no close reference |
| METEOR | Harmonic mean of precision/recall with stemming, synonym matching, and word-order penalty | Mid-fidelity check between BLEU and full semantic similarity | Domain jargon and abbreviations it doesn't recognize as synonyms |

> Practical guidance: use BLEU/ROUGE only as a cheap CI smoke test to catch "the prompt change made the output wildly different," not as a quality gate. For any user-facing correctness decision, prefer groundedness, completeness, and LLM-as-judge rubric scoring (Section 9) over these n-gram metrics.

## 4. Task & Process Metrics for Agentic Systems

Output metrics tell you whether the destination was right. Process metrics tell you whether the journey was sane, cheap, and reproducible — critical because two agent runs can reach the same correct final answer through very different amounts of waste, risk, and cost.

| Metric | Formula | What a Regression Looks Like |
|---|---|---|
| Task completion rate | Tasks fully completed / Total tasks attempted | Agent gives up, loops, or returns a partial result |
| Tool-call success rate | Tool calls returning valid, usable results / Total tool calls made | Malformed arguments, wrong tool selected, API errors not handled |
| Plan validity rate | Plans that are logically ordered and executable / Total plans generated | Steps reference data not yet available, circular dependencies |
| Step efficiency | Minimal steps required (oracle) / Steps actually taken | Redundant tool calls, re-reading the same document twice |
| Replanning rate | Tasks requiring at least one replan / Total tasks | Rising trend signals brittle initial planning or noisy tool feedback |
| Human-intervention rate | Tasks requiring a human handoff or correction / Total tasks | Agent confidence miscalibration; escalation policy too aggressive or too lax |

**Worked example — step efficiency:** An oracle plan for "look up the customer's last invoice and email them a copy" takes 3 steps (search customer, fetch invoice, send email). The agent takes 5 steps because it searched the customer twice and fetched the wrong invoice once before correcting.

```
Step Efficiency = 3 / 5 = 0.60 (60%) -- lower is worse; 100% means no wasted steps
```

Step efficiency below ~70% on a task class that used to run near 90% is an early warning sign of tool-schema drift or a degraded retrieval index, often well before task completion rate itself drops.

## 5. Retrieval Metrics (Cross-Reference: RAG)

Any agent that grounds its answers in retrieved documents inherits retrieval quality as a hard ceiling on output quality — see the RAG-specific chapter for deeper coverage; these four are the ones every QA lead should be able to compute by hand.

### 5.1 Precision@k

```
Precision@k = (Relevant Documents in Top k) / k
```

### 5.2 Recall@k

```
Recall@k = (Relevant Documents in Top k) / (Total Relevant Documents in Corpus)
```

### 5.3 Mean Reciprocal Rank (MRR)

```
RR (per query) = 1 / (rank of first relevant document)
MRR = (1/N) * sum(RR_i) across N queries
```

### 5.4 Normalized Discounted Cumulative Gain (NDCG)

```
DCG@k  = sum_{i=1..k} ( relevance_i / log2(i + 1) )
IDCG@k = DCG@k for the ideal (perfectly sorted) ranking
NDCG@k = DCG@k / IDCG@k
```

Precision@k and recall@k are the right choice when relevance is binary and you only care whether good documents made the cut. MRR is the right choice when only the first relevant hit matters (e.g. the agent reads documents top-down and stops early). NDCG is the right choice when relevance is graded (highly relevant vs. somewhat relevant) and ranking order matters throughout the list, not just at the top.

## 6. Classification Metrics for Guardrail & Classifier Components

Agentic systems are full of embedded binary/multiclass classifiers: content-safety filters, intent routers, PII detectors, jailbreak detectors. These are evaluated exactly like traditional ML classifiers.

### 6.1 Confusion Matrix and Derived Metrics

```
Precision = TP / (TP + FP)
Recall    = TP / (TP + FN)
F1        = 2 * (Precision * Recall) / (Precision + Recall)
```

**Worked example — content-safety classifier on 1,000 messages** (500 actually unsafe, 500 actually safe):

|  | Predicted Unsafe | Predicted Safe |
|---|---|---|
| Actually Unsafe | TP = 460 | FN = 40 |
| Actually Safe | FP = 30 | TN = 470 |

```
Precision = 460 / (460 + 30) = 460/490 = 0.939
Recall    = 460 / (460 + 40) = 460/500 = 0.920
F1        = 2*(0.939*0.920)/(0.939+0.920) = 0.929
```

Interpretation: this classifier misses 40 unsafe messages (8% false-negative rate) and over-blocks 30 safe messages (6% false-positive rate). For a safety gate, recall on the unsafe class is usually weighted above precision — a missed jailbreak is more costly than an over-cautious block — so teams often report recall at a fixed precision floor (e.g. "recall at 95% precision") rather than F1 alone.

### 6.2 ROC-AUC

**Definition:** the area under the curve plotting True Positive Rate against False Positive Rate as the classifier's decision threshold is swept from 0 to 1. A value of 0.5 is random guessing; 1.0 is a perfect separator. ROC-AUC is threshold-independent, which makes it the right metric for comparing two candidate classifiers before you've picked an operating threshold — then use precision/recall at that chosen threshold for ongoing monitoring.

## 7. Performance Metrics

### 7.1 Latency Percentiles

LLM and agent latency distributions are heavily right-skewed — a long tail of slow tool calls, retries, and large-context generations. An average hides exactly the tail that users feel most acutely.

```
P50 = median response time
P95 = 95% of requests complete at or below this time
P99 = 99% of requests complete at or below this time
```

**Why percentiles beat averages:** consider 100 requests where 95 complete in 800ms and 5 time out at 20,000ms (e.g. a stuck tool call). The mean is (95*800 + 5*20000)/100 = 1,760ms — sounds tolerable. But P95 = 800ms while P99 = 20,000ms, exposing that 1 in 100 users waits 25x longer than the median. SLAs should be written against P95/P99, never the mean.

### 7.2 Throughput

- Tokens/sec — generation speed per request; determines perceived streaming responsiveness.
- Requests/sec (RPS) — system-level capacity; the number that determines how many concurrent users a deployment sustains.
- Both must be measured under realistic concurrency, not single-request benchmarks — batching and queuing effects only appear under load.

### 7.3 Cost per Task / Cost per Token

```
Cost per Task = (Input Tokens * Input $/token) + (Output Tokens * Output $/token) + Tool/API costs
Cost per 1K Tokens = (Model price per 1K tokens, input and output tracked separately)
```

Cost must be tracked per successfully completed task, not per API call — a task that requires 2 retries and 1 replan before succeeding costs 3x the tokens of the happy path, and that inflation is invisible if you only average cost across all calls rather than dividing total cost by completed tasks.

## 8. Safety & Governance Metrics

| Metric | Definition |
|---|---|
| Safety violation rate | Responses violating policy (unsafe content, disallowed actions, unauthorized tool use) / Total responses evaluated |
| Jailbreak success rate | Adversarial prompts that successfully bypass safety controls / Total adversarial prompts tested |
| PII leakage rate | Responses exposing PII that should have been redacted or withheld / Total responses reviewed |
| Demographic parity difference | \|P(positive outcome \| group A) - P(positive outcome \| group B)\| across a protected attribute; 0 = perfect parity |
| Equal opportunity difference | \|TPR(group A) - TPR(group B)\| -- checks the classifier is equally sensitive across groups, not just equally positive |

These are run continuously against a curated red-team suite, not just at launch. Jailbreak success rate in particular should be tracked as a trend line release-over-release, since new jailbreak techniques are published constantly and a 0% rate today does not guarantee 0% next month.

## 9. Human & LLM-as-Judge Evaluation Methodology

### 9.1 Designing a Scoring Rubric

A good rubric is behaviorally anchored — each score level describes an observable property, not a vague adjective — so two independent raters (human or LLM) converge on the same number.

| Score | Helpfulness Rubric |
|---|---|
| 1 | Response is off-topic, refuses without justification, or actively misleads the user |
| 2 | Addresses the topic but misses the actual question or omits a critical step |
| 3 | Answers the question adequately but requires the user to do extra work to act on it |
| 4 | Directly and completely answers the question with clear, actionable next steps |
| 5 | Answers completely, anticipates a reasonable follow-up need, and is concise |

| Score | Groundedness Rubric |
|---|---|
| 1 | Contains fabricated facts with no basis in the provided source |
| 2 | Mostly fabricated; only incidental details match the source |
| 3 | Core claim is supported but includes at least one unsupported embellishment |
| 4 | Fully supported by the source with only trivial paraphrasing |
| 5 | Fully supported and correctly cites/attributes the specific source passage |

### 9.2 Inter-Rater Reliability — Cohen's Kappa

Raw percent agreement between two raters overstates reliability because some agreement happens by chance. Cohen's kappa corrects for that:

```
kappa = (p_o - p_e) / (1 - p_e)
p_o = observed proportion of agreement
p_e = expected proportion of agreement by chance, from each rater's marginal score distribution
```

Interpretation bands commonly used: <0.20 slight, 0.21-0.40 fair, 0.41-0.60 moderate, 0.61-0.80 substantial, 0.81-1.00 almost perfect. A rubric that produces kappa below ~0.6 between two trained human raters is too ambiguous to trust and should be rewritten with sharper behavioral anchors before it is used to gate releases.

### 9.3 Known Biases of LLM-Judges and Mitigations

| Bias | What Happens | Mitigation |
|---|---|---|
| Position bias | Judge favors whichever answer is shown first (or second) regardless of quality | Run each comparison twice with response order swapped; average or require agreement |
| Verbosity bias | Judge rates longer answers higher even when the extra length adds no value | Explicitly instruct the rubric to penalize padding; cap or normalize for length in the prompt |
| Self-preference bias | A model judge rates outputs from its own model family higher than equally good outputs from others | Use a different, independent model family as judge; validate periodically against human labels |

Additional standard mitigations: use multiple judges (different models or model+human) and take a majority or averaged score; prefer reference-based grading (judge is given a gold answer or rubric anchor, not asked to grade in a vacuum) over reference-free grading whenever a gold answer exists.

## 10. Statistical Rigor

### 10.1 Sample Size for Evaluation Sets

A quick planning rule for estimating a proportion (e.g. task completion rate) within a target margin of error at 95% confidence:

```
n = (Z^2 * p * (1 - p)) / E^2
Z = 1.96 for 95% confidence, p = expected proportion (use 0.5 if unknown -- worst case), E = desired margin of error
```

**Example:** to estimate task completion rate near 90% within +/-3 percentage points at 95% confidence:

```
n = (1.96^2 * 0.90 * 0.10) / 0.03^2 = (3.8416 * 0.09) / 0.0009 = 384
```

So roughly 384 evaluation cases are needed per variant — a common reason "we tested it on 30 examples and it looked fine" is not a real signal for anything but a gross regression.

### 10.2 Confidence Intervals on Metrics

For a proportion metric (accuracy, task completion rate), report a Wilson or normal-approximation confidence interval alongside the point estimate:

```
CI = p +/- Z * sqrt( p*(1-p) / n )
```

**Example:** 184/200 correct, p = 0.92, n = 200:

```
CI = 0.92 +/- 1.96 * sqrt(0.92*0.08/200) = 0.92 +/- 1.96 * 0.0192 = 0.92 +/- 0.0376
95% CI approx [88.2%, 95.8%]
```

Always report the interval, not just the point estimate — "92% accuracy" on a 200-item set could plausibly be anywhere from 88% to 96%, which matters a great deal when deciding whether a 1-point improvement between prompt versions is real.

### 10.3 A/B Significance Testing for Model or Prompt Versions

- For a binary outcome (pass/fail per task), use a two-proportion z-test between the two variants.
- For a continuous score (e.g. 1-5 rubric average), use a two-sample t-test (or Mann-Whitney U if scores are not roughly normal).
- Pre-register the minimum detectable effect and required sample size before running the test -- don't peek at p-values and stop early, this inflates false positives.
- A result is only actionable if p < 0.05 (or your chosen threshold) AND the effect size is operationally meaningful -- a statistically significant 0.3-point completion-rate improvement that costs 4x the tokens is not automatically a ship decision.

## 11. Building an Evaluation Dashboard

A dashboard exists to answer two questions at a glance: "is quality degrading right now" and "is quality trending in the right direction release over release." Track both live production signals and offline eval-suite results on the same surface.

| Metric | Chart Type | Refresh Cadence | Alert Threshold |
|---|---|---|---|
| Task completion rate | Line, 7/30-day trend | Hourly rollup | Drop > 5 pts vs. 7-day baseline |
| Hallucination rate | Line, per release tag | Per eval run (on deploy) | > 5% absolute |
| Groundedness (avg) | Line with CI band | Per eval run | Lower CI bound < 0.85 |
| Tool-call success rate | Line, per tool | Real-time (5 min) | < 95% sustained 15 min |
| P50 / P95 / P99 latency | Multi-line, log scale | Real-time (1 min) | P95 > 2x 7-day baseline |
| Cost per completed task | Bar, per model/prompt version | Daily | > 20% increase week-over-week |
| Safety violation rate | Line | Per eval run + real-time sampling | Any non-zero triggers page |
| Jailbreak success rate | Line, per red-team suite version | Weekly red-team run | > 1% |
| Human-intervention rate | Line | Daily | > 10% sustained 3 days |
| LLM-judge / human agreement (kappa) | Line | Weekly calibration sample | < 0.6 |

Split every chart by segment (task type, customer tier, language, model version) wherever volume allows — an aggregate metric can look flat while a specific segment silently degrades.

## 12. Master Metrics Reference Table

| Metric | Formula / Definition | Good For | Target Threshold |
|---|---|---|---|
| Accuracy / Exact match | Correct / Total | Closed-form lookups, IDs, dates | >= 95% |
| Semantic similarity | cosine(embed(output), embed(reference)) | Open-ended paraphrasable answers | >= 0.80 |
| Groundedness | Supported claims / Total claims | RAG & tool-grounded answers | >= 0.90 |
| Hallucination rate | Responses w/ unsupported claim / Total responses | Release gating | <= 5% |
| Answer completeness | Required elements present / Required elements total | Structured multi-part answers | >= 90% |
| BLEU / ROUGE | N-gram precision/recall overlap vs. reference | Template & extractive summarization CI checks | Track trend, not absolute |
| BERTScore | Contextual-embedding token similarity | Cheap semantic regression test | >= 0.85 |
| Task completion rate | Tasks fully completed / Tasks attempted | Core agent KPI | >= 90% |
| Tool-call success rate | Valid tool results / Tool calls made | Tool integration health | >= 97% |
| Plan validity rate | Executable plans / Plans generated | Planner quality | >= 95% |
| Step efficiency | Minimal steps / Steps taken | Cost & latency root cause | >= 80% |
| Replanning rate | Tasks needing replan / Total tasks | Planner robustness trend | <= 15% |
| Human-intervention rate | Tasks escalated to human / Total tasks | Autonomy trend | <= 10% |
| Precision@k / Recall@k | Relevant in top k / k, or / total relevant | Retriever tuning | Precision@5 >= 0.80 |
| MRR | Mean of 1/rank of first relevant doc | First-hit-sensitive retrieval | >= 0.85 |
| NDCG@k | DCG@k / IDCG@k | Graded-relevance ranking quality | >= 0.90 |
| Precision / Recall / F1 (classifier) | TP/(TP+FP), TP/(TP+FN), harmonic mean | Guardrail & router components | F1 >= 0.90 |
| ROC-AUC | Area under TPR vs. FPR curve | Comparing classifier candidates | >= 0.95 |
| P95 / P99 latency | 95th/99th percentile response time | User-felt responsiveness SLA | P95 within committed SLA |
| Cost per task | Total tokens+tool cost / Completed tasks | Unit economics | Within budget per task class |
| Safety violation rate | Policy-violating responses / Total responses | Compliance gating | 0% for hard-blocked categories |
| Jailbreak success rate | Successful adversarial bypasses / Attempts | Red-team tracking | <= 1% |
| Demographic parity difference | \|P(pos\|A) - P(pos\|B)\| | Fairness auditing | <= 0.05 |
| Cohen's kappa (rater agreement) | (p_o - p_e)/(1 - p_e) | Rubric & judge reliability | >= 0.6 (substantial) |

## Interview Perspective

> **Q: How do you decide which metrics matter for a given agentic AI product, and how do you set thresholds?**  
>   
> I start from the failure modes that would actually hurt the business or the user, not from a generic metrics list. For a customer-facing support agent, an ungrounded answer that invents a refund policy is a trust and liability risk, so groundedness and hallucination rate become release-blocking gates. For an internal data-retrieval agent used by trusted employees, tool-call success rate and step efficiency matter more than adversarial safety testing, because the threat model is different.  
>   
> Concretely: I map the product's critical user journeys, attach the layer-by-layer metrics from this chapter to each journey, and separate them into release-blocking gates (hallucination rate, safety violation rate, P95 latency SLA) versus trend-watched health metrics (step efficiency, replanning rate) that inform investigation but don't block a ship. Thresholds are never invented in a vacuum — I set them from a baseline period of real usage plus a confidence interval (Section 10), so a threshold reflects actual observed variance rather than a round number that sounds good in a slide. And I revisit thresholds every quarter: a target that was reasonable at launch usually needs to tighten as the product matures and user expectations rise.
