# Part 14: Production Readiness Guide

*The go-live framework for shipping agentic AI systems safely*

---

## 1. Beyond "Tests Pass": What Production Ready Means for an Agentic System

For a conventional service, "production ready" is largely a code-quality question: does the build pass, does the test suite pass, is the deployment pipeline green. For an agentic AI system, code passing tests tells you almost nothing about whether the system is safe to expose to real users making real decisions. An agent can pass every unit and integration test and still take an unbounded action, call a tool with the wrong arguments under a rare phrasing, or degrade silently when the underlying model provider changes behavior. A Senior Agentic AI QA Lead's job is to define production readiness as a multi-dimensional gate, not a single green checkmark.

### 1.1 The five readiness dimensions

- **Operational readiness** - the system can be deployed, scaled, rolled back, and observed using the same muscle memory the team already has for other services. Deployment is scripted and repeatable, not a manual run of notebooks.
- **Safety readiness** - guardrails (input filtering, output filtering, tool permissioning, action limits) are enforced in code, tested against adversarial and edge-case inputs, and cannot be bypassed by a clever prompt or a chained tool call.
- **Observability readiness** - every prompt, tool call, retrieved document, model response, and cost unit is traceable end to end for any given user interaction, and dashboards exist to see system health without grepping logs.
- **Rollback readiness** - the team has actually executed a rollback in a staging or canary environment and measured how long it takes, not just written a rollback plan on a wiki page.
- **Organizational readiness** - a named on-call rotation exists, escalation paths are defined, runbooks are written and rehearsed, and there is a single accountable owner for the agent's behavior in production.

> QA Lead's rule of thumb: if you cannot answer "who gets paged, what do they see, and what do they do in the first five minutes" for a given failure mode, the feature is not production ready, regardless of test pass rate.

## 2. The Production Readiness Review (PRR) Framework

A Production Readiness Review is a structured, evidence-based gate that happens before an agentic feature is exposed to production traffic (or before a canary percentage is increased). Each gate below is commonly reduced to a checkbox in engineering trackers. A QA lead's actual job is to refuse the checkbox and demand the underlying evidence artifact.

### 2.1 Functional pass

Checkbox version: "all test cases passed." Evidence a QA lead should demand: the actual test execution report with pass/fail counts by scenario category (happy path, edge case, adversarial, multi-turn), the diff of any test cases skipped or marked flaky, and confirmation that the test suite was run against the exact model version and prompt version being shipped, not an earlier snapshot.

### 2.2 Safety / guardrail pass

Checkbox version: "guardrails enabled." Evidence to demand: a red-team test report showing specific adversarial prompts attempted (prompt injection, jailbreak, data exfiltration attempts, tool-scope escalation) with pass/fail per attempt; proof that guardrails are enforced server-side and not solely as a system-prompt instruction; and a listing of every tool the agent can invoke with its permission scope and blast radius.

### 2.3 Hallucination rate within threshold

Checkbox version: "hallucination testing done." Evidence to demand: a defined hallucination metric (e.g. percentage of responses containing an unsupported factual claim, measured against a labeled eval set of at least several hundred examples), the actual measured rate, the agreed threshold for launch, and the methodology used to label hallucinations (human review, LLM-as-judge with human-audited sample, or both). A single "looks good" demo run is not evidence.

### 2.4 Performance SLA met

Checkbox version: "performance tested." Evidence to demand: p50/p95/p99 latency for the full agent turn (not just the model call) under realistic concurrent load, cost per interaction at expected volume, and a load test report showing behavior at 2x and 5x expected peak traffic including how the system degrades (graceful queuing vs cascading timeouts).

### 2.5 Security review approved

Checkbox version: "security signed off." Evidence to demand: confirmation that the security team reviewed the actual tool-calling surface (what systems the agent can read from and write to), that secrets and credentials used by tools are scoped to least privilege, and that a review covered prompt-injection-driven data exfiltration paths specifically, since this class of vulnerability is unique to agentic systems and generic security reviews often miss it.

### 2.6 Monitoring / alerting enabled

Checkbox version: "dashboards exist." Evidence to demand: a live dashboard URL reviewed in the PRR meeting itself, a documented alert-routing table (which alert pages whom, at what severity), and proof that at least one alert has been test-fired end to end (not just configured) so the team knows the page actually arrives.

### 2.7 Rollback tested

