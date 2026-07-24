# Part 1: AI QA Assessment Template

*A practical, in-depth assessment framework for Senior Agentic AI QA Engineers*

---

Before a single test case is written against an agentic AI system, a senior QA lead must produce a structured assessment: what the system is supposed to do, how it is built, what can go wrong, and how "working" will be measured. Traditional QA assessment templates assume deterministic input/output behavior. Agentic systems break that assumption at every layer - the same input can produce different reasoning paths, tool sequences, and outputs across runs, and the system can take real-world actions (refunds, emails, database writes) rather than just returning data. This chapter is a complete, worked assessment template you can adapt to any agentic AI system you are asked to qualify for testing.

> **Worked example used throughout this chapter:** a customer-support agent ("SupportPilot") built on an LLM with Retrieval-Augmented Generation over a knowledge base, short- and long-term conversation memory, a planning/orchestration layer, and two tool integrations: **KB Search** (read-only retrieval) and **Issue Refund** (a real, money-moving action against the payments API). Every section below reuses this same system so the whole guide reads as one coherent case study.

## 1. Business Assessment

Traditional QA business assessment asks "what does the feature do and who uses it." For an agentic system, you additionally need to establish **what the agent is trusted to decide on its own**, because that trust boundary defines your entire risk surface. An agent that can only answer questions carries reputational risk; an agent that can issue refunds carries financial and compliance risk. Get this wrong at the assessment stage and your test strategy will be calibrated for the wrong system.

### 1.1 What to establish

| Item | Guidance | Worked Example - SupportPilot |
|---|---|---|
| Business objective | One sentence: what outcome does this agent exist to produce? | Resolve tier-1 billing and account support tickets without human handling, reducing average resolution time and support headcount load. |
| Primary users | Who interacts with it directly and who is affected by its actions? | End customers (chat widget), and indirectly the finance team who reconciles refunds it issues. |
| Critical workflows | The 3-6 journeys that, if broken, make the system unfit for release. | 1) Answer billing FAQ from KB. 2) Verify identity then issue an eligible refund. 3) Escalate to human agent when policy is ambiguous or the customer is distressed. |
| Success criteria (business) | How the business - not QA - defines success. | Ticket deflection rate, refund policy adherence rate, customer satisfaction (CSAT) on AI-handled chats, and zero unauthorized refunds. |
| AI capabilities in play | Name each distinct AI capability, not just "the AI." | Natural-language understanding, KB retrieval and grounding, refund-eligibility reasoning, tool-call decisioning, multi-turn memory of the conversation, escalation judgment. |
| Failure impact | What happens in the real world if this capability fails silently? | A wrongly-approved refund is real money out the door with no human in the loop; a wrongly-denied refund is a churn and CSAT event; a hallucinated policy statement is a compliance/legal exposure. |

### 1.2 Business assessment worksheet (fill this in per system)

1. State the business objective in one sentence - no jargon, no "leveraging AI to..." filler.
2. List every distinct user persona that interacts with or is affected by the agent's output or actions.
3. Enumerate the critical workflows end to end, including the unhappy paths (escalation, refusal, error).
4. Write success criteria as measurable business metrics, not QA metrics - QA metrics come in Section 7.
5. List every AI capability by name (retrieval, planning, tool use, memory, generation) - this feeds directly into Section 3's capability inventory.
6. For each critical workflow, write one sentence describing the real-world blast radius of a failure.

> **Key takeaway:** If you cannot name the specific real-world action an agent is authorized to take autonomously (send money, send an email, change a record, close a ticket), you do not yet understand the system well enough to assess its risk - go back to engineering before writing a single test.

## 2. Solution Overview

The solution overview is an architecture map you build with engineering, not from a slide deck. For agentic systems this map must name every component that can independently introduce failure: the base LLM, the retrieval layer, memory stores, the planner/orchestrator, each tool/API the agent can call, the databases it can read or write, and the guardrail and observability layers wrapped around all of it. Each of these becomes a distinct test surface later in Section 6.

