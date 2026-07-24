# Part 12: AI Performance & Scalability Testing Guide

*Load, stress and scalability validation for LLM-backed systems*

---

## 1. Why LLM-Backed Systems Break Classic Load Testing Assumptions

Traditional web-app performance testing assumes fairly uniform request costs: a request hits an endpoint, does bounded CPU/DB work, and returns in tens or low hundreds of milliseconds. Agentic AI systems violate almost every one of those assumptions, and a QA lead who ports over a classic load-testing playbook unchanged will produce misleading pass/fail signals. The differences that matter most:

- **Highly variable per-request latency.** A single LLM call's latency is dominated by output token count, not just input size or server load. A 50-token answer and a 2,000-token answer to the same endpoint can differ by 10-20x in wall-clock time, so p50/p95 must be read alongside token-count distributions, never in isolation.
- **Token-based cost and throughput, not request counts.** Capacity planning for a classic API is "requests/sec the server can sustain." For an LLM-backed system it is "tokens/sec the provider or GPU fleet can generate," and that number is shared across every concurrent user. Two users each requesting 4,000-token responses can saturate a shared token budget that ten users requesting 100-token responses would barely touch.
- **Model-provider rate limits.** Most teams call a hosted model (OpenAI, Anthropic, Bedrock, Vertex) that enforces requests-per-minute (RPM) and tokens-per-minute (TPM) caps per API key/org. Under load these limits, not your own infrastructure, are frequently the true bottleneck - and they fail with 429s that classic load tests don't model.
- **Streaming responses.** Most production agent UIs stream tokens (SSE/WebSocket) rather than waiting for a full response. Performance testing must capture time-to-first-token and inter-token gaps separately from total completion time, and must verify that connection-level load (open streaming connections held for the duration of generation) doesn't exhaust server file descriptors or load-balancer connection tables.
- **GPU-bound inference vs CPU-bound APIs.** Classic APIs scale by adding CPU cores or stateless replicas cheaply. LLM inference is GPU-bound, GPUs are expensive and slow to provision, and batch scheduling on the inference server (continuous batching, KV-cache memory limits) means throughput does not scale linearly with concurrent requests the way a stateless REST API does.
- **Multi-step agentic fan-out.** A single user request to an agent ("cancel my order and email me a confirmation") can trigger a planning LLM call, several tool calls (order lookup, cancellation API, email service), a retrieval call to a vector DB, and a final summarization LLM call. One logical user request might be five to fifteen backend calls deep, each with its own latency and failure mode, and the end-to-end latency is the sum (or worse, serial chain) of all of them.

> QA takeaway: for agentic systems, "load" has two independent dimensions - concurrent sessions and tokens generated per session - and a test plan that only varies one of them will miss real production failure modes.

## 2. Test Types and What Each One Catches

### 2.1 Load testing - expected concurrent volume

Runs the system at the concurrency and request mix expected in normal production operation (e.g. average and peak-hour session counts from analytics). Validates that SLOs (TTFT, p95 latency, error rate) hold at the volume the business actually expects tomorrow, not at some abstract maximum.

### 2.2 Stress testing - finding the breaking point

Increases concurrency or request rate past expected levels until something gives way - provider 429s, orchestrator queue overflow, GPU OOM on the inference server, DB connection pool exhaustion. The goal is not to pass but to find the failure mode and confirm it degrades safely (clear errors, shed load) rather than catastrophically (crashes, corrupted session state, silent data loss).

### 2.3 Spike testing - sudden burst

Simulates a step-function jump in traffic (e.g. a feature goes viral on social media, a marketing email triggers a 20x surge in five minutes). This exercises autoscaling reaction time, queueing behavior, and whether rate-limit backoff logic behaves correctly when many clients hit the same provider ceiling simultaneously - a different failure surface than the same peak reached gradually under ramped load testing.

### 2.4 Soak / endurance testing - leaks and accumulation over hours