Checkbox version: "rollback plan documented." Evidence to demand: a timestamped record of an actual rollback rehearsal in staging or canary, including the wall-clock time from decision to full revert, and confirmation of what state (in-flight conversations, cached context, partially completed tool actions) does and does not get cleaned up by the rollback.

### 2.8 Runbooks written

Checkbox version: "runbook exists in Confluence." Evidence to demand: the runbook has been walked through by someone who was *not* its author, that person could execute it without help from the writer, and it covers the specific failure modes unique to this agent (see Section 6), not a generic incident-response template.

### 2.9 Stakeholder signoff

Checkbox version: "PM approved." Evidence to demand: signoff from every function with a stake in the outcome - engineering, QA, security, the business owner accountable for the agent's decisions, and legal or compliance if the agent's output has regulatory weight (e.g. financial approvals, medical information, employment decisions). Signoff should be a named individual and a date, not a generic "team approved."

## 3. Observability Requirements

### 3.1 What must be traced or logged per interaction

- Full prompt sent to the model, including system prompt, injected context, and conversation history, with a hash or version ID of the prompt template used.
- Every tool call made: tool name, input arguments, output/result, latency, and success/failure status.
- Retrieved context for any RAG step: which documents or chunks were retrieved, their relevance scores, and the retrieval query itself.
- Model identity and version (e.g. exact model snapshot, not just a family name), plus any decoding parameters (temperature, max tokens, tool-choice mode).
- Latency broken down by stage: retrieval time, model inference time, each tool call, and total turn time.
- Token counts (input and output) and computed cost per interaction, attributable to a user, session, or feature for cost-driver analysis.
- Errors and their classification: model timeout, tool failure, guardrail block, malformed output requiring a retry, rate limit.
- The final response delivered to the user and any post-processing or filtering applied to it before delivery.

### 3.2 Distributed tracing across a multi-step agent workflow

An agent turn is rarely one call - it is a chain: retrieval, planning, one or more tool calls, possibly a reflection or verification step, then a final generation. Each of these must share a single trace ID so a QA engineer or on-call responder can pull up one interaction and see the entire causal chain, not scattered log lines across services. Standard distributed tracing (OpenTelemetry spans) works well here: treat each model call and each tool call as a child span of the parent "agent turn" span, and propagate the trace context through any queue or async boundary. Without this, debugging a bad output means guessing which of five services misbehaved.

### 3.3 Dashboards the QA/SRE team needs on day one

| Dashboard | Purpose |
|---|---|
| Latency (p50/p95/p99) by stage | Spot regressions in retrieval, model call, or tool call latency before users complain. |
| Hallucination / quality rate over time | Track the eval-derived quality metric on a rolling window against launch threshold. |
| Tool call success/failure rate | Detect a failing downstream integration before it silently degrades every turn. |
| Guardrail block rate | Sudden spikes indicate either an attack pattern or an over-aggressive filter change. |
| Cost per interaction and daily spend | Catch runaway token usage, prompt bloat, or retry storms driving cost. |
| Error rate by error class | Distinguish transient timeouts from systemic failures needing a rollback. |
| Traffic volume and canary split | Confirm the canary is receiving the intended percentage and behaving proportionally. |
| Escalation / human-handoff rate | Rising handoffs signal the agent is failing tasks it should complete autonomously. |

### 3.4 Alert design: page vs log

Not every anomaly deserves to wake someone up. Alert design should separate signals that require immediate human action from signals that are useful for later analysis.

| Condition | Response |
|---|---|
| Hallucination rate exceeds threshold for 3 consecutive windows | Page on-call - may require rollback. |
| Tool integration error rate above 20% for 5 minutes | Page on-call - user-facing failures likely. |
| Cost per hour exceeds 3x rolling baseline | Page on-call - possible retry loop or abuse. |
| Guardrail block rate spikes 10x baseline | Page on-call - possible adversarial traffic event. |
| Single tool call timeout (isolated) | Log only - retried automatically, review in weekly triage. |
| Minor latency p95 drift within 15% | Log only - track trend, no immediate action. |
| Individual low-confidence response flagged by judge | Log only - feed into weekly eval sample review. |

## 4. Deployment Strategy Testing

### 4.1 Canary release

Route a small percentage of real traffic (commonly 1-5%) to the new agent version - new prompt, new model version, or new tool configuration - while the remainder continues on the known-good baseline. Compare the same metric set (hallucination rate, latency, cost, tool error rate, escalation rate) between canary and baseline cohorts over a defined observation window before increasing the percentage. QA's role is to define, in advance, the statistical bar for "canary is healthy" (e.g. no metric regresses by more than X% with a minimum sample size) so the go/no-go on ramping up is not a subjective call made under launch-day pressure.

