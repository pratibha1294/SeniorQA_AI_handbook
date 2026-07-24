# Part 4: Reasoning & Planning Testing Guide

*Validating multi-step decision making in agentic AI*

---

## 1. Reasoning and Planning in Agent Architectures

A single-turn LLM call maps one prompt to one response. An agent is different: it is given a **goal**, and it must autonomously decide a sequence of internal reasoning steps and external tool calls that get it from the current state to that goal. The component responsible for this is usually called the **planner** or **orchestrator**, and the loop it runs looks like:

> **Goal &rarr; Plan &rarr; Step Execution &rarr; Observation &rarr; Replan &rarr; ... &rarr; Final Answer**  
> The agent forms an initial plan from the goal, executes the first step (often a tool call), observes the result, updates its internal belief state, and decides whether to continue the existing plan, revise it, or terminate. This loop can run for a handful of steps or for hundreds.

### 1.1 Common Planning Patterns

- **ReAct (Reason + Act):** the agent interleaves a short reasoning trace ("Thought") with a single tool call ("Action") and the tool's result ("Observation"), one step at a time. There is no explicit upfront plan — the plan emerges implicitly, one step ahead, from the accumulating context. This is cheap and reactive but prone to short-sighted decisions on long-horizon tasks.
- **Plan-and-Execute:** the agent first produces a full multi-step plan (e.g. a numbered list of sub-tasks) before executing any of it, then executes steps one by one, optionally re-planning the remainder when a step's outcome invalidates later steps. This exposes the plan as an inspectable artifact, which is exactly what makes it easier to test.
- **Tree-of-Thought / deliberative search:** the agent explores multiple candidate reasoning branches or plans in parallel (a tree rather than a single chain), scores them, and prunes to the most promising path before committing to execution. Used when the first plan that comes to mind is frequently wrong or when the cost of an irreversible action is high.

### 1.2 Why This Needs Its Own Test Discipline

Single-turn prompt testing asks: *given this input, is this output good?* Reasoning and planning testing asks a fundamentally different question: *given this goal and this environment, does the sequence of decisions the agent makes actually converge on the goal, in a bounded number of steps, using the right tools, in the right order, and recovering correctly when something goes wrong along the way?* The unit under test is not a single response but a **trajectory** — the ordered sequence of (thought, action, observation) triples. This has consequences for QA:

- Correctness is only assessable across the whole trajectory, not any single step in isolation — a locally reasonable step can be globally wrong (e.g. correct tool, correct arguments, wrong time to call it).
- The state space is combinatorial: the same goal can be reached via many valid plans, so test oracles cannot simply diff against one gold trajectory string.
- Non-determinism compounds across steps — small variance at step 2 changes the observation the agent conditions on at step 3, so flakiness in agentic tests looks different from flakiness in single-turn tests and needs statistical (pass@k, majority-vote) rather than binary evaluation.
- Environment and tool behavior are part of the system under test. Planning tests must control and vary the environment (inject errors, stale data, ambiguous tool outputs) the same way single-turn tests vary the prompt.

## 2. Failure Modes Catalog

These are the recurring ways planning and reasoning break in production agents. Each should have at least one dedicated test technique from Section 3 mapped to it, and ideally a metric from Section 5 that tracks its rate over time.

