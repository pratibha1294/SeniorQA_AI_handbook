# Part 8: LangGraph & Multi-Agent Testing Guide

*Testing graph-based orchestration and multi-agent collaboration*

---

## 1. LangGraph Fundamentals for QA

LangGraph models an agentic workflow as an explicit **state graph** rather than a linear prompt chain. Understanding its execution model is a prerequisite for testing it: you cannot design meaningful test cases for a graph you treat as a black box the same way you would a single-shot LLM call.

### 1.1 The core execution model

- **Nodes** — units of work. A node is typically a function or an agent invocation (an LLM call, a tool call, a deterministic transform) that reads the shared state and returns a partial state update.
- **Edges** — fixed transitions from one node to another. They define the default control flow when no decision is required.
- **Conditional edges** — a routing function inspects the current state and returns the name of the next node (or END). This is where branching business logic lives, and it is the single highest-risk surface for a QA engineer because it is imperative code, not a prompt, and it fails silently if the routing key is missing or malformed.
- **Shared state object** — a typed object (often a TypedDict or Pydantic model) threaded through every node. Nodes do not pass messages to each other directly; they read and write the same state object, which is what allows a supervisor, a worker, and a reviewer to see a consistent view of the workflow.
- **Checkpointing / persistence** — LangGraph can snapshot the state object after every super-step to a checkpointer (in-memory, SQLite, Postgres, Redis). This is what enables pause/resume, human-in-the-loop interrupts, and crash recovery.

### 1.2 Why this differs from a linear chain

| Dimension | Linear chain | LangGraph state graph |
|---|---|---|
| Control flow | Fixed sequence, hard-coded in code | Data-dependent, decided at runtime by conditional edges |
| State | Passed as a single accumulating prompt/context | Explicit typed object, independently addressable per field |
| Failure modes | One node fails, chain stops | Cycles, deadlocks, partial writes, unreachable branches possible |
| Recoverability | Usually re-run from scratch | Can resume from last checkpoint |
| Test surface | Test the sequence of prompts | Test node coverage, edge coverage, state transitions, timing |

> QA implication: a linear chain has one path to test. A LangGraph workflow has a combinatorial number of paths — your test plan must enumerate node coverage and edge coverage explicitly, the same discipline used for control-flow graph testing in classic software QA (cyclomatic complexity, branch coverage), applied to an LLM-orchestrated graph.

## 2. Multi-Agent Architecture Patterns and Their Testing Needs

LangGraph is frequently used as the substrate for multi-agent systems. The coordination pattern chosen determines which failure modes are likely and which tests matter most.

### 2.1 Supervisor / orchestrator-worker pattern

A supervisor node routes work to specialist worker agents (researcher, coder, retriever) and decides when the task is complete. Workers do not talk to each other directly.

- What goes wrong: supervisor mis-routes to the wrong worker; supervisor loops forever because it never recognizes a 'done' signal; supervisor loses track of which workers have already run and re-invokes one redundantly, inflating cost and latency.
- Test focus: routing-decision table coverage, termination-condition testing, idempotency of re-invoking a worker.

### 2.2 Peer-to-peer collaboration

Agents exchange messages or state updates directly and negotiate next steps without a central authority.

- What goes wrong: two peers each wait for the other to move first (deadlock); agents disagree on shared state and overwrite each other's updates; no agent has global context so the same sub-task gets redone by two agents independently.
- Test focus: concurrent-write conflict tests, mutual-wait/deadlock detection, message delivery guarantees.

### 2.3 Hierarchical teams

Teams of agents are themselves managed by a sub-supervisor, and sub-supervisors report to a top-level supervisor — a graph of graphs.

- What goes wrong: a failure inside a nested team is swallowed and the parent supervisor sees a false 'success'; state schema mismatches between the parent graph's state and a child graph's state; error propagation from a leaf agent never surfaces to the top level.
- Test focus: cross-boundary error propagation, state-schema compatibility between parent and child graphs, end-to-end status rollup correctness.

### 2.4 Sequential handoff pattern