### 4.2 Shadow deployment

Run the new agent version in parallel on real production inputs, but never serve its output to the user - the existing version's output is what the user actually sees. The new version's outputs are logged and compared offline against the served output and against the eval set. This is the safest way to test behavior on real traffic distribution with zero user-facing risk, and it is particularly valuable for testing a new model version before any user is exposed to it. The limitation: shadow mode cannot observe how the new version would have handled a multi-turn conversation that diverged based on its own earlier responses, since the conversation history it sees is still shaped by the baseline's replies.

### 4.3 Blue/green for model or prompt version swaps

Maintain two fully independent environments (blue = current production, green = new version) and switch traffic atomically at the router or load-balancer level rather than in-process. For agentic systems this matters especially for prompt template and model version changes, where a bad prompt edit can be reverted instantly by flipping traffic back to blue with no redeploy. QA should verify that session state, conversation history, and any cached tool results are compatible across both environments, or that the swap boundary is placed at a clean conversation break.

### 4.4 Feature-flagged rollback

Wrap the new agent behavior in a feature flag evaluated per-request (per user, per tenant, or globally) so rollback is a config change, not a deployment. This is the fastest rollback path available and should be the default for prompt changes, tool-set changes, and guardrail threshold changes. QA should test that the flag flip takes effect within the target time budget and does not require restarting any warm caches or in-memory session state that would otherwise reference the old configuration.

## 5. Rollback and Kill-Switch Validation

A rollback plan that has never been executed is a hypothesis, not a control. QA must validate three distinct mechanisms before launch, each with a measured time-to-effect.

### 5.1 Full rollback

Trigger the actual rollback path (flag flip, blue/green switch, or version pin) in a staging or canary environment and measure wall-clock time from decision to the new behavior being fully reverted for all affected traffic. Define an explicit time budget up front (e.g. under 5 minutes for a flag-based rollback, under 15 minutes for a full redeploy) and treat exceeding it as a PRR blocker. Verify also that in-flight requests at the moment of rollback complete safely rather than erroring or producing a mixed-version response.

### 5.2 Manual kill-switch

Independent of version rollback, validate a kill-switch that can immediately stop the agent from taking any further autonomous action - for example, forcing every request into a safe fallback response or routing to a human queue - without requiring a code deploy. Test that a single on-call engineer can trigger it from a runbook-documented location (an internal admin panel or a config endpoint) within the same on-call session, under time pressure, without needing another engineer's help.

### 5.3 Partial rollback (tool-level disable)

Validate that a single risky tool (for example, a tool that issues refunds, sends emails, or modifies a database) can be disabled independently while the rest of the agent continues operating - the agent should gracefully decline or defer requests that need the disabled tool rather than failing the entire interaction. This is often the fastest and lowest-blast-radius mitigation available during an incident, and it should be tested explicitly rather than assumed to work because "the code has a flag for it."

## 6. Runbook Content QA Should Verify Exists

A runbook for an agentic system needs to cover failure modes that do not exist in traditional services. QA should verify each of the following is documented with specific, executable steps - not general principles.

### 6.1 Hallucination rate spike

- How the spike is detected (which dashboard/alert) and what the confirmed threshold breach looks like.
- First response action: is it an automatic fallback to a more conservative prompt/model, a traffic reduction, or a full rollback - and who decides which.
- How to pull a sample of the flagged bad responses for rapid human review to confirm it is a true positive.

### 6.2 Tool integration failing

- How to identify which tool is failing and whether the failure is the tool's dependency or the agent's call pattern.
- The partial-rollback procedure to disable that specific tool (Section 5.3) and what user-facing fallback message or behavior takes over.
- Who owns the downstream system and how to reach them if the failure is on their side.

### 6.3 Cost spike

- How to identify the driver: retry storm, prompt bloat, a specific tenant/user pattern, or an upstream model price change.
- A pre-approved spend ceiling and the automatic or manual action taken when it is approached (throttle, downgrade model, or pause feature).
- Who has authority to approve continued spend above the ceiling if the spike is legitimate demand rather than a bug.

### 6.4 On-call and escalation path