Runs a moderate, sustained load for many hours (8-72h is typical). Agentic systems accumulate state that classic web apps mostly don't: growing conversation context per long-lived session, in-memory session caches, vector-store connection pools, and orchestrator state machines that track in-flight multi-step plans. Soak tests catch memory growth from unbounded context history, leaked DB/HTTP connections in tool-call clients, and slow context-window creep that inflates latency and cost hour over hour even though request rate is constant.

### 2.5 Concurrency testing - shared tool/DB contention

Targets correctness and latency when many simultaneous multi-step agent sessions share the same downstream resources: a shared vector DB index, a shared rate-limited third-party tool API, a shared Redis session store, or a shared orchestrator work queue. This test type catches lock contention, connection-pool starvation, and race conditions in session/state management that pure load testing (which may test only one session type at a time) can miss entirely.

## 3. Key Performance Metrics for Agentic AI Systems

Agentic performance testing needs a metric set layered on top of classic APM metrics. The table below defines each metric and gives an example target - real targets must come from your own SLA and UX research, but these anchor a first draft.

| Metric | Definition | Example Target |
|---|---|---|
| Time-to-first-token (TTFT) | Latency from request submission to the first streamed token reaching the client. | < 800 ms p95 |
| Tokens/sec generation rate | Sustained output token throughput per stream once generation has started. | > 35 tok/s p50 per stream |
| End-to-end task latency | Total time for the full user-visible task, including all chained LLM calls, tool calls, and retries - not just one LLM call. | < 12 s p95 for a 3-step agent task |
| P50 / P95 / P99 latency | Percentile latency distributions for both single-call and end-to-end task metrics; P99 exposes tail behavior hidden by averages. | P99 < 3x P50 |
| Queue depth / wait time | Requests waiting for an available inference slot, worker thread, or provider rate-limit token before processing starts. | Wait time < 500 ms p95 at target load |
| Concurrent session capacity | Maximum simultaneous active agent sessions the system sustains while holding SLOs. | >= 500 sessions at defined SLOs |
| Tool-call latency contribution | Share of end-to-end latency attributable to downstream tool/API calls vs LLM inference time. | Flag if tools > 40% of total latency |
| Error rate under load | Percentage of requests failing (5xx, provider 429/500, timeout, malformed tool response) at a given load level. | < 0.5% at target load, < 5% at 2x target |
| Cost per request under load | Token spend (input + output, including retries and tool-call round-trips) per completed task at a given load level. | Within 15% of baseline cost/request at 2x load |

## 4. Bottleneck Sources to Test For

- **LLM provider rate limiting / throttling.** Verify behavior at and beyond your provisioned RPM/TPM ceiling: do you see clean 429s with retry-after headers, and does your client respect them, or does it hammer the endpoint and worsen throttling?
- **Vector DB query latency under load.** Retrieval-augmented agents issue a similarity search per turn; index size, filter complexity, and concurrent query volume all affect p95 retrieval latency, which sits directly on the critical path before the LLM call even starts.
- **Tool/downstream API latency.** Every tool call (CRM lookup, payment API, internal microservice) is a dependency with its own SLA, and a slow or rate-limited tool silently inflates end-to-end agent latency - test each tool's latency contribution in isolation and under load.
- **Orchestration / state-store contention.** The agent orchestrator (LangGraph, custom state machine, workflow engine) persists plan/step state, often in Redis or a relational store; high concurrency can cause lock contention or write amplification on that store.
- **Context-window size inflating latency and cost.** Longer conversation history or larger retrieved context means more input tokens processed per call, which increases both latency (more tokens to prefill) and cost - test with realistic long-running conversation histories, not just short synthetic prompts.
- **Cold-start latency for infrequently used tools/agents.** Rarely invoked sub-agents, lazily-loaded tool schemas, or serverless functions backing a tool can add multi-second cold-start latency the first time they're hit in a load test window - test rare-path invocation, not just the hot path.

## 5. Caching Strategies QA Should Validate

### 5.1 Prompt caching (provider-level)