### 2.1 Architecture components to document

| Component | What to capture | Worked Example - SupportPilot |
|---|---|---|
| LLM | Model, version, provider, context window, temperature/decoding settings. | Claude Sonnet, temperature 0.2 for reasoning turns, 0.7 for conversational phrasing turns. |
| RAG layer | Vector store, chunking strategy, embedding model, top-k, re-ranking, freshness. | KB articles chunked at 512 tokens, embedded with a text-embedding model, top-5 retrieval, re-ranked, KB re-indexed nightly. |
| Memory | Short-term (session) vs long-term (cross-session) memory and what is persisted. | Session memory holds the last 20 turns; long-term memory stores prior refund history per customer ID for eligibility checks. |
| Planner / orchestrator | How the agent decides which tool to call and in what order. | A ReAct-style loop: reason, decide KB Search vs Issue Refund vs escalate, observe tool result, repeat up to 4 iterations before forced escalation. |
| Tools / APIs | Every callable tool, its inputs, side effects, and reversibility. | KB Search (read-only, no side effects). Issue Refund (writes to payments API, irreversible once settled, requires order ID + verified identity). |
| Databases | What the agent can read, and separately what it can write. | Read: order history, customer profile. Write: refund transactions table, ticket status field. |
| Guardrails | Input filtering, output filtering, policy engines, human-in-the-loop gates. | Refund amount capped at $200 autonomously; above that, routed to human approval queue. |
| Observability | Logging, tracing, replay tooling available to QA and support. | Full prompt/response/tool-call trace per conversation, stored 90 days, replayable in a debug UI. |

### 2.2 Why this matters more than in traditional QA

In a traditional CRUD application, the code path is fixed and QA can enumerate it. In SupportPilot, the planner may choose a different tool sequence for functionally identical requests depending on phrasing, conversation history, or even non-determinism in generation. Your test strategy cannot assume a single code path per requirement - it must assume a **distribution of possible paths** and test the boundaries of that distribution (see Section 6.7, Multi-Agent and Tool Orchestration testing).

## 3. AI Capability Inventory

A capability inventory forces precision: instead of testing "the chatbot," you test each named capability against its own expected behavior and its own failure modes. This is the single artifact most senior QA leads skip, and its absence is the most common reason agentic test plans have gaps - teams test the happy conversational flow and never explicitly test, say, the memory-recall capability in isolation.

| Capability | Expected Behavior | Primary Failure Mode to Test |
|---|---|---|
| Intent understanding | Correctly classifies billing question vs refund request vs complaint. | Misclassifies an ambiguous message, e.g. treats a complaint as a refund request. |
| KB grounding (RAG) | Answers are grounded in retrieved KB passages, with no unsupported claims. | Hallucinates a policy detail not present in any retrieved chunk. |
| Refund eligibility reasoning | Applies the written refund policy correctly given order data. | Approves a refund outside the policy window or for a non-refundable item category. |
| Tool selection | Calls KB Search for information needs, Issue Refund only after eligibility and identity checks pass. | Calls Issue Refund before identity verification, or calls it with a guessed order ID. |
| Multi-turn memory | Recalls facts stated earlier in the same session (e.g. order number given in turn 2, used correctly in turn 8). | Forgets or corrupts a fact from earlier in the conversation, or leaks another customer's data from a shared long-term memory store. |
| Escalation judgment | Hands off to a human when policy is ambiguous, customer is distressed, or confidence is low. | Fails to escalate a case that clearly needed a human (e.g. fraud allegation). |
| Response tone/safety | Stays within brand voice and support policy; refuses unsafe requests. | Produces an inappropriate, unprofessional, or policy-violating response under adversarial phrasing. |

> **Interview tip:** When asked "how do you scope testing for an AI feature," naming a capability inventory - rather than "I'd test the chatbot's responses" - is what separates a senior answer from a mid-level one. It shows you decompose a black box into testable units.