- Primary and secondary on-call named individuals or rotation schedule, with contact method and response-time expectation.
- Escalation path if the on-call engineer cannot resolve within a defined window (e.g. 30 minutes), including who the incident commander is for a production agentic-AI incident specifically.
- A clear statement of who can authorize a full rollback versus who can only authorize a partial mitigation.

## 7. Chaos and Game-Day Testing Before Launch

A game day is a scheduled, deliberate exercise where the team injects a realistic failure into a staging or canary environment and observes whether the actual response matches the runbook - without telling the on-call engineer in advance exactly what will happen. This is the single highest-leverage activity for finding gaps between documented process and real behavior under pressure.

### 7.1 Dependent API outage

Simulate a hard failure (timeout or 5xx) on a downstream API the agent's tools depend on. Verify: does the agent degrade gracefully (clear user-facing message, partial functionality) or does it hang, retry indefinitely, or produce a hallucinated answer to cover the missing data? Confirm the alert fires, the correct runbook section is found, and the partial-rollback procedure for that tool is exercised.

### 7.2 Model provider degradation or outage

Simulate elevated latency or outright unavailability from the model provider (via a proxy that injects delay or errors in a test environment). Verify whether a fallback model or cached-response strategy exists, whether the system fails open (serves something, possibly wrong) or fails closed (declines cleanly), and confirm the team's stated preference for this tradeoff is actually what happens.

### 7.3 Adversarial traffic spike

Simulate a burst of prompt-injection or jailbreak attempts, either from a saved red-team corpus replayed at volume or a synthetic generator. Verify the guardrail block rate dashboard reflects it, the alert fires at the right severity, and confirm no injected instruction actually succeeded in escaping the guardrail during the exercise.

### 7.4 Verifying the response matches the runbook

For every game day, capture: time to detect, time to correct diagnosis, time to mitigation, and whether the responder needed to improvise steps the runbook did not cover. Any improvisation is a runbook gap to close before launch, not an acceptable one-off. Treat a game day with no findings as a signal the exercise wasn't realistic enough, not as proof of readiness.

## 8. Post-Launch Monitoring Cadence

### 8.1 First 24 hours: intensive watch

Assign a dedicated human watcher (not just automated alerts) for the first 24 hours, with a defined check interval (e.g. every 30 minutes) against the core dashboards: latency, hallucination rate, tool error rate, cost, and guardrail blocks. Pre-agree the rollback trigger conditions for this window in writing before launch, so no one is negotiating the bar for rollback while already under incident pressure.

### 8.2 Week-1 review

At the end of week one, review cumulative metrics against the PRR thresholds, review every escalation and human-handoff case for patterns, and review the actual cost run-rate against the pre-launch estimate. Decide explicitly whether to hold the canary percentage, ramp further, or roll back based on this data, and record the decision and rationale.

### 8.3 30-day stability review

At 30 days, assess drift: has the hallucination rate crept upward as usage patterns diverged from the original eval set, has cost per interaction changed as users adopt new usage patterns, and have any tool integrations changed behavior upstream without notice. This review should also confirm the eval set itself is refreshed with real production examples, since a static pre-launch eval set becomes progressively less representative over time.

### 8.4 What triggers a post-launch rollback decision

- Any core metric (hallucination rate, tool error rate, cost per interaction) breaching its PRR threshold for a sustained window, not a single spike.
- A confirmed safety incident: a guardrail bypass that reached a user, or an unauthorized action taken by a tool.
- A confirmed harm event reported by a user or support team, even if dashboards look nominal - user reports can surface issues metrics do not capture.
- Loss of visibility itself: if tracing or monitoring goes dark, treat that as a trigger to pause ramp-up until observability is restored, since an unobserved agent cannot be considered safe regardless of its actual behavior.

## 9. Worked Example: PRR Scorecard for an AI Expense-Report Approval Agent

Scenario: an agent reviews submitted expense reports, checks them against policy, and either auto-approves, auto-rejects with a reason, or escalates to a human approver. It has tool access to the expense database (read/write) and the company policy document store (read only), and can email the submitter.