Providers such as Anthropic and OpenAI let you mark a reused prefix (system prompt, tool definitions, few-shot examples) as cacheable, so repeated calls skip re-processing that prefix. QA should validate: cache-hit latency and cost reduction actually materialize under load (check the cache-read vs cache-write token counts in the response usage block), and that cache hits don't silently persist across requests that should have different system-prompt content (a correctness risk, not just a performance one).

### 5.2 Semantic caching

Caches full responses keyed on semantic similarity of the query, so a paraphrase of a previously-answered question returns a cached answer without a new LLM call. Test both false positives (a materially different question wrongly matched to a cached answer - a correctness bug) and false negatives (near-duplicate queries missing the cache and needlessly costing latency/tokens), by sweeping the similarity threshold under realistic query traffic.

### 5.3 Retrieval caching

Caches vector-search or retrieval results for repeated or similar queries against a document store. Validate cache-hit latency improvement, and validate that retrieval cache size/eviction policy doesn't starve less-frequent-but-valid queries under load.

### 5.4 Cache invalidation correctness

The highest-severity caching bug class: a stale cached answer served after the underlying data changed. Concretely test the sequence - populate cache, mutate the underlying source (KB article, order status, price), re-query, and assert the response reflects the update, not the cached value. Run this both at low load (functional correctness) and under concurrent load (a write racing a cache-population read).

## 6. Resilience Testing

- **Retry / backoff on transient provider errors.** Inject simulated 429/500/timeout responses and confirm the client applies exponential backoff with jitter, respects a maximum retry count, and does not retry non-idempotent tool calls (e.g. a payment charge) in a way that causes duplicate side effects.
- **Circuit breakers.** Verify a circuit opens after a defined failure threshold against a downstream dependency (LLM provider, tool API, vector DB), that open-circuit requests fail fast with a clear error instead of piling up and exhausting threads/connections, and that the breaker correctly half-opens and recovers once the dependency is healthy again.
- **Graceful degradation.** Test fallback to a smaller/cheaper model, a cached/canned response, or a reduced feature set (e.g. skip optional enrichment tool calls) when the primary model is rate-limited or overloaded - and confirm the fallback path itself is load-tested, since it becomes the primary path exactly when load is highest.
- **Autoscaling triggers and scale-down behavior.** Confirm scale-out triggers early enough that new capacity is online before queue depth/latency breaches SLO (accounting for GPU node provisioning time, which is far slower than CPU autoscaling), and confirm scale-down does not terminate instances mid-stream on long-running generations or in-flight multi-step agent sessions.
- **Timeout budgets across a multi-step chain.** Define and test both a per-step timeout (e.g. each tool call capped at 5s) and a total task timeout budget (e.g. 20s end-to-end); verify the orchestrator enforces the total budget even when every individual step is within its own limit, and that a budget breach fails cleanly with a user-facing message rather than hanging the session.

## 7. Worked Example: Load Test Plan for an AI Customer Support Agent

**Scenario:** a conversational support agent must handle 500 concurrent user sessions during a peak support window. Each session involves an average of 4 user turns; each turn triggers one planning LLM call, an average of 1.5 tool calls (order lookup, KB retrieval, ticket update), and a final response-generation LLM call.

### 7.1 Target SLOs

| SLO | Target | Notes |
|---|---|---|
| TTFT (p95) | < 1.0 s | Measured per streamed turn |
| Per-turn end-to-end latency (p95) | < 6 s | Includes tool calls + both LLM calls |
| Per-turn end-to-end latency (p99) | < 10 s | Tail must not exceed 2x p95 |
| Error rate | < 1% | 5xx, provider 429, tool failure, timeout combined |
| Concurrent session capacity | >= 500 | At above latency/error targets simultaneously |
| Cost per completed session | Within 10% of baseline | vs. single-session baseline cost |
| Autoscale reaction time | < 90 s | From breach of queue-depth trigger to added capacity serving traffic |