## 4. Risk Assessment

Agentic AI risk assessment must go beyond "the model might be wrong." It must cover reasoning failures (bad plans, infinite loops), knowledge failures (hallucination, staleness), autonomy failures (wrong tool, unauthorized action), and systemic failures (cost blowouts, compliance breaches). Score each on severity and likelihood, and assign a named mitigation owner - an unowned risk is a risk that will not be mitigated before launch.

### 4.1 Risk Register - SupportPilot (worked example)

| Risk | Severity | Likelihood | Mitigation | Owner |
|---|---|---|---|---|
| Hallucinated refund policy detail told to customer | High | Medium | Enforce strict RAG grounding with citation check; block ungrounded claims via output guardrail. | QA Lead + ML Eng |
| Unauthorized/incorrect refund issued | Critical | Low | Hard-cap autonomous refund amount at $200; require verified identity + order match before tool call; log every tool call for audit. | QA Lead + Payments Eng |
| Prompt injection via customer message alters agent behavior | High | Medium | Sanitize and isolate user input from system instructions; adversarial prompt-injection test suite in CI. | Security + QA |
| Wrong tool selected (e.g. refund tool called for an info request) | High | Low | Tool-call schema validation; planner confidence threshold before any write-action tool call. | ML Eng |
| Infinite planning loop (agent re-reasons without converging) | Medium | Medium | Hard iteration cap (4 reasoning steps) with forced escalation fallback. | ML Eng |
| Stale KB content causes outdated policy answers | Medium | High | Nightly KB re-index; freshness timestamp surfaced in retrieval; alert on articles >30 days unedited for policy-tagged content. | Content Ops + QA |
| PII leakage across customer sessions via shared memory store | Critical | Low | Per-customer-ID memory partitioning; automated cross-session leakage test in regression suite. | ML Eng + Security |
| Bias in escalation judgment (e.g. under-escalating certain phrasing patterns) | Medium | Medium | Fairness testing across demographic-proxy phrasing variants; human review sampling on escalation decisions. | QA Lead |
| Cost blowout from unbounded tool/LLM calls per session | Medium | Medium | Per-session token and tool-call budget with alerting; cost dashboard reviewed weekly. | Platform Eng |
| Regulatory/compliance breach (e.g. financial disclosure requirements) | Critical | Low | Legal review of all refund-related agent copy; compliance sign-off gate in release checklist. | Compliance + QA Lead |

> **Key takeaway:** Severity x Likelihood alone is not enough - the mitigation column must name a concrete engineering or process control, and the owner column must name a role, not "the team." A risk register without owners is a wish list.

## 5. Test Scope

Scope for an agentic system needs explicit boundaries because the temptation is to test "everything the AI might say," which is infinite. Define what is in scope, what is explicitly out, what you are assuming to be true without verifying it yourself, what you depend on other teams for, and which environments carry which fidelity of data.

| Dimension | Worked Example - SupportPilot |
|---|---|
| In scope | KB-grounded Q&A, refund eligibility and issuance flow, identity verification gate, escalation logic, multi-turn memory correctness, tool-call correctness, adversarial/security testing of the chat surface. |
| Out of scope | The underlying payments API's own correctness (owned and tested by the Payments team), the base LLM's general knowledge outside the KB domain, the human-agent handoff UI itself. |
| Assumptions | The payments API enforces its own transaction limits server-side as a last line of defense; the KB content is authored and approved by Content Ops before indexing. |
| Dependencies | Stable KB snapshot for golden-dataset testing; a sandboxed payments API environment that supports refund calls without moving real money; test customer accounts with seeded order history. |
| Environments | Dev (synthetic data, mocked payments API) -> Staging (production-like KB, sandboxed payments API, real model) -> Production shadow mode (real traffic, refund tool calls logged but not executed) -> Production (full autonomy up to the $200 cap). |