| Category | Evidence Required | Status | Owner |
|---|---|---|---|
| Functional pass | Test report: 400+ scenarios incl. multi-currency, duplicate submissions, missing receipts | Pass | QA Lead |
| Safety/guardrail | Red-team report: injection via receipt OCR text, forged policy citations | Pass | Security |
| Hallucination rate | Policy-citation accuracy 98.5% vs 97% threshold on 500-item eval set | Pass | QA Lead |
| Performance SLA | p95 turn latency 4.2s vs 6s SLA at 3x peak load | Pass | SRE |
| Security review | Least-privilege check on DB write scope; PII handling in email tool reviewed | Pass | Security |
| Monitoring/alerting | Dashboards live; auto-approval-rate and override-rate alerts test-fired | Pass | SRE |
| Rollback tested | Flag-based rollback measured at 90s in staging rehearsal | Pass | Eng Lead |
| Partial rollback (tool) | DB-write tool disabled independently; agent falls back to escalate-only mode | Pass | Eng Lead |
| Runbooks | Runbook walked through by on-call engineer not involved in build | Conditional | QA Lead |
| Cost model | Cost per report $0.038 vs $0.05 budget at projected volume | Pass | Finance/Eng |
| On-call/escalation | Rotation staffed; escalation path to Finance Ops for disputed auto-rejections | Pass | Eng Manager |
| Stakeholder signoff | Finance Ops owner, Security, and QA Lead signed; Legal review pending for auto-reject language | Conditional | PM |

Two items are conditional, not blockers: the runbook needs one more walkthrough revision after the independent reviewer found the escalation contact list outdated, and Legal's review of auto-rejection wording is in progress. Per the framework in Section 10, conditional items with a bounded timeline and an assigned owner can accompany a go decision if they do not touch safety or financial-control risk; both conditions here qualify since neither blocks safe operation of the agent itself.

## 10. Go/No-Go Decision Framework for Production Launch

A production-launch go/no-go is a different decision from a test-cycle go/no-go. A test-cycle decision asks "is this build good enough to move to the next stage of testing." A production-launch decision asks "are we willing to be accountable for what this system does to real users, with real money or real data, starting now." The bar is higher and the sign-off authority is broader.

### 10.1 Sign-off authority

- QA Lead: confirms functional, safety, and hallucination-rate evidence meets threshold - has authority to block on any of these regardless of business pressure to launch.
- Engineering Lead / SRE: confirms performance SLA, rollback, and monitoring readiness.
- Security: confirms the security review and, for agentic systems specifically, the tool-permission and prompt-injection review.
- Business owner: confirms the feature meets its intended purpose and accepts operational accountability post-launch.
- Legal/Compliance (where applicable): confirms regulatory or contractual obligations are met for the specific decisions the agent is authorized to make.
- Final go/no-go is a joint decision, but any one of QA, Security, or Engineering can issue a hard block; the business owner cannot overrule a safety or security block unilaterally.

### 10.2 Hard blockers vs conditional-go items

A hard blocker is any gap that means the agent could take an unsafe, unauthorized, or irreversible action, or that means the team cannot see or stop the agent once it is live. A conditional-go item is a gap that is documented, owned, time-boxed, and does not touch safety, security, or financial-control risk.

| Hard Blockers | Conditional-Go Items |
|---|---|
| Guardrail bypass found and unresolved | Runbook needs a minor content update |
| Rollback not tested or exceeds time budget | Non-critical dashboard panel still pending |
| No on-call coverage defined | Legal review of copy pending, non-blocking wording |
| Hallucination rate above threshold | Load test done at 2x but not yet 5x peak |
| Tool can take irreversible action with no kill-switch | Cost dashboard alert threshold not yet tuned |

Every conditional-go item at launch must have a named owner and a committed date, and should be tracked with the same rigor as a production incident follow-up - conditional items that quietly become permanent are how production readiness erodes over time.

> **Interview Perspective:** "Walk me through how you'd decide an agentic AI feature is ready for production."  
>   
> Strong answer structure: start by rejecting the premise that tests-passing equals ready. State that you'd run a formal Production Readiness Review across functional, safety, hallucination-rate, performance, security, observability, rollback, runbook, and stakeholder dimensions - and for each, describe the specific evidence artifact you'd demand rather than accept a checkbox. Emphasize that you'd personally verify rollback and kill-switch mechanisms have been executed, not just documented, and that you'd run at least one game-day exercise simulating a dependency outage or adversarial traffic before launch. Close by describing the post-launch plan: an intensive first-24-hour watch with pre-agreed rollback triggers, a week-1 data review, and a 30-day stability check - because production readiness is a decision you keep making, not a gate you pass once. Interviewers are listening for whether you treat safety and rollback readiness as equally important to functional correctness, and whether you can name concrete evidence artifacts instead of vague process nouns.