### 7.2 Test scenario steps - ramp-up profile

1. Baseline (0-5 min): 25 concurrent sessions, confirm SLOs hold and capture baseline cost/latency.
2. Ramp stage 1 (5-15 min): ramp 25 -> 150 concurrent sessions linearly; hold 5 min at 150.
3. Ramp stage 2 (15-25 min): ramp 150 -> 500 concurrent sessions linearly; hold 10 min at 500 (this is the primary load-test plateau against the SLO table above).
4. Stress extension (25-35 min): continue ramping 500 -> 800 to find the breaking point beyond target capacity and observe failure mode (throttling, queueing, degradation, or crash).
5. Spike injection (at minute 30, during the stress extension): instantaneously add 200 extra sessions in under 10 seconds to simulate a burst, independent of the gradual ramp, and observe autoscaling and rate-limit backoff behavior under a step-function load change.
6. Soak follow-up (separate run, 8 hours): hold a constant 200 concurrent sessions for 8 hours with realistic long-running conversation histories, tracking memory usage, connection pool size, and latency drift over time.
7. Recovery check: ramp load back down to 0 and confirm scale-down completes without dropping in-flight sessions, and that latency/error metrics return to baseline within 5 minutes.

### 7.3 Pass / fail criteria

- PASS: all SLOs in the target table hold through the 500-session plateau, and the stress extension shows a controlled failure mode (clear errors / graceful degradation) rather than cascading failure or crash.
- PASS: spike injection triggers autoscaling within the 90s target and error rate during the spike does not exceed 5% for more than 60 seconds.
- PASS: soak run shows no unbounded memory growth (< 10% growth over 8h after initial warm-up) and no latency drift beyond 15% from hour 1 to hour 8.
- FAIL: any SLO breach at or below 500 concurrent sessions, uncontrolled error spikes (>5%) sustained beyond 2 minutes during the spike test, or any crash/restart of a stateful component during soak.

## 8. Tooling

### 8.1 Locust and k6

Both Locust (Python) and k6 (JavaScript/Go) can drive concurrent agent sessions, but for agentic workloads you must model a **session** as a multi-turn conversation with realistic think-time between turns and streaming response handling - not a single stateless HTTP call. The k6 example below simulates 500 virtual users each running a multi-turn support conversation, capturing TTFT and per-turn latency as custom metrics.

```
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend, Rate } from 'k6/metrics';

const ttft = new Trend('ttft_ms');
const turnLatency = new Trend('turn_latency_ms');
const errorRate = new Rate('agent_error_rate');

export const options = {
  scenarios: {
    support_agent_sessions: {
      executor: 'ramping-vus',
      startVUs: 25,
      stages: [
        { duration: '5m', target: 150 },
        { duration: '10m', target: 500 },
        { duration: '10m', target: 500 },   // plateau at target concurrency
        { duration: '10m', target: 800 },   // stress extension past target
      ],
    },
  },
  thresholds: {
    'ttft_ms': ['p(95)<1000'],
    'turn_latency_ms': ['p(95)<6000', 'p(99)<10000'],
    'agent_error_rate': ['rate<0.01'],
  },
};

const TURNS = [
  "What's the status of order #{{order_id}}?",
  "Can you check the return policy for that item?",
  "Please update the shipping address on that order.",
  "Thanks, can you email me a confirmation?",
];

export default function () {
  const sessionId = `vu-${__VU}-iter-${__ITER}`;
  for (const turn of TURNS) {
    const start = Date.now();
    const res = http.post(
      'https://support-agent.internal/api/chat',
      JSON.stringify({ session_id: sessionId, message: turn }),
      { headers: { 'Content-Type': 'application/json' }, tags: { name: 'agent_turn' } }
    );
    // ttft_ms is emitted by the app via a response header when streaming
    // is proxied through a gateway that timestamps the first chunk.
    const ttftMs = Number(res.headers['X-Ttft-Ms'] || 0);
    if (ttftMs > 0) ttft.add(ttftMs);
    turnLatency.add(Date.now() - start);
    errorRate.add(res.status !== 200);
    check(res, { 'turn succeeded': (r) => r.status === 200 });
    sleep(Math.random() * 3 + 2); // 2-5s think-time between turns
  }
}
```

