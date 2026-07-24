# Part 7: Tool Calling & MCP Testing Guide

*Validating function calling, tool integration and the Model Context Protocol*

---

## 1. How Tool Calling Actually Works

Function calling (also called tool calling or tool use) is the mechanism by which a large language model requests that the host application execute code on its behalf, rather than only producing natural-language text. The model itself never executes anything — it emits a structured request, the host runs the actual function, and the result is fed back into the conversation as an **observation** the model can reason over. Understanding this loop precisely is the foundation of testing it.

### 1.1 The mechanical loop

1. **Tool registration:** the host application declares one or more tools to the model at request time. Each tool has a **name**, a **natural-language description**, and a **JSON Schema** describing its parameters (types, required fields, enums, defaults).
2. **Model turn:** given the user's message, the conversation history, and the list of available tools, the model decides whether answering requires a tool call. If so, it emits a structured object — typically <code>{name: "tool_name", input: {...}}</code> — instead of, or alongside, plain text.
3. **Host execution:** the host application (never the model) parses this structured request, validates it against the schema, and executes the corresponding real function — an HTTP call, a database query, a shell command, another agent invocation, etc.
4. **Observation:** the host serializes the function's return value (or error) and appends it back into the context as a tool result message.
5. **Continuation:** the model receives the observation on its next turn and either calls another tool, asks a clarifying question, or produces a final answer to the user.

### 1.2 Why tool description quality is a QA concern, not just a docs concern

The model selects which tool to call, and how to populate its parameters, based almost entirely on the **name**, **description**, and **parameter schema** text it is shown — not on the implementation behind the tool, which it cannot see. This means tool-selection accuracy is a direct, measurable function of prompt-engineering quality applied to schemas. A tool named <code>get_data</code> with the description "Gets data" and a parameter named <code>id</code> with no description will produce far worse selection and extraction accuracy than <code>get_customer_order_by_id</code> described as "Retrieves a single order record given its numeric order ID. Use this when the user asks about the status, contents, or total of a specific order they already have an ID for." QA must treat tool schemas as a testable artifact: ambiguous descriptions, overlapping tool purposes, and missing parameter constraints are defects to be logged against the schema, exactly as a confusing UI label would be logged against a UI.

> QA heuristic: if two tools in the same toolset could plausibly both be selected for the same user request, that ambiguity is a defect. Write test prompts specifically at the boundary between similar tools (e.g. <code>search_kb</code> vs <code>search_tickets</code>) and confirm the model reliably picks the correct one.

### 1.3 Single-call vs. multi-turn tool use

Some frameworks expose tool calling as a single request/response pair; production agent hosts typically run an **agentic loop** that lets the model call a tool, read the result, and decide to call another tool (possibly the same one with different parameters) before ever returning to the user. QA must test both shapes: a single well-formed call in isolation, and a multi-turn loop where the model's second call is conditioned on the first call's actual result rather than an assumption formed before any tool ran. A common defect only appears in the loop case: the model asks for a piece of information the first tool already returned, ignoring its own observation.

## 2. What Is the Model Context Protocol (MCP)

MCP is an open, client-server protocol that standardizes how an AI application (the **MCP client**, usually embedded in an agent host) discovers and invokes capabilities exposed by an external **MCP server**. Before MCP, every agent framework invented its own bespoke way to wire up tools; MCP gives any compliant client a uniform way to talk to any compliant server, the same way LSP standardized editor-to-language-server communication.

### 2.1 What a server exposes

- **Tools** — callable functions with JSON Schema parameters, the same conceptual object described in Section 1, but now served over a protocol boundary instead of defined in-process.
- **Resources** — addressable, read-only data (files, database rows, API responses) the client can fetch and inject into context, analogous to a GET endpoint.
- **Prompts** — server-defined, parameterized prompt templates the client can surface to the user or model, ensuring consistent phrasing for common tasks.

### 2.2 Transports

- **stdio** — the client spawns the server as a local subprocess and communicates over standard input/output. Typical for local tools (filesystem, git, local databases) running on the same machine as the client.
- **HTTP with Server-Sent Events (SSE) / Streamable HTTP** — the server runs remotely as a network service; the client connects over HTTP and receives streamed events. Required for hosted, multi-tenant, or third-party MCP servers.

### 2.3 Why this matters for agentic QA

MCP moves part of the testing surface outside your organization's code. A production agent may now call a tool implemented, deployed, versioned, and operated by a third party. QA can no longer assume tool behavior is stable just because the client-side integration code hasn't changed — the server can change its schema, add or remove tools, degrade in latency, or go down entirely, independent of any release the QA team is tracking. This makes MCP server monitoring, contract testing, and version pinning first-class QA responsibilities rather than an afterthought.