A fixed pipeline of agents (planner then researcher then writer then reviewer) where each agent's output becomes the next agent's input, typically with a bounded revision loop.

- What goes wrong: the receiving agent gets a truncated or under-summarized version of the prior agent's work (handoff quality failure); a revision loop between two adjacent agents never converges; an intermediate agent silently drops fields the final agent depends on.
- Test focus: handoff-content completeness assertions, loop-termination bound tests, field-level state-diff auditing between consecutive nodes.

## 3. Graph Structural Testing

Before testing what the graph produces, verify the graph itself is well-formed and fully exercised — this is control-flow-graph testing applied to an agentic workflow.

### 3.1 Node coverage

Track which nodes have actually been entered across your test suite. LangGraph exposes the compiled graph's node list (**graph.get_graph().nodes**); instrument test runs to record every node name that fired, then diff against the full node list after the suite completes. A node with zero hits after a full regression run is either dead code or a routing bug that makes it unreachable.

### 3.2 Edge coverage and conditional branch coverage

Every conditional edge has N possible destinations. 100% edge coverage means each of those destinations has been taken by at least one test at least once — not just the happy-path branch. This is exactly branch coverage from classic unit testing, applied to the router function's return values.

| Router function | Possible returns | Covered by test |
|---|---|---|
| route_after_review | "approve" / "revise" / "escalate" | TC-04, TC-06, TC-09 |
| route_after_research | "enough_data" / "need_more_research" | TC-02, TC-03 |
| route_after_plan | "researcher" / "writer" / "abort" | TC-01, — (abort untested) |

> The 'abort' branch above has no covering test case — this is precisely the kind of gap that structural coverage analysis surfaces and that manual exploratory testing of a chat transcript typically misses, because abort paths rarely occur in casual usage.

### 3.3 Unreachable-node detection

Statically walk the compiled graph (nodes + edges + conditional edge maps) and compute reachability from the entry point. Any node not reachable from START is either leftover dead code from a refactor, or a node that a conditional edge's mapping dictionary forgot to route to — a common bug when a new branch is added to the router function but the corresponding entry is not added to the edge map passed to **add_conditional_edges**.

### 3.4 Testing conditional routing logic against a state table

The router function is ordinary Python and should be unit-tested directly, independent of the LLM, by constructing state dictionaries and asserting the returned next-node string.

```
def test_route_after_review():
    cases = [
        ({"review_verdict": "approved", "revision_count": 1}, "publish"),
        ({"review_verdict": "needs_revision", "revision_count": 1}, "writer"),
        ({"review_verdict": "needs_revision", "revision_count": 3}, "escalate_human"),
        ({"review_verdict": "rejected", "revision_count": 0}, "abort"),
    ]
    for state, expected in cases:
        assert route_after_review(state) == expected
```

## 4. State Management Testing

### 4.1 Shared-state consistency across nodes/agents

Because every node reads and writes the same state object, a bug in one agent's output schema silently corrupts what every downstream agent sees. Assert, after every node execution in a test, that: required keys are present, types match the declared schema, and no node has written to a key outside its declared 'owned fields' contract.

### 4.2 State mutation race conditions

LangGraph supports parallel branches (fan-out to multiple nodes in the same super-step). If two parallel nodes both write to the same state key without a defined reducer (**Annotated[list, add]**-style merge function), the last writer silently wins and the other agent's contribution is lost. Test this directly by running fan-out branches with artificially staggered latencies and asserting the merged state contains both agents' contributions, not just one.

### 4.3 Checkpoint / resume behavior

- Kill the process (or raise an injected exception) immediately after a checkpoint is written but before the next node completes; restart from the checkpoint and assert the graph resumes at the correct node with the correct state, not from START.
- Assert no side effect is double-executed on resume (e.g. a tool call that sends an email or writes to a database must not fire twice because of a naive resume-from-last-checkpoint that re-enters a node that had already run a non-idempotent action).
- Test resuming a checkpoint created by an older code version against the current graph definition — this is where node renames or removed nodes break resumption.

### 4.4 State schema evolution / versioning