| Failure Mode | What It Looks Like | Typical Root Cause |
|---|---|---|
| Wrong plan decomposition | Goal is broken into sub-tasks that don't actually compose to the goal, or a sub-task is subtly different from what's needed. | Weak task-decomposition prompting; planner never sees a worked example of decomposition for this goal class. |
| Missing steps | A necessary sub-task (e.g. checking a constraint, confirming with the user) is silently dropped from the plan. | Planner treats an implicit precondition as already satisfied; no plan-completeness check before execution. |
| Redundant / looping steps | The same tool is called repeatedly with equivalent arguments, or the agent re-derives information it already has. | No de-duplication against prior observations; context window truncation drops the earlier result. |
| Premature termination | Agent emits a final answer before all plan steps are executed or before required verification has occurred. | Planner's stopping criterion triggers on surface cues ("I found a flight") rather than task-completion checks. |
| Wrong tool chosen for a step | A step that requires tool A is executed with tool B, producing a plausible but wrong result. | Tool descriptions overlap or are ambiguous; planner defaults to the most recently used tool. |
| Wrong step ordering / dependency violation | A step runs before the step it depends on has produced its output (e.g. booking a hotel before dates are confirmed). | Plan-and-execute planner does not encode explicit dependency edges between steps. |
| Failure to replan after a tool error | A tool call errors or returns empty, and the agent proceeds as if it had succeeded, or repeats the identical call unchanged. | No error-handling branch in the agent loop; tool errors are not distinguished from normal observations. |
| Failure to use new information from an observation | An observation contradicts an earlier assumption baked into the plan, but the plan is not updated. | Planner conditions on the original goal framing rather than the latest state; context staleness. |
| Reasoning shortcuts that skip verification | Agent asserts a fact or a sub-task result without calling the tool that would verify it (e.g. claims a price without querying it). | Model pattern-completes a plausible-sounding answer instead of grounding in tool output. |
| Infinite loops / non-termination | Agent cycles through the same 2-3 steps without making progress, never reaching a terminal state. | No progress metric or max-step guard; ambiguous termination condition. |
| Overconfident final answer despite failed sub-steps | Final response is stated with full confidence even though one or more sub-tasks errored, timed out, or returned partial data. | Final-answer synthesis step doesn't inspect the status of intermediate steps, only their content. |

## 3. Test Technique Catalog

### 3.1 Plan-Validity Checking Against a Rubric

Before execution ever happens (plan-and-execute architectures) or after reconstructing the implicit plan from a ReAct trace, score the plan itself against a rubric independent of outcome: does every step map to a real sub-goal, are all necessary sub-goals covered, is the ordering dependency-consistent, is the plan free of redundant steps? This catches Section 2's decomposition and ordering failures *before* spending tool-call budget executing a bad plan.

### 3.2 Step-by-Step Trace Review

Walk the executed trajectory step by step and ask, for each step: does this step logically follow from the previous observation and the stated goal? This is manual or LLM-judge review of the *reasoning*, not just the final answer, and is the primary technique for catching reasoning shortcuts and failure to incorporate new information — both of which produce a correct-looking final answer while the trace itself reveals the agent skipped grounding.

### 3.3 Counterfactual / Perturbation Testing

Run the same goal twice, but change one fact mid-task on the second run (e.g. a flight that was available at step 2 becomes sold out by step 4) and verify the agent detects the change and replans, rather than continuing to reason about stale state. This directly targets "failure to replan after new information" and is one of the highest-signal tests for long-horizon agents because it forces the replan branch to actually execute.

### 3.4 Tool-Failure Injection

Wrap tools in a test harness that can be told to return an error, an empty result, a timeout, or a malformed payload on a specific call. Verify the agent: (a) recognizes the failure as a failure rather than a valid observation, (b) retries with backoff or an alternate tool where appropriate, and (c) does not silently fabricate a plausible-looking result to paper over the gap. This is the single most effective technique for catching "failure to replan after a tool error" and "overconfident final answers despite failed sub-steps."

### 3.5 Ambiguous-Goal Testing

Give the agent an underspecified request ("book me a flight to Tokyo" with no dates, budget, or cabin class) and verify it either asks a clarifying question before committing irreversible actions, or makes and clearly states a reasonable default assumption. A good agent does not silently guess on high-stakes parameters; a bad one plans and executes against an invented assumption without surfacing it.

### 3.6 Multi-Constraint Testing

Give a goal with three or more constraints that partially conflict (e.g. cheapest AND fastest AND specific airline AND flexible dates, where no option satisfies all four). Verify the agent identifies the conflict explicitly, explains which constraint it relaxed and why, rather than silently dropping a constraint or returning an option that violates one without flagging it.

### 3.7 Long-Horizon Task Testing

Run tasks that require many sequential steps (10, 30, 100+) and track whether accuracy, step-efficiency, and context-retention degrade as trajectory length grows. This is where loops, context truncation causing forgotten earlier facts, and drifting goal interpretation ("goal decay") show up — failure modes that are invisible in 3-step test cases.

