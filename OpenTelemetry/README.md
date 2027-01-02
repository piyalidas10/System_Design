# OpenTelemetry (OTel) — Vendor-Neutral Observability

> OpenTelemetry is an **observability framework and toolkit** for creating and managing telemetry data — **traces, metrics and logs**. It is **vendor- and tool-agnostic** and is **not** an observability backend itself. It is a CNCF project formed by merging **OpenTracing** and **OpenCensus**. (Source: [opentelemetry.io/docs/what-is-opentelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/))

## Table of Contents
1. [Why OpenTelemetry](#1-why-opentelemetry)
2. [Components](#2-components)
3. [Signals](#3-signals)
4. [Distributed tracing](#4-distributed-tracing)
5. [Context propagation](#5-context-propagation)
6. [The Collector](#6-the-collector)
7. [Sampling](#7-sampling)
8. [Instrumentation example](#8-instrumentation-example)
9. [Correlating traces, metrics and logs](#9-correlating-traces-metrics-and-logs)
10. [Backends](#10-backends)
11. [Best practices](#11-best-practices)
12. [Pitfalls](#12-pitfalls)
13. [Interview Q&A](#13-interview-qa)
14. [Key takeaways](#14-key-takeaways)
15. [Sources](#sources)

---

## 1. Why OpenTelemetry

Before OTel, each vendor had its own agent and format → lock-in, duplicated instrumentation, and no standard way to follow a request across services. OTel gives one **API + SDK + wire protocol (OTLP)**: instrument once, send anywhere.

```mermaid
flowchart LR
    subgraph Apps
      A1[Service A + OTel SDK]
      A2[Service B + OTel SDK]
      A3[Service C + OTel SDK]
    end
    A1 & A2 & A3 -- OTLP --> C[OTel Collector]
    C --> T[(Tracing backend<br/>Jaeger / Tempo)]
    C --> M[(Metrics backend<br/>Prometheus / Mimir)]
    C --> L[(Logs backend<br/>OpenSearch / Loki)]
    C --> V[(Commercial vendor)]
```

## 2. Components

| Component | What it is |
|---|---|
| **Specification** | Language-independent requirements for API, SDK and data model |
| **API** | What your code calls to create spans/metrics/logs (no-op if no SDK) |
| **SDK** | Implementation: sampling, processing, exporting |
| **Instrumentation libraries** | Auto-instrument HTTP, gRPC, DB, queues … |
| **Exporters** | Send data to a backend (OTLP, Prometheus, Jaeger …) |
| **Collector** | Standalone proxy that receives, processes, exports telemetry |
| **OTLP** | OpenTelemetry Protocol — the native wire format (gRPC/HTTP) |
| **Semantic conventions** | Standard attribute names (`http.request.method`, `db.system` …) |

## 3. Signals

| Signal | Answers | Shape |
|---|---|---|
| **Traces** | *Where* did the time go? What called what? | Tree of spans per request |
| **Metrics** | *How much / how often / how healthy?* | Numeric time series (counter, gauge, histogram) |
| **Logs** | *What exactly happened?* | Timestamped records |
| **Baggage** | Pass business context across services | Key-value pairs propagated with the request |

OTel docs also list events and profiles as signals under development.

## 4. Distributed tracing

A **trace** is the whole journey of one request; it is made of **spans** — one per unit of work.

```mermaid
gantt
    title One request across services (trace)
    dateFormat  X
    axisFormat %L ms
    section API Gateway
    GET /checkout (root span)      :0, 480
    section Order Service
    POST /orders                   :20, 400
    section Inventory
    reserve stock                  :60, 120
    section Payment
    charge card                    :200, 180
    section DB
    INSERT order                   :390, 20
```

### Span fields
| Field | Meaning |
|---|---|
| Name | Operation, e.g. `GET /orders/{id}` |
| Parent span ID | Empty for the **root** span |
| Start / end time | Duration |
| **Span context** | Immutable: `trace_id`, `span_id`, trace flags, trace state — the part that crosses process boundaries |
| Attributes | Key/value metadata (`http.status_code=500`) |
| Events | Timestamped annotations within the span |
| Links | Causal relation to spans in other traces (e.g. batch/async) |
| Status | `Unset`, `Error`, `Ok` |
| Span kind | `Client`, `Server`, `Internal`, `Producer`, `Consumer` |

## 5. Context propagation

Context propagation is what turns isolated spans from many services into one trace. The trace ID and parent span ID travel in request headers; each service extracts them, creates a child span, and injects them into outgoing calls.

![Context propagation example](https://opentelemetry.io/docs/concepts/context-propagation/context-propagation-example.svg)

*Image: opentelemetry.io — Context propagation.*

```mermaid
sequenceDiagram
    participant A as Service A
    participant B as Service B
    participant C as Service C
    Note over A: start span (trace_id=T, span_id=1)
    A->>B: HTTP + traceparent: 00-T-1-01
    Note over B: extract → child span (span_id=2, parent=1)
    B->>C: HTTP + traceparent: 00-T-2-01
    Note over C: extract → child span (span_id=3, parent=2)
```

The default format is the **W3C Trace Context** `traceparent` header:

```
traceparent: 00-a0892f3577b34da6a3ce929d0e0e4736-f03067aa0ba902b7-01
             │  └────────── trace-id ────────────┘ └─ parent-id ──┘ └ flags
             └ version
```
Format: `<version>-<trace-id>-<parent-id>-<trace-flags>` (flag `01` = sampled).

Over message queues, put the same context into message headers. OTel's docs include a security section: don't trust or leak sensitive data in propagated context/baggage across trust boundaries.

## 6. The Collector

The Collector is a vendor-agnostic proxy: **receive → process → export**, configured as **pipelines**.

![OpenTelemetry Collector](https://opentelemetry.io/docs/collector/img/otel-collector.svg)

*Image: opentelemetry.io — Collector.*

```mermaid
flowchart LR
    subgraph Collector
      R1[Receiver<br/>otlp] --> P1[Processor<br/>memory_limiter] --> P2[Processor<br/>batch] --> E1[Exporter<br/>otlp → tracing backend]
      R2[Receiver<br/>prometheus] --> P2
      P2 --> E2[Exporter<br/>prometheusremotewrite]
    end
```

| Stage | Examples | Role |
|---|---|---|
| **Receivers** | `otlp`, `prometheus`, `filelog`, `jaeger` | Get data in |
| **Processors** | `batch`, `memory_limiter`, `attributes`, `tail_sampling`, `resource` | Transform, filter, enrich, protect |
| **Exporters** | `otlp`, `prometheusremotewrite`, `debug`, vendor exporters | Send data out |
| **Connectors** | `spanmetrics` | Pipeline-to-pipeline (e.g. spans → metrics) |

One receiver can **fan out** to multiple pipelines/exporters.

### Deployment patterns

```mermaid
flowchart LR
    subgraph Agent["Agent mode (per host / sidecar / DaemonSet)"]
      App1 --> AG1[Collector agent] 
      App2 --> AG2[Collector agent]
    end
    AG1 & AG2 --> GW[Collector gateway<br/>central, scaled, tail sampling,<br/>auth, routing]
    GW --> BE[(Backends)]
```

- **Agent**: next to the app; low latency, adds host metadata, buffers.
- **Gateway**: central cluster; heavy processing, tail-based sampling, credential management, multi-backend routing.

Minimal config:

```yaml
receivers:
  otlp:
    protocols: { grpc: {}, http: {} }
processors:
  memory_limiter: { check_interval: 1s, limit_percentage: 75 }
  batch: {}
exporters:
  otlp/tempo: { endpoint: tempo:4317, tls: { insecure: true } }
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/tempo]
```

## 7. Sampling

Storing every trace is expensive. Sampling decides which to keep.

| Type | Decision made | Pros | Cons |
|---|---|---|---|
| **Head sampling** | At trace start (e.g. 10%) | Cheap, simple | May drop the interesting (error/slow) traces |
| **Tail sampling** | After the trace completes (in Collector gateway) | Keep all errors/slow traces | Needs buffering; all spans of a trace must reach the same collector |

Typical policy: keep 100% of errors and slow requests, ~1–10% of the rest.

## 8. Instrumentation example

Python (manual span + auto-instrumentation is also available):

```python
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider(resource=Resource.create({"service.name": "order-service"}))
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(endpoint="http://localhost:4317")))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer(__name__)

def place_order(order_id):
    with tracer.start_as_current_span("place_order") as span:
        span.set_attribute("order.id", order_id)
        try:
            charge_card(order_id)
        except Exception as e:
            span.record_exception(e)
            span.set_status(trace.Status(trace.StatusCode.ERROR))
            raise
```

Zero-code option: `opentelemetry-instrument python app.py` (or the Java agent `-javaagent:opentelemetry-javaagent.jar`).

> This snippet is illustrative and was **not executed** here (it needs the OTel packages and a running collector).

## 9. Correlating traces, metrics and logs

The real value comes from linking signals through the **trace ID**:

```mermaid
flowchart LR
    ALERT[Metric alert:<br/>p99 latency high] --> EX[Exemplar → trace_id]
    EX --> TR[Trace view:<br/>slow span = payment call]
    TR --> LG[Logs filtered by trace_id<br/>→ root cause error]
```

Inject `trace_id` and `span_id` into every structured log line; use exemplars on histograms to jump from a metric spike to a representative trace. See [SLO](../SLO/README.md) for the alerts that start this journey.

## 10. Backends

| Signal | Open-source options |
|---|---|
| Traces | Jaeger, Grafana Tempo, Zipkin |
| Metrics | Prometheus, Mimir, Thanos, VictoriaMetrics |
| Logs | OpenSearch/ELK, Loki |
| Dashboards | Grafana |

Because of OTLP, swapping a backend is a Collector config change, not a re-instrumentation.

## 11. Best practices
- Set `service.name`, `service.version`, `deployment.environment` resource attributes everywhere.
- Prefer **auto-instrumentation** first, add manual spans for business operations.
- Always run a **Collector** (batching, retries, sampling, secrets stay out of apps).
- Use **semantic conventions**; keep metric **cardinality** bounded (no user IDs as labels).
- Propagate **W3C Trace Context** across HTTP, gRPC and message queues.
- Scrub PII from attributes and logs.
- Add `memory_limiter` and `batch` processors to every pipeline.

## 12. Pitfalls

| Pitfall | Fix |
|---|---|
| Broken traces (missing context at async/queue boundary) | Propagate context in message headers |
| High-cardinality attributes in metrics | Put detail on spans/logs, not metric labels |
| Tail sampling across multiple collectors without trace-aware load balancing | Route by trace ID to the same collector |
| 100% sampling at high QPS | Cost explosion; sample |
| Leaking secrets/PII in span attributes | Processor to redact |
| Different service names for the same service | Enforce resource attributes |
| Treating OTel as a backend | It only produces and ships data |

## 13. Interview Q&A

**Q: What is OpenTelemetry and what is it not?**
A vendor-neutral standard + tooling for generating and exporting traces, metrics, logs. It is not a storage/visualisation backend.

**Q: Trace vs span?**
A span is one operation; a trace is the tree of spans for one request, sharing a `trace_id`.

**Q: How does a trace survive crossing services?**
Context propagation: `traceparent` header (W3C) carries trace ID, parent span ID and flags; each service extracts and re-injects.

**Q: Why use a Collector instead of exporting straight from the app?**
Offload batching/retries, central sampling, redaction, routing to multiple backends, and credentials management; change backends without redeploying apps.

**Q: Head vs tail sampling?**
Head decides up-front (cheap, blind); tail decides after seeing the whole trace (can keep all errors, costs memory and routing complexity).

**Q: How do you connect logs to traces?**
Inject trace/span IDs into log records; query logs by `trace_id`.

## 14. Key takeaways
- **OTel = standard for producing telemetry; backends are separate.**
- Three core signals: **traces, metrics, logs** (+ baggage).
- **Context propagation** (W3C `traceparent`) makes distributed tracing work.
- **Collector** = receivers → processors → exporters; agent + gateway patterns.
- **Sample smartly**, keep cardinality low, correlate via trace ID.

---

## Sources
- What is OpenTelemetry? — <https://opentelemetry.io/docs/what-is-opentelemetry/>
- Traces — <https://opentelemetry.io/docs/concepts/signals/traces/>
- Context propagation — <https://opentelemetry.io/docs/concepts/context-propagation/> (image 1)
- Collector architecture — <https://opentelemetry.io/docs/collector/architecture/> (image 2)

> **Note on provenance:** The definition, CNCF/OpenTracing+OpenCensus origin, signal list, span fields/kinds/status, `traceparent` format and example, and the Collector receiver/processor/exporter pipeline and agent/gateway concepts come from the opentelemetry.io pages above. Both SVG images returned HTTP 200 (`image/svg+xml`) when checked. The Gantt/sequence diagrams, sampling comparison, backends list, YAML config, Python snippet (not executed), pitfalls and Q&A are author synthesis/general knowledge.
