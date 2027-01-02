# Circuit Breaker Pattern

> *Wrap calls to a remote service in a proxy that counts failures. Once failures reach a threshold, the circuit "trips" and further calls fail immediately, without hitting the struggling dependency. After a cool-down it lets a few trial calls through to detect recovery.*

---

## Table of Contents
1. [The Problem: Cascading Failures](#1-the-problem-cascading-failures)
2. [The Idea](#2-the-idea)
3. [The Three States](#3-the-three-states)
4. [How the Counters Work](#4-how-the-counters-work)
5. [Configuration Parameters](#5-configuration-parameters)
6. [Circuit Breaker vs Retry, Timeout, Bulkhead, Rate Limiter](#6-circuit-breaker-vs-retry-timeout-bulkhead-rate-limiter)
7. [What to Do While the Circuit Is Open (Fallbacks)](#7-what-to-do-while-the-circuit-is-open-fallbacks)
8. [Implementation Example (Python)](#8-implementation-example-python)
9. [Libraries and Platforms](#9-libraries-and-platforms)
10. [Design Considerations](#10-design-considerations)
11. [Monitoring and Operations](#11-monitoring-and-operations)
12. [Worked Example: Cosmos DB Throttling (Azure)](#12-worked-example-cosmos-db-throttling-azure)
13. [When to Use / When Not to Use](#13-when-to-use--when-not-to-use)
14. [Interview Q&A](#14-interview-qa)
15. [Key Takeaways](#15-key-takeaways)
16. [Sources](#16-sources)

---

## 1. The Problem: Cascading Failures

In a distributed system, calls to remote services can fail or **hang** until a timeout. Unlike in-memory calls, they depend on networks and other teams' services.

- **Transient faults** (brief overload, slow network, timeouts) usually fix themselves. A **Retry** pattern handles these.
- **Longer-lasting faults** (a crashed dependency, partial loss of connectivity) will not be fixed by retrying. Continuing to call just wastes resources.

If a service is slow, callers wait for the timeout. Meanwhile each blocked request holds **threads, memory, and database connections**. With many callers, those resources run out and **unrelated parts of the system fail too**: a *cascading failure*.

```mermaid
flowchart LR
    U["Users"] --> A["Service A"]
    A -->|"calls"| B["Service B"]
    B -->|"calls"| C["Service C<br/>(slow / down)"]
    C -. "requests pile up, threads exhausted" .-> B
    B -. "threads exhausted" .-> A
    A -. "errors everywhere" .-> U
    style C fill:#ffcccc,stroke:#c53030
```

> Michael Nygard popularized the Circuit Breaker pattern in his book *Release It!* to prevent exactly this catastrophic cascade. (Martin Fowler)

---

## 2. The Idea

Wrap the protected call in a **circuit breaker object** that monitors failures. When failures reach a threshold, the breaker **trips**: all further calls return an error (or fallback) **immediately**, without making the protected call at all. Usually a monitor alert fires when it trips.

![Circuit breaker sketch](https://martinfowler.com/bliki/images/circuitBreaker/sketch.png)

*Source: Martin Fowler, "CircuitBreaker".*

Benefits:

| Benefit | Why |
|---|---|
| **Fail fast** | Callers don't wait for timeouts, so latency stays predictable |
| **Protect resources** | Threads and connections aren't tied up in doomed calls |
| **Give the dependency room to recover** | A broken circuit stops adding load to a struggling server |
| **Stop cascades** | Failure is contained at the boundary |
| **Observability** | State changes are a strong early-warning signal |

The analogy is an electrical circuit breaker: when current is dangerous, it opens and cuts the circuit to protect the system.

---

## 3. The Three States

The breaker is a **state machine** (Azure Architecture Center, Martin Fowler):

![Circuit breaker states (Fowler)](https://martinfowler.com/bliki/images/circuitBreaker/state.png)

*Source: Martin Fowler, "CircuitBreaker".*

![Circuit breaker states and counters (Azure)](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/circuit-breaker-diagram.png)

*Source: Azure Architecture Center, "Circuit Breaker pattern": shows the counter operations in each state.*

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures reach threshold<br/>(within the time window)
    Open --> HalfOpen: timeout timer expires
    HalfOpen --> Closed: success threshold reached<br/>(reset failure counter)
    HalfOpen --> Open: any trial call fails<br/>(restart timeout)
    note right of Closed
        Requests flow through.
        Failures are counted.
    end note
    note right of Open
        Requests fail immediately
        (or return a fallback).
        Timeout timer runs.
    end note
    note right of HalfOpen
        Limited trial requests
        are allowed through.
    end note
```

| State | Behavior | Transition |
|---|---|---|
| **Closed** | Requests are routed to the operation. The proxy keeps a count of recent failures; a failed call increments it | If failures exceed the threshold **within a given time period**, go to **Open** and start the timeout timer |
| **Open** | Requests **fail immediately** and an exception (or fallback) is returned. The operation is not called | When the timeout timer expires, go to **Half-Open** |
| **Half-Open** | A **limited number** of trial requests pass through to the operation | If they succeed, assume the fault is fixed, go to **Closed** and reset the failure counter. If **any** fails, go back to **Open** and restart the timer |

**Why Half-Open exists:** it prevents a recovering service from being suddenly flooded with requests. As a service recovers, it may handle limited volume until recovery completes; a flood of work can cause it to time out or fail again.

### Sequence view

```mermaid
sequenceDiagram
    participant C as Client
    participant CB as Circuit Breaker
    participant S as Remote Service
    Note over CB: CLOSED
    C->>CB: call
    CB->>S: forward
    S--xCB: timeout / error (failure 1..N)
    Note over CB: threshold reached, now OPEN (timer starts)
    C->>CB: call
    CB-->>C: fail fast (or fallback), no call to S
    Note over CB: timeout expires, now HALF-OPEN
    C->>CB: call (trial)
    CB->>S: forward
    S-->>CB: success
    Note over CB: enough successes, now CLOSED (counters reset)
    C->>CB: call
    CB->>S: forward
    S-->>CB: success
    CB-->>C: result
```

---

## 4. How the Counters Work

From the Azure Architecture Center:

- The **failure counter** in the Closed state is **time-based**: it resets at periodic intervals. This prevents the breaker from opening because of *occasional* failures; it opens only when a specified number of failures occur **during a specified interval**.
- The **success counter** in the Half-Open state counts successful trial calls. The breaker returns to **Closed** after a specified number of **consecutive** successes. If any trial fails, it enters **Open** immediately, and the success counter resets next time it becomes Half-Open.

Martin Fowler's simple version: a counter increments on timeout and **resets to zero on a successful call**; the state is `open` if `failure_count >= threshold`, `half-open` if additionally `now - last_failure_time > reset_timeout`, otherwise `closed`. He also notes that a **more sophisticated approach** can look at the **failure rate** (e.g. trip at 50% failures) and use **different thresholds for different errors** (for example 10 for timeouts but 3 for connection failures).

---

## 5. Configuration Parameters

| Parameter | Meaning | Typical starting point |
|---|---|---|
| **Failure threshold** (count or rate) | Failures (or % of calls) that trip the breaker | 5 consecutive, or 50% of calls |
| **Sliding window** (count-based or time-based) | Which recent calls are evaluated | Last 20-100 calls, or last 10-60 s |
| **Minimum number of calls** | Don't evaluate the rate until enough calls were seen (avoids tripping on 1 of 2 failures) | 10-20 |
| **Slow-call threshold** | Treat calls slower than X as failures (important: slow is the main cascade trigger) | Slightly above p99 latency |
| **Open-state wait / timeout** | How long to stay Open before trying Half-Open | 5-60 s; can grow exponentially |
| **Permitted calls in Half-Open** | Number of trial calls allowed | 3-10 |
| **Success threshold** | Consecutive trial successes needed to close | Equal to or a subset of trial calls |
| **Counted exceptions** | Which errors count as failures | Timeouts, connection errors, 5xx, 429/503. **Not** business errors like 400/404 |
| **Call timeout** | Per-call timeout so a hanging call counts as failure | Tuned to the dependency's SLO |

> Not all errors should trip the circuit: some reflect **normal failures** to be handled by regular business logic (Martin Fowler).

**Adaptive variants:** the Open timeout can increase after repeated failures (e.g. seconds, then minutes). Modern approaches can adjust thresholds dynamically from traffic and historical failure rates.

---

## 6. Circuit Breaker vs Retry, Timeout, Bulkhead, Rate Limiter

These resilience patterns **complement** each other:

| Pattern | Purpose | Assumption |
|---|---|---|
| **Timeout** | Bound how long a call may take | A hung call is worse than a failed call |
| **Retry** | Try again, expecting eventual success | The fault is **transient** |
| **Circuit Breaker** | **Stop calling** something likely to fail | The fault is **persistent**; calling more makes it worse |
| **Bulkhead** | Isolate resources (thread/connection pools) per dependency so one failure can't consume everything | Failure in one dependency must not sink others |
| **Rate limiter / throttling** | Cap the request rate | Protect a service from overload |
| **Fallback** | Provide an alternative result | Degraded is better than failed |
| **Health endpoint monitoring** | Probe the dependency's health | Can drive Open to Half-Open instead of a timer |

```mermaid
flowchart LR
    REQ["Request"] --> RL["Rate limiter"] --> BH["Bulkhead<br/>(pool per dependency)"] --> CBK["Circuit breaker"] --> RT["Retry<br/>(with backoff + jitter)"] --> TO["Timeout"] --> DEP["Remote dependency"]
    CBK -. "open" .-> FB["Fallback"]
```

> **Retry + Circuit Breaker:** you can invoke an operation with retries *through* a circuit breaker, but the retry logic must be sensitive to the breaker's exceptions and **stop retrying when the breaker indicates the fault is not transient**. Otherwise retries multiply load on an already failing service. Use **exponential backoff with jitter**.

---

## 7. What to Do While the Circuit Is Open (Fallbacks)

An open breaker only helps if the **client reacts sensibly**. Options:

| Strategy | Example |
|---|---|
| **Default value** | Return an empty recommendation list |
| **Cached / stale data** | Show slightly stale product data that is "good enough to display" |
| **Alternative service** | Use a secondary provider or replica |
| **Degrade functionality** | Hide the reviews section; disable a non-critical feature |
| **Queue for later** | A credit card authorization is put on a queue and processed when the service returns |
| **Fail with a clear message** | "Try again later", with a `Retry-After` hint |
| **Request journal / replay** | Record failed requests and replay them when the dependency recovers |

Decide per operation: does it **fail the whole operation** or is there a workaround? (Martin Fowler)

---

## 8. Implementation Example (Python)

A minimal, tested implementation of the three-state breaker (count-based, with a Half-Open success threshold):

```python
import time
from enum import Enum


class State(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class CircuitOpenError(Exception):
    pass


class CircuitBreaker:
    def __init__(self, failure_threshold=5, reset_timeout=30.0, half_open_successes=2):
        self.failure_threshold = failure_threshold
        self.reset_timeout = reset_timeout
        self.half_open_successes = half_open_successes
        self.state = State.CLOSED
        self.failures = 0
        self.successes = 0
        self.opened_at = 0.0

    def call(self, fn, *args, **kwargs):
        if self.state is State.OPEN:
            if time.monotonic() - self.opened_at >= self.reset_timeout:
                self.state, self.successes = State.HALF_OPEN, 0   # allow a trial call
            else:
                raise CircuitOpenError("circuit is open")        # fail fast
        try:
            result = fn(*args, **kwargs)
        except Exception:
            self._on_failure()
            raise
        self._on_success()
        return result

    def _on_success(self):
        if self.state is State.HALF_OPEN:
            self.successes += 1
            if self.successes >= self.half_open_successes:
                self.state, self.failures = State.CLOSED, 0       # recovered
        else:
            self.failures = 0

    def _on_failure(self):
        self.failures += 1
        if self.state is State.HALF_OPEN or self.failures >= self.failure_threshold:
            self.state, self.opened_at = State.OPEN, time.monotonic()
```

Usage with a fallback:

```python
breaker = CircuitBreaker(failure_threshold=3, reset_timeout=10, half_open_successes=2)

def get_recommendations(user_id):
    try:
        return breaker.call(recommendation_client.fetch, user_id)   # protected remote call
    except CircuitOpenError:
        return cached_recommendations(user_id)                       # fail fast + fallback
    except TimeoutError:
        return cached_recommendations(user_id)
```

> This sketch is **not thread-safe** and uses a simple consecutive-failure counter. Production libraries add locking, sliding windows, failure *rates*, slow-call detection, and metrics.

### Production configuration example (Resilience4j, Java / Spring Boot)

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 50
        minimumNumberOfCalls: 20
        failureRateThreshold: 50              # open at 50% failures
        slowCallDurationThreshold: 2s
        slowCallRateThreshold: 80             # ...or 80% slow calls
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 5
        automaticTransitionFromOpenToHalfOpenEnabled: true
        recordExceptions: [java.io.IOException, java.util.concurrent.TimeoutException]
        ignoreExceptions: [com.example.BusinessValidationException]
```

---

## 9. Libraries and Platforms

| Option | Notes |
|---|---|
| **Resilience4j** (Java) | Lightweight, functional; the usual choice today. Circuit breaker, retry, bulkhead, rate limiter, time limiter |
| **Netflix Hystrix** (Java) | Pioneered the pattern with thread-pool isolation; now in **maintenance mode**, so prefer Resilience4j |
| **Polly** (.NET) | Circuit breaker, retry, bulkhead, hedging |
| **opossum** (Node.js), **pybreaker** / **circuitbreaker** (Python), **gobreaker / sony/gobreaker** (Go) | Language-level libraries |
| **Service mesh** (Istio / Envoy, Linkerd) | Circuit breaking and **outlier detection** configured at the proxy/sidecar level, with no application code changes |
| **API gateways / load balancers** | Many support passive health checks and ejecting failing backends |
| **Spring Cloud Circuit Breaker** | Abstraction over Resilience4j and others |

Azure notes that circuit breakers can be implemented at the **application layer** or as a **cross-cutting capability**; service meshes often provide it as a sidecar without modifying application code.

---

## 10. Design Considerations

From the Azure Architecture Center and Martin Fowler:

| Consideration | Guidance |
|---|---|
| **Exception handling** | Callers must handle the breaker's exceptions: degrade, use an alternative, or tell the user to retry later |
| **Types of exceptions** | Failures differ in severity. A breaker may require more timeouts than "service unavailable" responses to trip |
| **Recoverability** | Match Open time to the likely recovery pattern. Too long means errors after recovery; too short means flapping and slow responses |
| **Failed operation testing** | Instead of a timer, periodically **ping** the dependency or call a dedicated **health endpoint** to decide when to go Half-Open |
| **Manual override** | Allow an operator to **reset** (close) or **force open** a breaker, especially when recovery time varies widely |
| **Concurrency** | Many instances share the breaker; the implementation must not block concurrent requests or add much overhead per call |
| **Resource differentiation** | Use **one breaker per dependency/shard/endpoint**, not a single one for several independent providers. Otherwise a failing shard blocks healthy ones |
| **Accelerated circuit breaking** | A response like HTTP **429** / **503** with `Retry-After` can trip the breaker immediately for at least that duration |
| **Multi-region** | Use region-aware strategies or global load balancers for controlled failover |
| **Long external timeouts** | If the dependency's timeout is long, threads stay blocked before the breaker sees failure. Always set your own **short per-call timeout** |
| **Thread-pool / queue limits** | With lots of traffic many calls wait for the initial timeout. Run calls on a bounded thread pool and let the circuit break when the pool is exhausted; for async calls, break when the queue fills (Fowler) |
| **Per-instance vs shared state** | Per-instance breakers are simple but each instance learns separately; shared state adds coordination cost |

---

## 11. Monitoring and Operations

Circuit breakers are **a valuable place for monitoring**:

- **Log every state change** and expose current state, failure counts, and rejected-call counts as metrics.
- **Alert when a breaker opens**: it is often an early warning of deeper trouble in the environment.
- Track **fallback rate**, **rejected calls**, **slow-call rate**, and **time in Open**.
- Use **distributed tracing** to see which dependency caused fast-fails (see [OpenTelemetry](../Security%20%26%20Observability/oauth-oidc-mtls-zerotrust-otel-slo.md)).
- Tie breaker metrics to **SLOs**: fast-fail errors count against availability, but a tripped breaker protects latency SLOs and the wider system.
- Let operations staff **trip or reset** breakers manually.

Example metrics (Prometheus style):

```
circuit_breaker_state{name="payment"}            # 0=closed 1=open 2=half-open
circuit_breaker_calls_total{name="payment",outcome="success|failure|rejected|slow"}
circuit_breaker_failure_rate{name="payment"}
```

---

## 12. Worked Example: Cosmos DB Throttling (Azure)

The Azure Architecture Center shows a breaker protecting an app from exceeding the **Azure Cosmos DB free-tier quota**. During demand spikes the database returns **HTTP 429** (too many requests).

| Flow | What happens |
|---|---|
| **A: Closed** | Everything normal; all requests reach the database; no 429s; no cached responses needed |
| **B: Open** | The first `429` trips the breaker. Further requests are **short-circuited**, returning **default or cached responses** and informing users of temporary degradation. Azure Monitor receives telemetry, evaluates **dynamic-threshold alerts**, and an action group notifies operations, who can approve more provisioned throughput or wait for load to subside |
| **C: Half-Open** | After the timeout, a limited number of trial requests are allowed. If no `429`s occur, the breaker resets to **Closed**; if failures persist, it returns to **Open** |

```mermaid
flowchart TB
    Browser["Web client"] --> App["App Service<br/>(circuit breaker in code)"]
    App -->|"closed: normal calls"| DB[("Azure Cosmos DB")]
    DB -. "429 Too Many Requests" .-> App
    App -->|"open: cached / default responses"| Browser
    App --> Mon["Azure Monitor<br/>logs + metrics"]
    DB --> Mon
    Mon --> Alert["Alert rule<br/>(dynamic thresholds)"]
    Alert --> Ops["Operations team"]
    Ops -->|"approve, then scale up throughput"| DB
```

---

## 13. When to Use / When Not to Use

**Use it when**
- You want to **prevent cascading failures** by stopping excessive calls to a remote service or shared resource that is likely to fail.
- You need to **protect against slow dependencies** to keep your SLOs and avoid latency degradation.
- You face **intermittent connectivity problems** in distributed environments.
- You want intelligent traffic routing based on real-time failure signals for multi-region resilience.

**It may not be suitable when**
- Accessing **local, private resources** (e.g. in-memory structures); a breaker only adds overhead.
- You'd use it as a **substitute for business exception handling**.
- Well-known **retry** algorithms are enough and the dependency handles retries well.
- Waiting for the breaker to reset would cause **unacceptable delays**.
- You use **message-driven/event-driven** architecture where failed messages go to a **dead-letter queue** and built-in isolation and retries suffice.
- **Failure recovery is already handled at the platform level** (health checks in global load balancers, service mesh).

---

## 14. Interview Q&A

**Q1. What problem does a circuit breaker solve?**
Cascading failure. When a dependency is slow or down, callers pile up waiting on timeouts, exhausting threads and connections and failing unrelated functionality. The breaker fails fast and gives the dependency time to recover.

**Q2. Explain the three states.**
*Closed*: calls pass and failures are counted. *Open*: calls fail immediately after the failure threshold is reached, for a timeout. *Half-Open*: a few trial calls are allowed; success closes the circuit, any failure re-opens it.

**Q3. Circuit breaker vs retry?**
Retry assumes the fault is transient and tries again. A circuit breaker assumes it may be persistent and stops calling. They combine, but retries must stop when the breaker is open, and should use backoff with jitter.

**Q4. Why a Half-Open state rather than just a timer to Closed?**
To probe recovery with limited traffic. Fully closing at once could flood a recovering service and push it back into failure.

**Q5. How do you choose thresholds?**
Base them on the dependency's SLO and observed latency/error distribution: a failure *rate* over a sliding window with a minimum call count, slow calls counted as failures, and an Open duration that matches typical recovery time. Tune with load tests and production data.

**Q6. Which errors should count as failures?**
Timeouts, connection errors, 5xx, 429/503. Not client errors such as 400/404 or domain validation errors.

**Q7. One breaker for everything or one per dependency?**
One per dependency (and often per endpoint or shard). A shared breaker lets one failing shard block healthy ones.

**Q8. How do circuit breakers relate to bulkheads?**
Bulkheads limit the resources a dependency can use (pool isolation); breakers stop calls once the dependency is judged unhealthy. Use both.

**Q9. Where do you implement it: library or mesh?**
Libraries give per-call fallbacks and business-aware behavior; a service mesh gives uniform, language-agnostic breaking and outlier detection without code changes. Many systems use both.

---

## 15. Key Takeaways

- A circuit breaker **fails fast** to stop cascading failures and protect a struggling dependency.
- States: **Closed -> Open -> Half-Open -> Closed**. Half-Open limits trial traffic to detect recovery safely.
- Trip on a **failure rate within a window** (and slow calls), count only **relevant errors**, and always have a **per-call timeout**.
- A breaker is only useful with a **fallback strategy**: defaults, cached data, queueing, or graceful degradation.
- Use it with **retry (backoff + jitter), timeout, and bulkhead**, one breaker **per dependency**.
- **Monitor and alert** on state changes; allow manual trip/reset.
- Don't use it for local calls or as a replacement for business error handling; event-driven flows with DLQs may not need it.

---

## 16. Sources

- Martin Fowler, *CircuitBreaker* (2014), concept, states, monitoring, fallbacks, and the state diagram image: https://martinfowler.com/bliki/CircuitBreaker.html
- Microsoft Azure Architecture Center, *Circuit Breaker pattern* (states, counters, considerations, when to use, Cosmos DB example, diagram image): https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker
- Michael T. Nygard, *Release It!* (Pragmatic Bookshelf), origin of the pattern popularized in industry.
- Netflix Tech Blog, *Fault Tolerance in a High Volume, Distributed System*: http://techblog.netflix.com/2012/02/fault-tolerance-in-high-volume.html
- Resilience4j documentation, *CircuitBreaker*: https://resilience4j.readme.io/docs/circuitbreaker

> The Python implementation was written for this document and run against a local test of the Closed, Open, Half-Open and re-Open transitions. The parameter table, library list and Q&A are the author's summary of common practice; Resilience4j property names are from its documentation.