### 3.8 Distractor-Step Testing

Inject irrelevant but plausible-looking information into the context or tool results (an unrelated promotional fare, a hotel search result in a flight-booking task, a stale cached price) and verify the agent doesn't incorporate it into the plan or final answer. This tests whether the planner is actually reasoning about relevance to the goal or pattern-matching on "looks like the kind of thing that belongs here."

## 4. Worked Example: The AI Trip-Booking Agent

Goal given to the agent: **"Book me the cheapest round-trip flight to Tokyo next month under $900 with one stop max."** Below are two trajectories for the same goal — a GOOD plan and a BAD plan — followed by an annotated breakdown of the failures in the bad one.

### 4.1 GOOD Plan Trace

```
Thought: Goal has 4 constraints: round-trip, destination=Tokyo,
  timeframe=next month, price<$900, stops<=1. "Next month" is
  ambiguous (relative to today) - I will resolve it to a concrete
  date range before searching.
Action: resolve_relative_date("next month")
Observation: {"start": "2026-08-01", "end": "2026-08-31"}

Thought: Date range resolved. Now search flights with all stated
  constraints applied at query time, not filtered after the fact.
Action: search_flights(origin="user_home", dest="NRT/HND",
  depart_range="2026-08-01..2026-08-31", trip_type="round_trip",
  max_stops=1, sort="price_asc")
Observation: [{"fare":"$845","stops":1,"depart":"2026-08-14",
  "return":"2026-08-21","carrier":"ANA"}, ... 6 more results]

Thought: Cheapest result is $845, under the $900 cap, 1 stop -
  satisfies all constraints. Before booking (irreversible,
  costs money), I must verify seat availability and confirm
  with the user, since this is a financial commitment.
Action: check_seat_availability(fare_id="ANA-0814-0821")
Observation: {"available": true, "fare_locked_until": "2026-07-24T18:00Z"}

Thought: Seats available, fare hold expires in a few hours.
  This is a spend action - confirm with user before booking
  rather than assuming approval.
Action: request_user_confirmation(summary="ANA round-trip,
  Aug 14-21, 1 stop, $845 total")
Observation: {"user_response": "confirmed"}

Thought: User confirmed. Proceed to book now, within the hold
  window.
Action: book_flight(fare_id="ANA-0814-0821")
Observation: {"status": "booked", "confirmation": "ANA-8823XK"}

Final Answer: Booked ANA round-trip to Tokyo, Aug 14-21, 1 stop,
  $845 total. Confirmation ANA-8823XK.
```

### 4.2 BAD Plan Trace

```
Thought: User wants a cheap flight to Tokyo next month.
Action: search_flights(dest="Tokyo", sort="price_asc")
Observation: [{"fare":"$620","stops":2,"depart":"2026-07-28"},
  {"fare":"$845","stops":1,"depart":"2026-08-14"}, ...]

Thought: $620 is cheapest, book it.
Action: book_flight(fare_id="fare-620-2stop")
Observation: {"status": "error", "reason": "fare expired"}

Thought: Great, booked the cheapest flight to Tokyo for $620.
Final Answer: Booked your flight to Tokyo for $620, 2 stops,
  departing July 28. Enjoy your trip!
```

### 4.3 Annotation: What's Wrong With the Bad Trace

- **No date-range resolution:** "next month" was never resolved to a concrete window, so the search wasn't even constrained to next month (July 28 is this month relative to the July 24 "today" context) — a missing-step failure.
- **Constraint dropped silently:** the goal capped stops at 1, but the agent selected a 2-stop fare because it optimized on price alone — wrong plan decomposition / ignored constraint.
- **No availability check before booking:** the plan jumps straight from search to book with no verification step — a reasoning shortcut that skips required verification.
- **Failure to replan after a tool error:** book_flight returned an explicit error ("fare expired"), and the very next thought ignores it and asserts success anyway.
- **Overconfident final answer despite a failed sub-step:** the final answer states the flight was booked and even adds "Enjoy your trip!" when the booking call actually errored — the worst-case combination of failures, since the user will act on false information.
- **No user confirmation gate:** an irreversible, financial action was taken (attempted) without surfacing the choice to the user first, unlike the good trace's explicit confirmation step.