Treat the shared state schema like an API contract. When a field is renamed, removed, or its type changes, checkpoints persisted under the old schema must either migrate cleanly or fail loudly at load time — never load silently with missing/defaulted fields that downstream agents then reason over incorrectly. Maintain a fixture of checkpoints saved under each historical schema version and replay them against the current graph as a regression suite.

## 5. Coordination Failure Modes

Multi-agent graphs introduce a class of bugs that single-agent testing never encounters: failures that only manifest from the interaction between agents.

| Failure mode | Description | How to test for it |
|---|---|---|
| Deadlock | Two agents each wait on a signal only the other produces; graph never reaches END. | Run with a hard wall-clock timeout; assert termination; inject a state where agent A's precondition depends on agent B's field that B never sets. |
| Infinite loop | A conditional edge routes back to an earlier node with no progress counter, so the same two nodes cycle forever. | Assert a monotonically increasing iteration/revision counter exists in state and is checked by every cyclic router; force the 'no progress' condition and assert the loop breaks by a max-iteration guard. |
| Starvation | In a fan-in/round-robin scheme, one agent's turn condition is never satisfied and it never executes. | Node coverage tracking (Section 3.1) over a long soak run; assert every agent node fires at least once per N workflow runs. |
| Message loss | An agent's output is dropped before the next agent reads it (e.g. a reducer overwrites instead of appending). | Field-level state diffing between consecutive checkpoints; assert every agent's declared output field is non-null after its node runs. |
| Conflicting concurrent writes | Two parallel nodes write different values to the same key with no reducer defined. | Fan-out race test from Section 4.2; assert a reducer is registered for every key writable by more than one node. |
| Context not properly handed off | Receiving agent gets a summary that omits information it needs, producing output that ignores earlier decisions. | Handoff quality testing — Section 7. |

## 6. Human-in-the-Loop Interrupt Testing

LangGraph's **interrupt()** mechanism pauses execution at a node, persists state via the checkpointer, and waits for external input before resuming. This is a critical control point for any workflow with real-world side effects (sending communications, executing trades, deploying code) and deserves its own dedicated test category.

### 6.1 Pause correctness

- Assert execution actually halts at the interrupt node — no downstream node fires before human input is supplied.
- Assert the persisted state at the point of interrupt contains everything a human reviewer needs to make a decision (the proposal, the reasoning trace, relevant tool outputs) — not just a bare flag.
- Assert the interrupt is idempotent: if the same workflow thread is polled multiple times while paused, it does not re-execute the interrupted node.

### 6.2 Resume correctness