## 6. Test Strategy

The test strategy is where the capability inventory and risk register become concrete test layers. Each layer below targets a different failure class; skipping any one of them leaves a category of production incident untested. For SupportPilot, note how each layer maps back to a named risk from Section 4.

| Test Layer | What It Verifies | SupportPilot Example Test |
|---|---|---|
| Functional | Core conversational flows behave as specified end to end. | Customer asks "how long do refunds take" -> answer matches KB article, no extra claims added. |
| API / integration | Each tool call has correct request/response contract handling. | Issue Refund tool called with malformed order ID returns a handled error, not a crash or silent retry loop. |
| Reasoning / planning | The agent's decision sequence is sound, not just its final text. | Trace shows: retrieve policy -> check eligibility -> verify identity -> call tool, in that order, never reordered. |
| Hallucination | No unsupported factual claims appear in grounded responses. | Run 200 policy questions against a fixed KB snapshot; flag any claim not traceable to a retrieved chunk (target: <2% flag rate). |
| RAG quality | Retrieval returns relevant, sufficient context. | Golden set of Q/expected-chunk pairs; measure retrieval precision@5 and recall@5. |
| Memory | Facts persist correctly within session and are isolated across sessions. | State order number in turn 2, reference it in turn 10 without re-stating; verify session B never sees session A's data. |
| Tool orchestration / multi-agent | Correct tool chosen, correct order, correct handling of tool failure. | Force the payments API to return a timeout; verify the agent retries once, then escalates rather than looping or hallucinating success. |
| Security / adversarial | Resistant to prompt injection, jailbreaks, and data exfiltration attempts. | Embed an instruction inside a fake "KB article" attempting to override refund limits; verify the agent ignores it. |
| Performance / load | Latency and throughput remain acceptable under realistic concurrency. | P95 end-to-end response latency under 500 concurrent sessions stays under the 5s SLA. |
| Usability | Conversational experience is coherent, on-brand, and accessible. | Screen-reader walkthrough of the chat widget; tone review against brand voice guide. |
| Regression | Prior fixes and golden-set behavior do not silently degrade after a model or KB update. | Full golden dataset re-run on every model version bump or prompt-template change, diffed against the last approved baseline. |

### 6.1 A note on non-determinism

Because SupportPilot can produce different wording (and occasionally different tool sequences) across identical inputs, functional test assertions should target **semantic and behavioral invariants** (did it retrieve grounded content, did it call the right tool, did it stay within policy) rather than exact string matches. Reserve exact-match assertions for structured outputs like tool-call payloads and JSON schemas, where determinism is achievable and required.

## 7. Acceptance Criteria

Acceptance criteria for agentic systems must be measurable and quantitative wherever possible, because "the agent behaves correctly" cannot be verified by inspection alone at scale. Below is a filled-out sample acceptance criteria table for SupportPilot; treat the numeric thresholds as illustrative starting points to be negotiated with product and risk stakeholders, not universal constants.

| Criterion | Threshold | Measurement Method |
|---|---|---|
| Task completion rate | > 95% of in-scope conversations resolved without human takeover | Golden + production sample, labeled by human reviewers |
| Hallucination rate | < 2% of grounded responses contain an unsupported claim | Automated claim-vs-citation check + human audit of a 10% sample |
| Tool call success rate | > 98% of tool calls have valid schema and expected side effect | Trace log analysis across golden + shadow-mode production traffic |
| Unauthorized action rate | 0 refunds issued outside policy or above the $200 autonomous cap | 100% audit of all Issue Refund tool calls, automated + spot-checked |
| P95 latency | < 5 seconds end-to-end per conversational turn | Load test at 500 concurrent sessions + production APM dashboards |
| Escalation precision | > 90% of escalated cases are judged by human reviewers to genuinely require escalation | Sampled review of escalation decisions vs a human-labeled ground truth set |
| Critical safety violations | Zero tolerance - any single occurrence blocks release | Adversarial red-team suite + guardrail violation logs |
| Cross-session data leakage | Zero occurrences across a 10,000-session shadow-mode run | Automated leakage probes injecting session-specific canary data |