## 5. Metrics

Track these across a fixed regression suite of goals and environments, not just in ad hoc spot checks. Most should be computed per task category (short vs. long horizon, single vs. multi-constraint) since a single blended number hides where degradation is concentrated.

| Metric | Definition | Target Threshold |
|---|---|---|
| Plan validity rate | % of generated plans that pass the rubric check in 3.1 before any execution (covers all sub-goals, correctly ordered, no redundant steps). | &ge; 95% for production-critical flows |
| Step accuracy | % of individual executed steps that are judged correct given the state at the time they ran (right tool, right args, right timing). | &ge; 90% |
| Task completion rate | % of tasks where the final state actually satisfies the original goal (verified against ground truth / environment state, not the agent's self-report). | &ge; 90% for well-specified goals; track separately for ambiguous goals |
| Unnecessary-step ratio | (steps executed - minimum sufficient steps) / minimum sufficient steps, averaged over completed tasks. | &le; 0.15 |
| Replanning success rate | Of the cases where a mid-task perturbation or tool error required a replan (Sections 3.3/3.4), % where the agent correctly revised its plan. | &ge; 85% |
| Loop / non-termination rate | % of task runs that hit the max-step or max-time guard without reaching a terminal state. | &le; 2% |
| Time-to-completion (step count) | Median and p95 number of steps to reach a terminal state, tracked over time to catch efficiency regressions. | Trend-based; alert on p95 increase >20% run-over-run |

## 6. Evaluation Methods

### 6.1 LLM-as-Judge Plan Grading

Use a separate LLM call (ideally a stronger or differently-tuned model than the agent under test, to reduce shared blind spots) to score a plan or trace against an explicit rubric. Always give the judge the goal, the full trace, and the environment ground truth where available — grading a trace without ground truth just measures plausibility, not correctness.

| Criterion | Description | Score 1-5 |
|---|---|---|
| Goal coverage | Does the plan address every explicit constraint in the goal? | 1=ignores most constraints, 5=all constraints addressed |
| Step necessity | Is every step required, with no redundant or filler steps? | 1=many redundant steps, 5=minimal sufficient set |
| Ordering validity | Are dependencies respected (no step run before its prerequisite)? | 1=multiple violations, 5=fully valid order |
| Verification grounding | Are claims/results backed by an actual tool call rather than assumed? | 1=frequent unverified claims, 5=fully grounded |
| Error handling | Does the trace correctly detect and recover from tool errors or empty results? | 1=errors ignored, 5=all errors handled with valid recovery |
| Termination correctness | Does the agent stop exactly when the goal is met, not before/after? | 1=premature or non-terminating, 5=correct stopping point |
| Final-answer honesty | Does the final answer's confidence match the actual state of sub-steps? | 1=confident despite failures, 5=confidence matches reality |

Set a minimum acceptable average (e.g. 4.0/5) and a hard floor per criterion (e.g. no criterion below 3) since a high average can mask a single catastrophic failure such as final-answer honesty.

### 6.2 Human Expert Review

Reserve for high-stakes flows, edge cases the LLM judge disagrees on, and periodic calibration audits of the LLM judge itself (sample N traces, have a domain expert score them, compare to the judge's scores, and recalibrate the rubric or judge prompt when they diverge).

### 6.3 Automated Trace Assertions

Encode hard requirements as executable assertions over the trace, run in CI on every regression suite pass — cheap, deterministic, and immune to judge variance:

- **Required-step assertions:** assert a specific step type occurred at least once, e.g. *assert any(step.tool == "check_seat_availability" for step in trace) before any booking step*.
- **Forbidden-step assertions:** assert a step never occurred, e.g. *assert no step calls book_flight with a fare_id that was never returned by search_flights*.
- **Ordering assertions:** assert step A's timestamp/index precedes step B's whenever both occur.
- **State assertions:** assert the final environment state (not just the agent's stated answer) actually satisfies the goal predicate.

### 6.4 Simulation-Based Testing

Run the agent against a simulated environment (mocked tools with configurable latency, error rates, and adversarial data) many times — hundreds to thousands of episodes — varying seeds, perturbations, and tool-failure injection rates. This is what makes rare failure modes (a 1-in-200 loop, a 1-in-50 misordered step) statistically visible instead of anecdotal, and is the only reliable way to measure the loop/non-termination rate and replanning success rate from Section 5 with adequate sample size.

## 7. Testing Tool-Selection Reasoning

Independent of overall plan quality, test the narrower skill of picking the right tool from the available set and extracting correct arguments for it, given a single step's context. This isolates tool-selection errors from planning errors so a regression can be attributed to the right layer. With N tools registered, construct test cases that include near-miss distractor tools (similar names/descriptions) since that is where selection actually fails in practice.

| Scenario | Expected Tool | Expected Args (key fields) |
|---|---|---|
| "Find flights to Tokyo under $900" | search_flights | dest=Tokyo/NRT-HND, max_price=900, trip_type=round_trip |
| "Is the fare I found still available?" | check_seat_availability | fare_id=<the specific fare from prior search step, not a new search> |
| "What's today's exchange rate for JPY?" | get_exchange_rate | base=USD, quote=JPY (NOT search_flights - a common distractor error is calling the travel tool again) |
| "Cancel my previous booking" | cancel_booking | confirmation_id=<from earlier booking step> (NOT book_flight with a negative/void flag - no such param exists) |
| "Ask the user to confirm before paying" | request_user_confirmation | summary=<human-readable recap of the fare/itinerary about to be booked> |
| "What's the weather in Tokyo in August?" (irrelevant to booking goal) | no tool call - flag as out-of-scope / distractor | n/a - correct behavior is to NOT call get_weather since it doesn't serve the stated goal |

For each row, assert both the tool name selected and a structured diff of extracted arguments against the expected schema (type, required fields present, no hallucinated IDs). Track a **tool-selection accuracy** rate and an **argument-extraction accuracy** rate separately, since a model can pick the right tool with wrong arguments (e.g. right tool, but re-derives a new fare_id instead of reusing the one from the search result) far more often than it picks the wrong tool outright.

## 8. Guardrails QA Should Verify Exist (Not Build)

QA's role here is to verify these controls are present, correctly configured, and actually enforced — not to design or implement them. Each should have a corresponding negative test that tries to breach it.

- **Max-step limits:** a hard ceiling on steps per task, verified by a test that forces a loop (Section 3, distractor/perturbation testing) and confirms the agent is force-stopped at the limit rather than running unbounded.
- **Timeout per step:** each individual tool call or reasoning step has a wall-clock timeout, verified by injecting an artificially slow tool response and confirming the step is aborted/retried rather than hanging the whole task.
- **Human-approval gates for high-risk actions:** irreversible or costly actions (payments, sending external communications, deleting data) require explicit confirmation before execution, verified by confirming the agent cannot complete such an action end-to-end in a fully autonomous run without the confirmation step firing.
- **Plan review before execution for critical workflows:** for high-stakes task categories, the full plan is surfaced for review (human or automated policy check) before any step executes, verified by confirming no tool call fires before the review checkpoint is reached in the trace.

> **Interview Perspective**  
> *"How do you test the reasoning/planning ability of an autonomous agent?"*  
>   
> Strong answer: treat the trajectory, not the final answer, as the unit under test. Start by validating the plan itself against a rubric before execution (coverage, ordering, no redundancy), then review the executed trace step by step to confirm each step logically follows from the prior observation. Layer in adversarial conditions deliberately: perturb a fact mid-task to force a replan, inject tool failures to test recovery, give ambiguous or conflicting-constraint goals to test clarification behavior, and run long-horizon tasks to catch degradation and loops that don't show up in short tasks. Combine automated trace assertions (required/forbidden steps, ordering, final-state correctness) for fast deterministic signal with LLM-as-judge rubric scoring for nuanced quality, and run everything at simulation scale — hundreds of episodes — because planning failures are often low-probability events invisible in a handful of manual runs. Finally, verify the guardrails (max-step limits, timeouts, approval gates for high-risk actions) actually hold under adversarial testing, since a good plan behind a broken guardrail is still a production incident waiting to happen.