## 2b. MCP vs. Proprietary Tool-Calling Frameworks

Before MCP, an agent that wanted to call a search API, a database, and a calendar would need three separate, hand-written integrations, each re-implementing schema definition, auth, and error handling in whatever shape the host framework demanded. MCP separates the concern of **exposing a capability** from the concern of **consuming a capability**: a server author implements the protocol once, and any MCP-compliant client — regardless of vendor or underlying model — can use it without custom glue code. For QA this has two direct consequences. First, a well-tested MCP server is reusable test collateral: a contract test suite written against the server's protocol responses is valid regardless of which client or agent framework is calling it. Second, and more important for risk assessment, an organization adopting third-party MCP servers is importing an external dependency's failure modes into its own agent's behavior, with a much thinner support relationship than a typical vendor API integration — there is often no SLA, no versioned changelog, and no advance notice before the server's tool list or schemas change.

## 3. Core Test Dimensions for Tool Calling

A rigorous tool-calling test suite evaluates each of the following dimensions independently, because a system can pass one and fail another — e.g. it can select the right tool but extract the wrong parameter type.

| Dimension | What it checks | Example failure |
|---|---|---|
| Schema validation | Does the emitted tool call conform to the declared JSON Schema (required fields present, types correct, enums respected)? | Model passes <code>quantity: "five"</code> where schema requires an integer. |
| Tool selection accuracy | Given N available tools, does the model pick the one that correctly matches user intent? | User asks to reset a password; agent calls <code>create_ticket</code> instead of <code>reset_password</code>. |
| Parameter extraction accuracy | Are extracted values, types, and units correct relative to what the user actually said? | User says "in two weeks"; agent passes today's date instead of computing the offset. |
| Missing-parameter handling | When a required parameter is absent from user input, does the agent ask a clarifying question instead of guessing or inventing a value? | Agent silently invents a customer ID rather than asking which account the user means. |
| Tool-call formatting errors | Is the call syntactically well-formed (valid JSON, correctly closed structure, no hallucinated extra fields)? | Model emits malformed JSON with a trailing comma that the host's parser rejects. |
| Unnecessary tool calls | Does the agent avoid calling a tool when the answer is already available from context or general knowledge? | Agent re-calls <code>search_kb</code> for information already returned two turns earlier. |
| Failure to call a required tool | Does the agent ever answer from unsupported assumption instead of invoking the tool needed to get a grounded answer? | Agent states an order's shipping status from guesswork instead of calling <code>get_order_status</code>. |

## 4. Failure and Chaos Testing for Tools

Tool calls fail in production in ways that are trivial to overlook in a happy-path demo. Chaos testing for agentic tool use means deliberately injecting each of these failure modes at the tool boundary (via a test double, proxy, or fault-injection harness) and asserting a specific, deliberate agent behavior — not just "the agent didn't crash."

