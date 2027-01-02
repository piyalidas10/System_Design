# Security & Observability in System Design

> *A practical guide to securing and operating distributed systems: OAuth 2.0 / OIDC, JWT, RBAC / ABAC, mTLS, secrets management, Zero Trust, distributed tracing, centralized logging, metrics & alerting, and SLI / SLO / SLA.*

---

## Overview

| Topic | What you need to understand |
|---|---|
| OAuth 2.0 / OIDC | Authentication and authorization |
| JWT | Stateless authentication |
| RBAC / ABAC | Access control |
| mTLS | Service-to-service security |
| Secrets Management | Vault, AWS Secrets Manager |
| Zero Trust | Never trust by default |
| Distributed Tracing | OpenTelemetry |
| Centralized Logging | ELK / OpenSearch |
| Metrics & Alerting | Prometheus, Grafana |
| SLI / SLO / SLA | Reliability measurement |

## Table of Contents

**Part A: Security**
1. [OAuth 2.0 / OIDC](#1-oauth-20--oidc)
2. [JWT](#2-jwt)
3. [RBAC / ABAC](#3-rbac--abac)
4. [mTLS](#4-mtls)
5. [Secrets Management](#5-secrets-management)
6. [Zero Trust](#6-zero-trust)

**Part B: Observability**
7. [Distributed Tracing (OpenTelemetry)](#7-distributed-tracing-opentelemetry)
8. [Centralized Logging (ELK / OpenSearch)](#8-centralized-logging-elk--opensearch)
9. [Metrics & Alerting (Prometheus, Grafana)](#9-metrics--alerting-prometheus-grafana)
10. [SLI / SLO / SLA](#10-sli--slo--sla)

**Wrap-up**
11. [How It All Fits Together](#11-how-it-all-fits-together)
12. [Interview Q&A](#12-interview-qa)
13. [Key Takeaways](#13-key-takeaways)

---

# Part A: Security

## 1. OAuth 2.0 / OIDC

**Authentication (AuthN)** = *who are you?*  **Authorization (AuthZ)** = *what may you do?*

| Protocol | Purpose | Token issued |
|---|---|---|
| **OAuth 2.0** | **Authorization**: delegated access to resources without sharing passwords | Access token (+ refresh token) |
| **OIDC (OpenID Connect)** | **Authentication**: identity layer built on top of OAuth 2.0 | ID token (a JWT) + access token |

### Roles
- **Resource Owner**: the user.
- **Client**: the app requesting access (web app, mobile app, backend service).
- **Authorization Server (IdP)**: authenticates the user and issues tokens (Keycloak, Auth0, Okta, Cognito, Entra ID).
- **Resource Server**: the API that validates the access token.

### Authorization Code Flow + PKCE (recommended for web/mobile/SPA)

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant C as Client App
    participant AS as Authorization Server
    participant RS as Resource Server (API)

    U->>C: Click "Login"
    C->>AS: /authorize (client_id, redirect_uri, scope, state, code_challenge)
    AS->>U: Login + consent screen
    U->>AS: Credentials / consent
    AS->>C: Redirect with authorization code
    C->>AS: /token (code, code_verifier)
    AS->>C: access_token + id_token + refresh_token
    C->>RS: API call with Authorization: Bearer access_token
    RS->>RS: Validate token (signature, exp, aud, scope)
    RS->>C: Protected resource
```

### Grant types

| Grant | Use case | Notes |
|---|---|---|
| **Authorization Code + PKCE** | Web, SPA, mobile | Default choice. PKCE prevents code interception |
| **Client Credentials** | Machine-to-machine (service A calls service B) | No user involved |
| **Device Code** | TVs, CLIs, IoT | User approves on a second device |
| **Refresh Token** | Get a new access token silently | Rotate on use |
| ~~Implicit~~ | Legacy SPA | **Deprecated**; tokens leak via URL |
| ~~Password (ROPC)~~ | Legacy | **Deprecated**; the client sees the password |

### Key concepts
- **Scopes**: coarse permissions requested by the client (`read:orders`, `openid`, `profile`).
- **Access token**: short-lived (5-15 min), sent to APIs.
- **Refresh token**: long-lived, stored securely, rotated, revocable.
- **ID token (OIDC)**: proves *who* the user is; consumed by the client, **never sent to APIs**.
- **`state` parameter**: CSRF protection. **PKCE**: protects public clients.
- **Discovery**: `/.well-known/openid-configuration` and `/jwks.json` publish endpoints and public keys.

### Common pitfalls
- Using the ID token as an API credential.
- Storing tokens in `localStorage` (XSS risk). Prefer `HttpOnly` secure cookies or the BFF pattern.
- Not validating `aud`, `iss`, `exp`, and redirect URIs strictly.
- Long-lived access tokens with no revocation path.

---

## 2. JWT

A **JSON Web Token** is a compact, signed (optionally encrypted) token carrying claims. It enables **stateless authentication**: the server verifies the signature and needs no session lookup.

```
header.payload.signature
```

```json
// Header
{ "alg": "RS256", "typ": "JWT", "kid": "key-2026-01" }

// Payload (claims)
{
  "iss": "https://auth.example.com",
  "sub": "user-42",
  "aud": "orders-api",
  "exp": 1767225600,
  "iat": 1767224700,
  "scope": "read:orders write:orders",
  "roles": ["customer"]
}
```

### Stateless vs session-based

| | Session (stateful) | JWT (stateless) |
|---|---|---|
| Server storage | Session store (Redis/DB) | None |
| Scaling | Needs a shared store or sticky sessions | Any instance can verify |
| Revocation | Easy (delete session) | **Hard** until expiry |
| Size | Small cookie | Larger (carried on every request) |

### Signing algorithms

| Algorithm | Type | When to use |
|---|---|---|
| **HS256** | Symmetric (shared secret) | Single service. Anyone who can verify can also forge |
| **RS256 / ES256** | Asymmetric (private signs, public verifies) | Multi-service. Publish the public key via JWKS |

### Validation checklist
1. Verify the **signature** with a key chosen by `kid` (from a trusted JWKS).
2. **Pin the allowed algorithm**; reject `alg: none` and algorithm-confusion attacks.
3. Check `exp`, `nbf`, `iss`, `aud`.
4. Check scopes/roles for the requested action.

### Revocation strategies
- Short expiry (5-15 min) plus refresh token rotation.
- Denylist of `jti` (token ID) in Redis until expiry.
- Key rotation for mass invalidation.
- Token introspection (RFC 7662) for opaque tokens, at the cost of a network call.

### Best practices
- Never put secrets or PII in the payload; JWTs are **encoded, not encrypted**.
- Keep tokens small. Use short lifetimes. Rotate signing keys.
- Use opaque tokens when immediate revocation matters more than statelessness.

---

## 3. RBAC / ABAC

Access control decides **what an authenticated identity can do**.

### RBAC: Role-Based Access Control
Permissions are attached to **roles**; users are assigned roles.

```
User --> Role --> Permission --> Resource
alice --> editor --> orders:update
```

| Pros | Cons |
|---|---|
| Simple, auditable, easy to reason about | **Role explosion** when rules get fine-grained |
| Maps well to org structure | Cannot express context (time, owner, location) |

### ABAC: Attribute-Based Access Control
Decisions are computed from **attributes** of the subject, resource, action, and environment, evaluated against policies.

```
ALLOW if
  subject.department == resource.department
  AND action == "read"
  AND environment.time BETWEEN 09:00 AND 18:00
  AND subject.clearance >= resource.classification
```

| Pros | Cons |
|---|---|
| Fine-grained and context-aware | Harder to audit and debug |
| Fewer policies than roles at scale | Needs a policy engine and good attribute data |

### Comparison

| | RBAC | ABAC | ReBAC (relationship-based) |
|---|---|---|---|
| Based on | Role | Attributes | Graph of relationships (Google Zanzibar, SpiceDB, OpenFGA) |
| Granularity | Coarse | Fine | Fine ("editor of this document") |
| Example | `admin` can delete | Doctor reads patients in own ward | Members of a folder's owning team can edit its files |

### Architecture: PDP / PEP

```mermaid
flowchart LR
    R[Request] --> PEP[Policy Enforcement Point<br/>API gateway / service middleware]
    PEP -->|"who, what, context?"| PDP[Policy Decision Point<br/>OPA / Cedar / OpenFGA]
    PDP --> PIP[(Policy Information Point<br/>attributes, roles, relations)]
    PDP -->|allow / deny| PEP
    PEP --> S[Service]
```

- Keep **policy as code** (Open Policy Agent / Rego, AWS Cedar), versioned and tested.
- Enforce at the gateway for coarse checks and **in the service** for resource-level checks.
- **Principle of least privilege**; deny by default.
- Hybrid is common: RBAC for broad roles, ABAC for exceptions and context.

---

## 4. mTLS

**Mutual TLS**: in normal TLS only the *server* proves its identity. In **mTLS** both client and server present certificates, so each side authenticates the other. It is the foundation of **service-to-service security**.

```mermaid
sequenceDiagram
    participant A as Service A (client)
    participant B as Service B (server)
    A->>B: ClientHello
    B->>A: ServerHello + Server certificate + CertificateRequest
    A->>A: Verify B's cert against trusted CA
    A->>B: Client certificate + key exchange
    B->>B: Verify A's cert against trusted CA
    A-->>B: Encrypted channel established (both identities verified)
```

### What it gives you
- **Encryption in transit** between services.
- **Strong workload identity** (not just IP-based trust).
- **Authorization input**: policies like "only `payments` may call `ledger`".

### Operating mTLS at scale

| Concern | Approach |
|---|---|
| Certificate issuance | Internal CA (Vault PKI, AWS Private CA, cert-manager, SPIFFE/SPIRE) |
| Identity format | **SPIFFE ID**, e.g. `spiffe://prod/ns/payments/sa/api` |
| Rotation | Short-lived certs (hours/days), automated rotation |
| Where to terminate | **Service mesh sidecar** (Istio, Linkerd) so apps need no TLS code |
| Revocation | Prefer short lifetimes over CRL/OCSP |

```mermaid
flowchart LR
    subgraph Pod A
      A[App A] <--> PA[Sidecar proxy]
    end
    subgraph Pod B
      PB[Sidecar proxy] <--> B[App B]
    end
    PA <-->|mTLS| PB
    CA[(Mesh CA / SPIRE)] -.issues certs.-> PA
    CA -.issues certs.-> PB
```

**Pitfalls:** expired certs causing outages (monitor expiry), long-lived certs, trusting any cert from a shared CA with no authorization policy, and no plan for non-mesh workloads.

---

## 5. Secrets Management

**Secrets**: DB passwords, API keys, tokens, private keys, certificates. They must never live in source code, images, or plain environment files.

### Requirements
- Centralized, **encrypted at rest and in transit**.
- **Access control and audit log** for every read.
- **Rotation** (automatic) and **versioning**.
- **Short-lived / dynamic** credentials where possible.

### Tools

| Tool | Highlights |
|---|---|
| **HashiCorp Vault** | KV store, **dynamic secrets** (DB creds with a TTL), PKI, transit encryption (encryption-as-a-service), leases and revocation, multi-cloud |
| **AWS Secrets Manager** | Managed, native rotation for RDS and others via Lambda, IAM-based access, KMS encryption, cross-region replication |
| **AWS SSM Parameter Store** | Cheaper, simple config and secrets, less rotation tooling |
| **Azure Key Vault / GCP Secret Manager** | Cloud-native equivalents |
| **Kubernetes Secrets** | Only base64 by default; enable encryption at rest and use External Secrets / CSI driver |

### Dynamic secrets (Vault)

```mermaid
sequenceDiagram
    participant App
    participant Vault
    participant DB
    App->>Vault: Authenticate (K8s SA / IAM role)
    Vault->>App: Vault token (short TTL)
    App->>Vault: Request DB credentials
    Vault->>DB: CREATE USER tmp_xyz (TTL 1h)
    Vault->>App: username/password (leased)
    App->>DB: Connect with tmp_xyz
    Note over Vault,DB: Lease expires -> user auto-dropped
```

### Best practices
- Authenticate workloads by **identity** (IAM role, Kubernetes service account), not by another static secret ("secret zero" problem).
- Inject at runtime (sidecar, CSI driver, SDK), not at build time.
- Rotate regularly; design apps to **reload secrets without restart**.
- Scan repos for leaks (gitleaks, trufflehog) and use pre-commit hooks.
- Separate secrets per environment and per service; apply least privilege.
- Use **envelope encryption** with a KMS: data keys encrypt data, a master key encrypts the data keys.

---

## 6. Zero Trust

> **"Never trust, always verify."** No user, device, or service is trusted because of its network location.

The traditional **perimeter (castle-and-moat)** model trusts everything inside the network, so one breach lets an attacker move laterally. Zero Trust assumes the network is already hostile.

### Core principles
1. **Verify explicitly**: authenticate and authorize every request using identity, device posture, location, and risk.
2. **Least privilege**: just-in-time, just-enough access.
3. **Assume breach**: segment, encrypt everything, monitor continuously.

```mermaid
flowchart LR
    U[User + Device] -->|identity + device posture| PEP[Policy Enforcement Point<br/>ZTNA / identity-aware proxy]
    PEP <--> PDP[Policy Engine<br/>IdP + risk + context]
    PEP -->|per-request, per-resource access| APP[App / Service]
    APP -->|mTLS + authZ| DB[(Data)]
    SIEM[Logging & Analytics] -.continuous monitoring.-> PDP
```

### Building blocks (maps to earlier sections)

| Pillar | Implementation |
|---|---|
| Strong identity | OIDC + MFA / passkeys, SSO |
| Device trust | MDM, posture checks, certificate-bound devices |
| Service identity | mTLS, SPIFFE |
| Fine-grained authorization | RBAC / ABAC, policy as code |
| Micro-segmentation | Network policies, security groups, service mesh authZ |
| Secrets & keys | Vault / Secrets Manager, short-lived creds |
| Visibility | Centralized logs, traces, anomaly detection |

**Traditional VPN vs Zero Trust:** a VPN grants broad network access once connected; ZTNA grants access to a **specific app** per session after verifying identity and context. See also [`VPN/traditional-vpn-vs-zero-trust.md`](../VPN/traditional-vpn-vs-zero-trust.md).

---

# Part B: Observability

> **Observability** is the ability to understand a system's internal state from its external outputs. The three pillars are **logs**, **metrics**, and **traces**. **Monitoring** tells you *that* something is wrong; observability helps you ask *why*.

| Pillar | Answers | Cost / cardinality | Tools |
|---|---|---|---|
| **Metrics** | *Is something wrong? How much?* | Low | Prometheus, Grafana |
| **Logs** | *What happened in detail?* | High volume | ELK / OpenSearch, Loki |
| **Traces** | *Where in the request path? Which service is slow?* | Medium (sampled) | OpenTelemetry, Jaeger, Tempo |

## 7. Distributed Tracing (OpenTelemetry)

In microservices, one user request fans out across many services. A **trace** reconstructs that journey.

### Concepts
- **Trace**: the end-to-end record of a request, identified by a `trace_id`.
- **Span**: one unit of work (an HTTP call, DB query) with start time, duration, attributes, status.
- **Parent/child spans** form a tree/waterfall.
- **Context propagation**: `trace_id` and `span_id` travel across process boundaries in headers, using the W3C **`traceparent`** header:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ver  trace-id (128-bit)               span-id (64-bit)  flags
```

```mermaid
gantt
    title Trace 4bf92f35... (waterfall)
    dateFormat  X
    axisFormat %L ms
    section API Gateway
    GET /checkout        :0, 480
    section Order Service
    createOrder          :20, 400
    section Inventory
    reserveStock         :40, 120
    section Payment
    chargeCard           :170, 230
    section DB
    INSERT order         :410, 60
```

### OpenTelemetry (OTel)
A vendor-neutral, CNCF standard for **traces, metrics, and logs**: APIs, SDKs, auto-instrumentation, and the **Collector**.

```mermaid
flowchart LR
    A[Service + OTel SDK] -->|OTLP| C[OTel Collector<br/>receive, process, export]
    B[Service + OTel SDK] -->|OTLP| C
    C --> J[Jaeger / Tempo]
    C --> P[Prometheus]
    C --> L[OpenSearch / Loki]
```

### Sampling

| Strategy | How | Trade-off |
|---|---|---|
| **Head-based** | Decide at the trace start (e.g. 5%) | Cheap, but may drop the interesting traces |
| **Tail-based** | Decide after the trace completes (keep errors/slow) | Better signal, needs buffering in the Collector |

### Best practices
- Propagate context through **async boundaries** too (Kafka headers, queues).
- Add meaningful attributes (`user.tier`, `order.id`) but avoid PII.
- Put `trace_id` in logs to link logs and traces.
- Use semantic conventions for consistent attribute names.

---

## 8. Centralized Logging (ELK / OpenSearch)

Containers are ephemeral and services are many, so logs must be shipped to a central, searchable store.

### Pipeline

```mermaid
flowchart LR
    S1[Service logs<br/>stdout / files] --> AG[Agent<br/>Filebeat / Fluent Bit / Fluentd]
    S2[Service logs] --> AG
    AG --> Q[(Kafka buffer<br/>optional)]
    Q --> LS[Logstash / Ingest pipeline<br/>parse, enrich, filter]
    LS --> ES[(Elasticsearch / OpenSearch<br/>indexed, sharded)]
    ES --> K[Kibana / OpenSearch Dashboards]
    ES --> AL[Alerting]
```

| Component | Role |
|---|---|
| **Beats / Fluent Bit** | Lightweight collectors on each node |
| **Kafka** | Buffer for spikes and back-pressure; decouples ingestion |
| **Logstash / Fluentd** | Parse, enrich, transform |
| **Elasticsearch / OpenSearch** | Distributed inverted-index search engine |
| **Kibana / Dashboards** | Search, visualization |
| **Loki** (alternative) | Indexes only labels, so it is cheaper for logs at scale |

### Structured logging
Use JSON with consistent fields so logs are queryable:

```json
{
  "timestamp": "2026-12-31T14:56:55Z",
  "level": "ERROR",
  "service": "payment-service",
  "env": "prod",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "message": "card charge failed",
  "order_id": "o-123",
  "error_code": "CARD_DECLINED"
}
```

### Operational concerns
- **Index lifecycle management (ILM)**: hot -> warm -> cold -> delete. Time-based indices (`logs-2026.12.31`).
- **Retention and cost**: logs are the most expensive pillar; sample debug logs and set retention per compliance needs.
- **Security**: **never log secrets, tokens, or PII**; mask sensitive fields. Restrict access and keep audit logs immutable.
- **Correlation IDs**: attach `request_id` / `trace_id` to every line.
- **Shard sizing**: avoid too many small shards; aim for roughly 10-50 GB per shard.

---

## 9. Metrics & Alerting (Prometheus, Grafana)

**Metrics** are numeric time series: cheap to store, ideal for dashboards and alerts.

### Prometheus architecture

```mermaid
flowchart LR
    T1[Service /metrics] --> P[Prometheus Server<br/>scrape + TSDB + PromQL]
    T2[Node exporter] --> P
    SD[Service discovery<br/>K8s / Consul] -.targets.-> P
    PG[Pushgateway<br/>short-lived jobs] --> P
    P --> AM[Alertmanager<br/>group, dedupe, route, silence]
    AM --> N[Slack / PagerDuty / Email]
    P --> G[Grafana dashboards]
```

- **Pull model**: Prometheus scrapes `/metrics` on an interval. Use the Pushgateway only for batch jobs.
- Scaling and long-term storage: federation, **Thanos / Cortex / Mimir**, remote write.

### Metric types

| Type | Meaning | Example |
|---|---|---|
| **Counter** | Only goes up | `http_requests_total` |
| **Gauge** | Goes up and down | `memory_usage_bytes`, `queue_depth` |
| **Histogram** | Distribution in buckets (enables percentiles) | `http_request_duration_seconds` |
| **Summary** | Client-side quantiles | Less aggregatable than histograms |

### Frameworks for choosing metrics

| Method | Signals | Best for |
|---|---|---|
| **RED** | **R**ate, **E**rrors, **D**uration | Request-driven services |
| **USE** | **U**tilization, **S**aturation, **E**rrors | Resources (CPU, disk, network) |
| **Four Golden Signals** (Google SRE) | Latency, Traffic, Errors, Saturation | Any user-facing system |

### PromQL examples

```promql
# Request rate per service
sum by (service) (rate(http_requests_total[5m]))

# Error ratio
sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))

# p99 latency
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

### Alerting rule

```yaml
groups:
- name: api
  rules:
  - alert: HighErrorRate
    expr: |
      sum(rate(http_requests_total{status=~"5.."}[5m]))
        / sum(rate(http_requests_total[5m])) > 0.05
    for: 10m
    labels: { severity: page }
    annotations:
      summary: "5xx error ratio above 5% for 10 minutes"
      runbook: "https://wiki.example.com/runbooks/high-error-rate"
```

### Alerting best practices
- **Alert on symptoms** (user-visible: errors, latency), not causes (CPU at 80%).
- Every alert must be **actionable** and link to a **runbook**. Otherwise it is noise and causes alert fatigue.
- Use `for:` durations to avoid flapping; group, dedupe, and route by severity (page vs ticket).
- Prefer **burn-rate alerts** tied to SLOs (see next section).
- **Cardinality**: never use unbounded values (user ID, request ID) as labels. They explode the time-series count.
- Grafana: build dashboards by service (RED), link them to traces and logs, and keep dashboards as code.

---

## 10. SLI / SLO / SLA

Reliability must be **measured and agreed**, not assumed.

| Term | Definition | Example |
|---|---|---|
| **SLI** (Indicator) | A **measured** quantity of service behavior | % of requests that return non-5xx in under 300 ms |
| **SLO** (Objective) | An internal **target** for an SLI over a window | 99.9% of requests are good over 30 days |
| **SLA** (Agreement) | A **contract** with customers, with consequences (credits/penalties) | 99.5% uptime or a 10% service credit |

```mermaid
flowchart LR
    SLI[SLI<br/>what we measure] --> SLO[SLO<br/>what we aim for] --> SLA[SLA<br/>what we promise]
```

> Rule of thumb: **SLA is looser than SLO** (SLO 99.9% leaves a buffer for an SLA of 99.5%).

### Common SLIs
- **Availability**: good requests / total requests.
- **Latency**: proportion of requests faster than a threshold (use percentiles p95/p99, never averages).
- **Error rate**, **throughput**, **freshness** (data pipelines), **durability** (storage).

### Availability and downtime budget

| Availability | Downtime / year | Downtime / 30 days |
|---|---|---|
| 99% | 3.65 days | 7.2 hours |
| 99.9% ("three nines") | 8.76 hours | 43.2 minutes |
| 99.95% | 4.38 hours | 21.6 minutes |
| 99.99% ("four nines") | 52.6 minutes | 4.3 minutes |
| 99.999% | 5.26 minutes | 26 seconds |

### Error budget
```
Error budget = 100% - SLO
SLO 99.9%  ->  0.1% of requests may fail  (~43 min / 30 days)
```
- Budget remaining: **ship features faster**.
- Budget exhausted: **freeze risky releases**, focus on reliability.
- It turns the reliability-vs-velocity debate into data.

### Burn-rate alerting
**Burn rate** = how fast the budget is consumed (1 = exactly on budget for the window).

| Alert | Burn rate | Windows | Action |
|---|---|---|---|
| Fast burn | 14.4x | 1h and 5m | Page |
| Slow burn | 6x | 6h and 30m | Page / ticket |
| Slower burn | 1x | 3d and 6h | Ticket |

Multi-window, multi-burn-rate alerts catch both sudden outages and slow leaks with few false alarms.

**Availability of chained services** multiplies: two dependencies at 99.9% each yield about 99.8% combined. Dependencies cap your achievable SLO.

---

# Wrap-up

## 11. How It All Fits Together

```mermaid
flowchart TB
    User --> GW[API Gateway<br/>OIDC / JWT validation, rate limit]
    GW -->|mTLS| S1[Order Service]
    S1 -->|mTLS + authZ policy| S2[Payment Service]
    S1 & S2 -.fetch secrets.-> V[(Vault / Secrets Manager)]
    GW & S1 & S2 -.OTLP.-> OC[OTel Collector]
    OC --> TR[Traces: Jaeger/Tempo]
    OC --> MT[Metrics: Prometheus]
    OC --> LG[Logs: OpenSearch]
    MT --> GF[Grafana + Alertmanager]
    TR --> GF
    LG --> GF
    GF --> SLO[SLO dashboards & burn-rate alerts]
```

| Layer | Security | Observability |
|---|---|---|
| Edge | OAuth/OIDC, JWT validation, WAF, rate limits | Access logs, RED metrics |
| Service-to-service | mTLS, authZ policies | Trace propagation, golden signals |
| Data | Encryption, secrets rotation | Query latency, audit logs |
| Operations | Zero Trust, least privilege | SLOs, alerts, runbooks |

Security events (failed logins, denied authZ, cert errors) should flow into the same observability stack and feed a SIEM.

---

## 12. Interview Q&A

**Q1. OAuth 2.0 vs OIDC?**
OAuth 2.0 is for *authorization* (delegated access via access tokens). OIDC adds *authentication* on top, issuing an ID token (JWT) that says who the user is.

**Q2. How do you revoke a JWT?**
They are stateless, so revocation is hard. Use short lifetimes plus refresh token rotation, a `jti` denylist in Redis, key rotation for mass invalidation, or opaque tokens with introspection when instant revocation is required.

**Q3. Where would you store tokens in a SPA?**
Avoid `localStorage` (XSS). Prefer `HttpOnly; Secure; SameSite` cookies through a Backend-for-Frontend, keeping tokens off the browser.

**Q4. RBAC vs ABAC, and when to choose which?**
RBAC is simple and fits stable job functions. ABAC is needed for context-dependent or resource-specific rules and avoids role explosion. Many systems use RBAC as the base with ABAC or ReBAC for fine-grained rules.

**Q5. Why mTLS between internal services?**
It gives encryption and cryptographic service identity, so a compromised network position is not enough to call other services. A service mesh automates certificate issuance, rotation, and enforcement.

**Q6. How do you manage DB credentials safely?**
Store them in Vault or Secrets Manager, authenticate the workload by IAM or service account identity, use dynamic short-lived credentials or automatic rotation, inject at runtime, and audit access.

**Q7. What is Zero Trust?**
Do not grant trust based on network location. Verify identity, device, and context on every request; enforce least privilege; segment; assume breach; monitor continuously.

**Q8. Metrics vs logs vs traces?**
Metrics show *that* something is wrong (aggregates, cheap). Traces show *where* in the request path. Logs show *what exactly* happened. Link them with `trace_id`.

**Q9. Why does Prometheus use pull, and what are the downsides?**
Pull gives central control over targets, easy health detection (`up`), and simple clients. Downsides: short-lived jobs need a Pushgateway, and targets must be reachable by the server.

**Q10. Design alerting for a 99.9% SLO.**
Define the SLI (good requests / total), compute the error budget (0.1%), and use multi-window burn-rate alerts (14.4x over 1h/5m pages; 6x over 6h/30m pages; 1x over 3d tickets) rather than raw thresholds.

**Q11. Difference between SLO and SLA?**
An SLO is an internal reliability goal. An SLA is a customer contract with penalties. SLOs should be stricter than SLAs.

**Q12. What is high cardinality and why is it dangerous?**
Labels with many unique values (user ID, URL with IDs) multiply time series, which blows up memory and cost in Prometheus. Put high-cardinality data in logs or traces instead.

---

## 13. Key Takeaways

- **OAuth 2.0 = authorization, OIDC = authentication.** Use Authorization Code + PKCE; use Client Credentials for service-to-service calls.
- **JWTs are signed, not secret.** Validate signature, `iss`, `aud`, and `exp`; keep them short-lived; plan for revocation.
- **RBAC for simplicity, ABAC/ReBAC for context.** Enforce with policy as code; deny by default.
- **mTLS authenticates both sides** of a connection. Automate certificates with a mesh or SPIFFE and keep them short-lived.
- **Never hard-code secrets.** Use Vault / Secrets Manager, workload identity, dynamic credentials, and rotation.
- **Zero Trust = never trust, always verify.** Identity-centric, least privilege, assume breach.
- **Observability = metrics + logs + traces**, correlated by `trace_id` and built on OpenTelemetry.
- **Log structured JSON, never secrets.** Manage retention and cost with ILM.
- **Alert on symptoms, not causes.** Keep alerts actionable and watch label cardinality.
- **SLI measures, SLO targets, SLA promises.** Use error budgets and burn-rate alerts to balance reliability and velocity.