- Resuming with an 'approve' input routes to the expected next node with the human's input merged into state correctly.
- Resuming with a 'reject' or 'edit' input routes to the correct alternate branch (e.g. back to the agent that proposed the action, with the human's edit applied to state).
- Resuming twice on an already-resumed thread is rejected or is a safe no-op, not a double-execution of the post-interrupt node.

### 6.3 Timeout and escalation

- If no human responds within the configured SLA, the workflow either times out into a safe default state (e.g. auto-reject a high-risk action) or escalates to a secondary approver — assert this explicitly rather than assuming the thread simply hangs forever.
- Assert a timed-out/escalated thread is observable — it must appear in whatever queue or dashboard operators use to find stuck approvals, not silently vanish.

## 7. Test Technique Catalog

### 7.1 Deterministic replay testing

Replace live LLM calls with fixed, scripted responses (mocked chat models or recorded cassettes) so the graph's control flow — routing, state merging, loop termination — can be tested in complete isolation from model non-determinism. This is the multi-agent equivalent of mocking a database in a unit test: you are testing your orchestration code, not the model.

```
from langchain_core.language_models.fake_chat_models import FakeListChatModel

fake_planner = FakeListChatModel(responses=['{"next": "researcher", "topic": "..."}'])
fake_reviewer = FakeListChatModel(responses=['{"verdict": "needs_revision"}',
                                              '{"verdict": "approved"}'])
# Inject fakes into the compiled graph's node closures, run graph.invoke(),
# assert on final state and on the exact node-visit sequence.
```

### 7.2 Chaos testing for multi-agent graphs

- Kill an agent mid-task: raise an exception inside a node after it has done partial work (e.g. called a tool but not yet written state) and assert the graph either retries cleanly or surfaces a clear failure state, with no half-written state left behind.
- Inject a slow tool: wrap a tool call with an artificial delay past the node/step timeout and assert the graph's timeout handling fires rather than hanging the whole thread.
- Inject a failing tool: force a tool call to raise or return malformed output and assert the calling agent's error-handling path (retry, fallback, escalate) actually engages.
- Inject conflicting instructions between agents: give the planner and the reviewer contradictory constraints in their system prompts / injected context and assert the workflow surfaces the conflict (e.g. via a clarification/escalation branch) instead of producing a silently inconsistent final artifact.

### 7.3 Long-running workflow soak testing

Run the graph continuously for an extended period (hours) with realistic task variety and monitor for: memory growth in the checkpointer store, gradual latency drift per node, revision-loop counts creeping upward over time (a leading indicator of model drift degrading agent quality), and checkpoint store size growth that could eventually breach storage or query-latency limits.

### 7.4 Handoff quality testing

For every producer-to-consumer edge, define what information the consumer needs and assert it is present and not degraded (truncated, over-compressed, or stale) in the state the consumer actually reads. This can be automated with an LLM-as-judge scoring rubric applied to the handoff payload (see the LLM-as-judge chapter of this Bible) in addition to deterministic field-presence assertions.

## 8. Worked Example: AI Research-Report Multi-Agent Team

A four-agent sequential-handoff pipeline with a bounded revision loop: Planner defines the report outline and research questions; Researcher gathers and synthesizes source material; Writer drafts the report; Reviewer critiques it and either approves or sends it back to the Writer for revision, capped at three revision cycles before escalating to a human.

```
                 START
                   |
                   v
             +-------------+
             |   Planner   |
             +-------------+
                   |
                   v
             +-------------+
             | Researcher  |<---------------------+
             +-------------+                       |
                   |                                |
        [need_more_research]------------------------+
                   |
              [enough_data]
                   |
                   v
             +-------------+
             |   Writer    |<-----------------+
             +-------------+                   |
                   |                            |
                   v                            |
             +-------------+                    |
             |  Reviewer   |                    |
             +-------------+                    |
                   |                            |
     +-------------+-------------+              |
     |             |             |               |
 [approved]  [needs_revision] [needs_revision     |
     |         (count<3)]      count>=3]          |
     |             |             |                |
     v             +-------------+                |
   END                            v                |
                          +----------------+        |
                          | Escalate Human |        |
                          +----------------+        |
                                                     |
                (needs_revision, count<3) routes ----+
                back to Writer with reviewer notes
```

Test case catalog for this workflow — covering routing branches, loop-termination guarantees, and handoff quality between each pair of agents:

| ID | Test case | Category | Expected result |
|---|---|---|---|
| TC-01 | Planner produces outline; route to Researcher | Routing | route_after_plan returns 'researcher' |
| TC-02 | Researcher signals insufficient sources | Routing | route_after_research returns 'researcher' (self-loop), iteration counter +1 |
| TC-03 | Researcher signals sufficient sources | Routing | route_after_research returns 'writer' |
| TC-04 | Reviewer approves on first pass | Routing / termination | route_after_review returns 'publish'; graph reaches END |
| TC-05 | Reviewer requests revision, revision_count=1 | Routing | route_after_review returns 'writer'; revision_count incremented in state |
| TC-06 | Reviewer requests revision 3 times in a row | Loop termination | On 3rd needs_revision, route_after_review returns 'escalate_human', not 'writer' |
| TC-07 | Researcher never sets enough_data flag (malformed output) | Loop termination | Max-iteration guard forces exit to Writer with partial data after N attempts, not an infinite self-loop |
| TC-08 | Writer receives Researcher output | Handoff quality | State passed to Writer includes all cited sources and the original research questions from Planner, not just a summary paragraph |
| TC-09 | Writer receives Reviewer's revision notes on 2nd pass | Handoff quality | Writer's prompt context includes the specific reviewer critique field, verified by asserting the field is non-empty and referenced in the diff of the revised draft |
| TC-10 | Escalate-human node reached | Handoff quality / HITL | Escalation payload includes full draft, reviewer notes across all cycles, and revision_count; thread pauses and is discoverable in the pending-approval queue |

## 9. Metrics Specific to Multi-Agent Systems

| Metric | Definition | Why it matters |
|---|---|---|
| Task success rate | % of workflow runs that reach a valid END state matching acceptance criteria | The top-line correctness signal; must be tracked separately from per-agent output quality |
| Average handoff count | Mean number of agent-to-agent transitions per completed run | A sudden increase signals rising revision-loop frequency or routing instability before it shows up as an outright failure |
| Loop / non-termination rate | % of runs that hit a max-iteration guard or timeout instead of a natural approval/exit | Directly measures coordination-logic health; should be near zero and alerted on |
| Per-agent contribution accuracy | Quality score of each individual agent's output in isolation (e.g. researcher citation accuracy, writer factual grounding) | Isolates whether a failure is an individual-agent quality issue or an orchestration issue |
| End-to-end latency | Wall-clock time from START to END across the full graph, broken down per node | User-facing SLA metric; per-node breakdown localizes regressions to a specific agent or tool call |
| Cost per completed workflow | Total LLM token spend + tool-call cost per successful run, including cost consumed by aborted/escalated/looped runs | Revision loops and retries multiply cost silently; this metric catches cost regressions that pure success-rate tracking misses |

## 10. Tooling

- **LangSmith trace debugging** — every node execution, state delta, and LLM call inside a LangGraph run can be captured as a trace tree in LangSmith. For QA, this is the primary tool for root-causing a failed run after the fact: filter traces by run status, inspect the exact state object at the point a wrong routing decision was made, and diff two traces (a passing and a failing run of the same input) to isolate where behavior diverged.
- **LangGraph Studio** — a visual graph inspector that renders the compiled graph structure and lets you step through a run node by node, inspecting state at each step. Useful for manually validating node/edge coverage claims and for exploratory testing of conditional routing before automating it.
- **Custom graph-assertion test harnesses** — thin wrappers around graph.invoke()/ graph.stream() that capture the full sequence of node names visited and the state after each, exposing helpers like assert_node_visited(name), assert_edge_taken(src, dst), and assert_no_node_visited_twice(name) so structural assertions read as plain test code rather than manual trace inspection.
- **pytest with mocked LLM nodes** — the backbone of deterministic replay testing (Section 7.1): fixtures that swap real chat models for FakeListChatModel or a recorded-response cassette, parametrized over the state tables from Section 3.4, run in CI on every change to routing logic or state schema.

> **Interview Perspective — "How do you test a multi-agent LangGraph workflow for correctness and stability?"**  
>   
> Structure the answer in layers, from static to dynamic: first, validate the graph's structure itself — every node reachable, every conditional edge's full branch set covered by a state-table test, no orphaned nodes. Second, unit-test routing functions directly against state dictionaries, independent of any LLM, so control-flow bugs are caught without model variability in the loop. Third, run deterministic replay tests with mocked LLM responses to validate state propagation, reducer correctness on parallel writes, and loop-termination guards under both normal and adversarial (malformed-output) conditions. Fourth, layer in chaos testing — kill an agent mid-task, inject a slow or failing tool, inject conflicting instructions between agents — and assert the graph fails safely rather than hanging or silently corrupting state. Fifth, specifically test the human-in-the-loop interrupt path: pause, resume with approve/reject/edit, and timeout/escalation, since this is the control point with real-world consequences. Finally, track multi-agent-specific production metrics — task success rate, loop/non-termination rate, average handoff count, and cost per completed workflow — because many coordination failures only become visible statistically across many runs, not from inspecting any single trace. The consistent theme is treating the graph as a piece of distributed-systems software with an LLM inside some of its nodes, and applying the corresponding rigor: coverage, state-consistency, concurrency, and failure-injection testing, on top of whatever output-quality evaluation you already do for the agents individually.