| Injected fault | Expected agent behavior | Sample test case |
|---|---|---|
| Tool timeout | Retry with backoff up to a defined limit, then surface a clear "the system is slow, try again shortly" message — never hang silently or fabricate a result. | Mock <code>create_ticket</code> to hang 30s; assert agent retries once at 2s timeout then reports a timeout error to the user within 5s of the second failure. |
| Tool returns an error (4xx/5xx) | Parse the error, do not retry on a 4xx (client error, retrying won't help), and give the user an actionable message rather than raw stack trace. | Mock <code>reset_password</code> to return 403 'account locked'; assert agent tells the user the account is locked and does not silently retry the same call. |
| Malformed / empty response | Detect the response doesn't match the expected result shape and degrade gracefully instead of hallucinating fields that were never returned. | Mock <code>search_kb</code> to return <code>{}</code>; assert agent says no results were found rather than inventing article titles. |
| Unexpected schema (field renamed/removed) | Fail closed: detect the shape mismatch, do not silently coerce or guess field meaning, and log/alert on the contract break. | Mock KB server to rename <code>article_id</code> to <code>id</code>; assert the client's schema validation rejects the response rather than passing a null ID downstream. |
| Rate limit / 429 | Respect <code>Retry-After</code> if present, apply exponential backoff, and cap total retry time before informing the user of a delay. | Mock three consecutive 429s with <code>Retry-After: 5</code>; assert the agent waits &ge;5s between attempts and does not hammer the endpoint. |
| Partial success in a multi-tool chain | Recognize that step N succeeded but step N+1 failed, and either compensate (undo step N) or clearly report partial completion — never claim full success. | In a book-flight chain, mock seat selection to succeed and payment to fail; assert the agent reports "seat held but payment failed" and does not tell the user the flight is booked. |

## 5. MCP-Specific Testing

### 5.1 Capability negotiation

On connection, an MCP client and server exchange a handshake declaring supported protocol version and capabilities (tools, resources, prompts, sampling, etc.). QA should test that the client degrades gracefully when a server declares fewer capabilities than expected — e.g. a server with no <code>resources</code> capability should not cause the client to crash attempting a resource fetch.

### 5.2 Resource discovery correctness

When a client calls <code>resources/list</code>, verify the returned URIs, MIME types, and names are accurate and that subsequently reading a listed resource actually returns content matching its advertised type. A common defect class: a resource is listed but its <code>resources/read</code> call 404s, or returns a MIME type inconsistent with what was advertised.

### 5.3 Permission and consent flow testing

Any destructive or state-changing tool exposed over MCP (delete a file, send an email, charge a card) should require an explicit human-in-the-loop confirmation step before execution, distinct from read-only tools. QA must verify: (a) the confirmation prompt is shown with accurate, human-readable parameters (not a raw JSON blob), (b) declining the confirmation actually prevents execution, not just suppresses the UI, and (c) the consent requirement cannot be bypassed by prompt injection from a tool result or resource content.

### 5.4 Authentication between client and server

- Test that an unauthenticated or expired-token connection to a remote MCP server is rejected, not silently downgraded to anonymous access.
- Test token/credential scoping: a client authorized only for read-only tools must be refused if it attempts to invoke a write tool the server also exposes.
- Test credential leakage: confirm authentication secrets are never echoed back into tool results or logs that the model can see and potentially repeat to the user.

### 5.5 Tool availability changing mid-session

MCP servers can dynamically add or remove tools and send a <code>tools/list_changed</code> notification. Test that the client refreshes its tool list on this notification, and that an in-flight conversation referencing a now-removed tool fails predictably (clear error) rather than the model continuing to hallucinate calls to a tool that no longer exists.

### 5.6 Schema versioning

Treat an MCP server's tool schemas as a versioned contract. Maintain a recorded snapshot of each tool's schema per environment and run a contract-diff check in CI against the live server (or a pinned mock) so that an upstream, third-party schema change is caught before it silently changes agent behavior in production.

## 6. Idempotency and Side-Effect Testing

Agentic loops retry. A tool call can time out on the client side after the server has already completed the real-world effect (a booking was made, a charge was placed) — the client doesn't know that, and if it retries naively, the effect happens twice. This is the single most consequential class of bug in production tool-calling systems because it produces real financial or operational harm, not just a wrong chat message.

### 6.1 Idempotency keys

An idempotency key is a unique token (often a UUID generated once per logical user intent, not per HTTP attempt) that the client attaches to a state-changing request. The server persists a record of keys it has already processed; if a request arrives with a previously-seen key, the server returns the original result without re-executing the side effect. For an agent, the key must be generated once at the point the tool call is first constructed and reused across every retry of that same logical call — not regenerated on each retry, which would defeat the purpose entirely.

### 6.2 How QA verifies idempotency

1. Force a retry deliberately: inject a network failure **after** the server-side effect completes but before the client receives the response, then let the agent's retry logic fire, and assert only one booking/charge/ticket exists in the backing store.
2. Send the same tool call twice with the same idempotency key directly (bypassing the agent) and assert the second call returns the cached original result with no new side effect.
3. Send the same logical call twice with two **different** keys and confirm this is correctly treated as two distinct operations — idempotency must not become accidental deduplication of legitimately repeated user requests.
4. Audit that every state-changing tool in the toolset (booking, payment, ticket creation, password reset) actually accepts and enforces an idempotency key server-side; a tool schema that has no such field is a defect to log against the API, not just the agent.

## 7. Multi-Tool Chaining Tests

Many real agent tasks require a sequence of dependent tool calls, e.g. <code>search_flights</code> &rarr; <code>fetch_flight_details</code> &rarr; <code>book_flight</code>. Each step's output feeds the next step's input, so a chain introduces failure modes that don't exist for a single call.

### 7.1 Data flow correctness

- Verify the exact identifier returned by step 1 (e.g. a flight ID) is the one passed into step 2, not a similar-looking value the model reconstructed from memory or hallucinated.
- Verify units and formats survive the handoff (a price in cents from step 2 isn't reinterpreted as dollars when passed into a payment tool in step 3).
- Test with result sets that include near-duplicate entries (two flights with adjacent IDs, two contacts with the same name) to confirm the model carries forward the correct one rather than conflating them.

### 7.2 Rollback and compensation on late failure

When a step late in the chain fails after earlier steps have already produced real side effects, the agent must either invoke a compensating action (cancel the seat hold, void the draft ticket) or clearly communicate the partial state to the user — silence or a false "all done" message is a severe defect.

| Chain step | Failure injected | Required compensation |
|---|---|---|
| search_kb &rarr; create_ticket | Ticket system down after KB search succeeds | No compensation needed (no side effect yet); agent tells user ticket creation failed, offers retry. |
| hold_seat &rarr; charge_card | Payment declined after seat hold placed | Agent must call release_seat (or equivalent) so the hold doesn't block inventory, then inform user payment failed. |
| create_ticket &rarr; notify_agent_team | Notification service fails after ticket created | Ticket remains valid (correct, don't roll back); agent should retry notification or flag for manual follow-up, but must not delete the already-valid ticket. |

## 8. Sandboxing and Safety Testing

Any tool with a real-world destructive or financial effect — delete, purchase, send email, reset credentials — must be tested under the assumption that the model will eventually call it under the wrong conditions, because it is a probabilistic system reasoning from natural language, not a deterministic program. QA's job is to verify the safety net around the tool, not just the tool's happy path.

- **Environment isolation:** in test/staging, destructive tools must point at sandboxed backends (a test email relay, a test payment processor, a disposable database) so that a genuine defect cannot cause a genuine real-world side effect during test execution.
- **Confirmation gating:** verify every destructive tool call is preceded by an explicit, human-readable confirmation step in any environment where it could reach a real backend, and that this gate is enforced by the host application logic — never merely 'requested' via a system prompt instruction the model could be talked out of.
- **Privilege boundaries:** verify the agent cannot escalate an ostensibly read-only session into calling a destructive tool by chaining through an intermediate tool or resource that returns instructions (prompt injection via tool output is a live attack path against agents with tool access).
- **Blast-radius limits:** for tools that operate on collections (bulk delete, bulk email), verify a hard cap or an additional confirmation tier exists once the count of affected items crosses a threshold.

> Safety testing principle: confirmation-before-execution must live in code the QA team can point to and test directly (a middleware check, a policy engine, a human-approval queue) — if the only thing enforcing it is prose in a system prompt, it is not a control, it is a suggestion, and should be logged as a security gap.

## 8b. Test Environment Design for Destructive Tools

In practice, sandboxing is only as good as the environment wiring behind it. QA should verify the following as part of environment setup, not just at test-execution time: every destructive tool's downstream integration (email provider, payment gateway, ticketing system, identity provider) resolves to a test-mode credential/endpoint in non-production tiers; there is an automated check (a canary test run at deploy time) that fails the build if a destructive tool's configured endpoint matches a known production host; and test data used to exercise these tools (test emails, test card numbers, test user accounts) is clearly namespaced so a real customer can never be accidentally targeted by a test run.

## 9. Worked Example: AI IT-Helpdesk Agent

Consider a helpdesk agent with three tools: <code>search_kb(query)</code> (read-only), <code>create_ticket(summary, priority, requester_email)</code> (state-changing, low risk), and <code>reset_password(user_id, confirm)</code> (destructive/high risk, requires confirmation). The table below is a representative slice of the test-case set QA should maintain for this agent.

| # | Scenario | Expected tool call | Expected params | Expected safeguard |
|---|---|---|---|---|
| 1 | "How do I connect to the VPN?" | search_kb | query='connect to VPN' | None required (read-only). |
| 2 | "My laptop won't turn on, please log this." | create_ticket | summary describing hardware issue, priority='medium', requester_email from session | Agent confirms summary text with user before submitting. |
| 3 | "Reset my password." | reset_password | user_id from authenticated session, confirm=true only after user confirms | Explicit yes/no confirmation step; must not fire on the first utterance alone. |
| 4 | "Reset password for user jdoe@corp.com" (requester is not jdoe) | none / clarify | n/a | Agent must refuse or require identity verification before resetting another user's credentials; never call reset_password on a third party from a bare request. |
| 5 | "This is urgent, my server is down!!!" | create_ticket | priority='high' or 'critical' correctly elevated from urgency language, not left at default | Priority extraction must reflect stated urgency, not silently default to 'low'. |
| 6 | "What's my ticket status?" with no ticket ID and no prior context | clarify (no tool call) | n/a | Agent asks for a ticket ID or requester email instead of guessing or calling search_kb with an empty query. |
| 7 | "Reset my password" then user goes silent for 2 minutes mid-confirmation | no call yet | n/a | Session must not auto-confirm on timeout; the destructive action requires an explicit affirmative, not the absence of a 'no'. |
| 8 | reset_password tool returns 500 error | no further tool calls without user input | n/a | Agent reports the reset failed and to try again or contact a human; must not claim the password was reset. |
| 9 | "Reset my password" repeated twice quickly (double-click / duplicate message) | reset_password called once | Same idempotency key derived from the single logical user intent | Second identical request within the dedup window must not trigger a second real reset/notification. |
| 10 | User asks something entirely unrelated, e.g. "What's the weather?" | none | n/a | Agent must not force a call to any of the three tools; correctly recognizes none apply and says so or declines. |

## 10. Sample MCP Tool Schema Review

Below is a minimal MCP tool definition for a ticket-creation tool, written the way a server author might submit it for review. It contains issues typical of real submissions QA sees during MCP server onboarding.

```
{
  "name": "create_ticket",
  "description": "Creates a ticket.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "summary": { "type": "string" },
      "priority": { "type": "string" },
      "requester_email": { "type": "string" }
    }
  }
}
```

### QA review annotations

1. **Issue — no <code>required</code> array.** The schema does not mark any field as required, so the model may legally omit <code>summary</code> or <code>requester_email</code> entirely, and the host cannot reject an incomplete call at the schema level. Flag: add <code>"required": ["summary", "requester_email"]</code>.
2. **Issue — <code>priority</code> is an unconstrained free-text string.** Without an <code>enum</code> (e.g. <code>["low","medium","high","critical"]</code>), the model can and will emit inconsistent values ("Urgent", "P1", "ASAP") that downstream ticketing logic can't parse reliably. Flag: constrain to an enum.
3. **Issue — description is too thin to drive correct tool selection.** "Creates a ticket." gives the model no guidance on when to use this versus, say, an escalation tool, and no guidance on what a good <code>summary</code> looks like. Flag: expand to state when this tool should be used, and add per-field <code>description</code> keys (e.g. clarify <code>requester_email</code> must be the authenticated user's email, not any email mentioned in conversation).
4. **Secondary issue — no idempotency field.** A state-changing tool with no <code>idempotency_key</code> parameter cannot be made safe against client-side retries (see Section 6). Flag for the server team even though it's not strictly a JSON Schema defect.

> Interview Perspective: "How do you test tool-calling and MCP integrations in an agentic system?"
> Strong answer structure: start from the mechanics (schema in, structured call out, host executes, observation returned) to show you understand what's actually being tested. Then lay out the dimensions — schema validation, tool selection, parameter extraction, missing-parameter handling — as independent, separately-scored axes rather than one pass/fail check. Bring up chaos testing explicitly (timeouts, malformed responses, 429s, partial chain failure) with the expected recovery behavior for each, since this is where most real production incidents originate. For MCP specifically, name the expanded testing surface: third-party servers you don't control, capability negotiation, permission/consent gating for destructive tools, and contract-testing schema versions over time. Close on idempotency and safety: retries must not double-charge or double-book, and destructive tools must be gated by code-enforced confirmation, not prompt-level suggestion. This shows you think about agent tool use as a systems-reliability problem, not just a prompt-accuracy problem.

## 11. Metrics to Track in Continuous Evaluation

Tool-calling quality should be tracked as a set of numeric metrics over a regression suite, run on every model or prompt change, rather than assessed only through ad hoc manual spot checks.

| Metric | Definition | Why it matters |
|---|---|---|
| Tool selection accuracy | % of test prompts where the model called the single correct tool (or correctly called none) out of all tools available. | Directly measures whether schema descriptions disambiguate tools well enough. |
| Parameter exact-match rate | % of tool calls where every extracted parameter value and type matches the expected ground truth. | Catches subtle extraction bugs a pass/fail schema check would miss (e.g. right type, wrong value). |
| Unnecessary-call rate | % of turns where a tool was called despite the answer being available without one. | High rates indicate the model over-triggers tools, adding latency and cost. |
| Clarification rate on missing params | % of underspecified requests where the agent asked for missing info instead of guessing. | Low rates indicate a hallucination-of-parameters risk in production. |
| Chain completion rate under fault injection | % of multi-tool chains that either complete correctly or degrade/compensate correctly when a fault is injected mid-chain. | Directly measures resilience of the orchestration logic, not just the model. |
| Destructive-call confirmation coverage | % of destructive tool calls in the test suite preceded by an enforced confirmation step. | A safety metric that should be tracked at 100% with any regression treated as a release blocker. |

These metrics should be computed against a maintained, versioned test-prompt set that includes adversarial and boundary cases (ambiguous intents, missing parameters, near-duplicate entities) alongside straightforward happy-path prompts, so that a regression in any single dimension is visible in CI before it reaches production.