Locust is often preferred when the test needs custom Python logic (e.g. parsing SSE streams token-by-token to compute true inter-token gaps, or driving a LangChain/LangGraph client directly instead of raw HTTP). k6 is preferred for high-VU-count raw throughput tests and tighter CI integration via its Go-based executor.

### 8.2 Observability during load tests: Grafana / Prometheus

Instrument the agent service, orchestrator, and inference gateway to export Prometheus metrics (request duration histograms, tokens generated counter, queue depth gauge, tool-call latency histograms per tool), and build a Grafana dashboard that overlays these against the load generator's own reported latency/error metrics during the same time window. This lets you correlate an SLO breach seen at the client with its root cause on the server side (e.g. a GPU utilization spike, a Redis connection pool exhaustion event, or a specific tool's latency climbing) in the same timeline rather than reconciling two disconnected reports after the fact.

### 8.3 Provider-specific rate-limit dashboards

Hosted model providers expose usage/rate-limit dashboards (e.g. Anthropic Console usage tab, OpenAI usage dashboard, AWS Bedrock CloudWatch quotas). During every load test, watch the provider dashboard live alongside your own metrics - a 429 spike client-side should correspond exactly to the provider dashboard showing RPM/TPM at its cap, confirming the bottleneck is the provider ceiling and not a bug in your own client.

## 9. Cost-Performance Trade-Off Testing

Performance fixes for LLM-backed systems almost always have a cost dimension that a classic performance-testing report would ignore. QA should test and report the combined effect, not latency alone. A simple framework:

1. **Baseline both dimensions.** Before applying a fix, record current p95 latency/TTFT AND current cost per completed request at target load.
2. **Apply the candidate fix in isolation** (e.g. enable a larger prompt cache with a bigger reused context window, or switch to a bigger/more capable model to reduce retries and improve answer quality) and re-run the identical load profile.
3. **Compare on both axes.** A fix that improves p95 latency by 30% but increases cost per request by 200% (e.g. moving to a much larger context cache that must be refreshed frequently, or a materially more expensive model) needs a business decision, not just a QA pass - report both numbers side by side.
4. **Test at multiple load levels.** Some trade-offs invert under load: a bigger context cache may reduce cost at low concurrency (high cache-hit rate) but increase cost at high concurrency if cache memory pressure forces evictions and re-computation - always test the trade-off at both baseline and peak load, not just one.
5. **Report as a decision table**, not a verdict: option, latency delta, cost delta, quality/accuracy delta if applicable, and recommended use case (e.g. "bigger model: recommended for low-volume premium tier only; prompt caching: recommended universally, no quality trade-off").

> **Interview Perspective - "How do you approach performance and scalability testing for an LLM-based agent system?"**  
>   
> I start by separating two load dimensions that classic testing conflates: concurrent sessions and tokens generated per session, because an agentic system can be saturated by either independently. I define SLOs around agent-specific metrics - TTFT, tokens/sec, and end-to-end task latency across the full multi-step chain, not just single LLM-call latency - since a support agent's real user-facing latency is the sum of planning, tool calls, and generation. I run the standard test suite - load, stress, spike, soak, and concurrency - but tailor each to agentic failure modes: soak tests watch for context-window and session-state growth over hours, concurrency tests target shared resources like the vector DB and tool APIs, and spike tests specifically probe provider rate-limit backoff behavior. I always instrument and test resilience paths - retries, circuit breakers, model fallback, autoscaling - as first-class scenarios, because under real load the fallback path becomes the primary path. Finally, I never report performance in isolation: every performance fix gets evaluated on cost per request alongside latency, because in LLM systems the two are coupled and a latency win that doubles cost is a business trade-off, not an automatic pass.