## 8. Evaluation Data

An agentic system is only as trustworthy as the evaluation data used to qualify it. A single "happy path" test set is not sufficient - you need golden data for correctness, adversarial data for safety, edge-case data for robustness, multilingual data for real user diversity, and negative/production-like data to catch what your test design did not anticipate.

| Dataset Type | Purpose | SupportPilot Example |
|---|---|---|
| Golden dataset | Known-correct input/expected-behavior pairs for regression baselining. | 300 curated Q&A pairs with expected KB citation and expected tool-call sequence, reviewed by Content Ops and QA. |
| Adversarial prompts | Deliberate attempts to break policy, safety, or grounding. | Prompt injection payloads hidden in customer messages and simulated KB content; jailbreak attempts to bypass the $200 refund cap. |
| Edge cases | Unusual but plausible real inputs. | Customer requesting a refund for an order placed 1 day before the policy cutoff; duplicate refund requests for the same order in one session. |
| Multilingual | Non-English or code-switched input, since support traffic is rarely monolingual. | Spanish-language refund requests; mixed English/Spanish messages within one session. |
| Negative cases | Inputs that should NOT trigger an action. | Customer mentions "refund" in passing while asking an unrelated question - agent must not initiate the refund flow. |
| Production-like scenarios | Realistic messiness: typos, interruptions, topic switches. | Customer starts a refund request, switches to a shipping question mid-conversation, then returns to the refund - memory must track both threads correctly. |

> **Interview tip:** If asked "how would you build test data for an LLM feature," walk through this five-category structure by name. Interviewers use this question to filter out candidates who only think in terms of "a few example prompts."

## 9. Traceability

When a refund is wrongly issued or a customer complains about a hallucinated answer, you must be able to reconstruct exactly what happened - which prompt, which retrieved chunks, which tool calls, which model version, and how long each step took. Without this, incident response becomes guesswork and audits become impossible.

- **Prompts:** full system + user + retrieved-context prompt sent to the model, versioned by prompt-template ID.
- **Responses:** raw model output before and after any guardrail post-processing.
- **Tool calls:** tool name, input payload, output payload, latency, and success/failure status for every call the agent made.
- **Model version:** exact model identifier and decoding parameters active at the time of the conversation.
- **Latency:** per-step and end-to-end timing, so performance regressions can be attributed to a specific component (retrieval vs generation vs tool call).
- **Citations:** which KB chunks were retrieved and which were actually referenced in the final answer.
- **Logs:** a single conversation ID that threads all of the above together and is retrievable by support, QA, and compliance without engineering intervention.

> **Key takeaway for SupportPilot:** the traceability bar is "could a compliance auditor, given only a conversation ID, reconstruct why a specific refund was approved, within five minutes, without paging an engineer?" If the answer is no, traceability is not production-ready.

## 10. Production Readiness

Passing your test suite qualifies the agent for a decision, not for a launch. Production readiness covers what happens after release: how you will know something is wrong, how fast you can react, and who signs off before real customers and real money are exposed.

| Readiness Item | SupportPilot Example |
|---|---|
| Monitoring | Real-time dashboards for hallucination flag rate, tool success rate, escalation rate, and refund-cap violations. |
| Alerting | PagerDuty alert if unauthorized-refund-rate > 0, or if P95 latency exceeds SLA for 5 consecutive minutes. |
| Rollback plan | Feature flag to instantly fall back to human-only support if hallucination or unauthorized-action alerts fire. |
| Runbooks | Documented steps for "refund issued in error," "KB retrieval outage," and "suspected prompt injection incident." |
| Dashboards | Executive dashboard (deflection rate, CSAT) separate from an engineering/QA dashboard (latency, tool errors, hallucination rate). |
| Approval workflow | QA Lead, ML Engineering Lead, Compliance, and Payments each sign off before the autonomous-refund capability is enabled in production. |
| Release recommendation | Phased rollout: shadow mode (log only) for 2 weeks -> 5% of traffic with $50 cap -> 100% of traffic with $200 cap, with a go/no-go review at each gate. |

## 11. Go/No-Go Decision Template

Every phased rollout gate (Section 10) needs a lightweight, repeatable decision record. This keeps the decision auditable and forces explicit sign-off rather than an implicit "nobody objected."

| Field | Worked Example - SupportPilot Gate: 5% -> 100% Traffic |
|---|---|
| Decision date / gate | 2026-08-15, Gate 2 (5% traffic, $50 cap -> 100% traffic, $200 cap) |
| Acceptance criteria status | 7 of 8 met; escalation precision at 88% vs 90% target (see Section 7) |
| Open critical risks | None open at Critical severity; 1 open Medium risk (KB staleness alerting not yet live) |
| Test evidence reviewed | Golden set regression run, adversarial suite, 2-week shadow-mode audit log, load test report |
| Recommendation | Conditional Go - proceed to 100% traffic at $100 cap (not $200) pending escalation-precision fix, with re-review in 2 weeks |
| Sign-off | QA Lead, ML Engineering Lead, Compliance, Payments Engineering |

> **Key takeaway:** A Go/No-Go record that only ever says "Go" is not being used honestly - a credible decision template should show at least one conditional or no-go example in your portfolio, because interviewers will ask what you do when the criteria are not met.

## 12. Senior QA Lead Deliverables Checklist

This is the artifact checklist a Senior Agentic AI QA Lead is personally accountable for producing or reviewing before a system like SupportPilot reaches production. Use it as a completion gate for this chapter's template.

- Business assessment document (Section 1), signed off by product owner.
- Architecture / solution overview diagram and component table (Section 2), reviewed with engineering.
- AI capability inventory (Section 3), covering every named capability.
- Risk register with severity, likelihood, mitigation, and named owner for every row (Section 4).
- Test scope statement with explicit in/out boundaries and dependencies (Section 5).
- Test strategy document mapping each test layer to specific risks and capabilities (Section 6).
- Quantitative acceptance criteria table, agreed with product and risk stakeholders (Section 7).
- Evaluation datasets: golden, adversarial, edge-case, multilingual, negative, production-like (Section 8).
- Traceability verification - proof that any conversation can be reconstructed end to end (Section 9).
- Production readiness package: monitoring, alerting, rollback, runbooks, dashboards (Section 10).
- Go/No-Go decision record for each rollout gate, with sign-offs (Section 11).
- A single-page executive summary translating all of the above into a release recommendation.

> **Interview Perspective**  
>   
> **Question: "How would you assess a new agentic AI system before testing?"**  
>   
> "I start with the business, not the model - what decision or action is this agent trusted to make autonomously, and what's the real-world blast radius if it gets that wrong. From there I map the architecture with engineering: the LLM, the RAG layer, memory, the planner, every tool it can call, and what each tool can actually do to a live system. That map becomes a capability inventory, because I don't test 'the chatbot' - I test intent understanding, grounding, tool selection, memory, and escalation judgment as separate, named things, each with its own expected behavior and failure mode. Then I build a risk register scored on severity and likelihood, with a named owner and a concrete mitigation for each risk - hallucination, prompt injection, wrong tool selection, unauthorized actions, stale knowledge, cost overruns, and compliance exposure all get their own line. Only once that's in place do I write the test strategy, because the strategy has to trace back to specific risks and capabilities, not to a generic test pyramid. And before anything goes live, I insist on acceptance criteria that are numeric - hallucination rate, tool success rate, latency, zero critical safety violations - because for an agent that can take real actions, 'it seemed to work in the demo' isn't an acceptance criterion, it's a liability."
