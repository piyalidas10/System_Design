# API Management Gateway: API Gateway → BI Service → Downstream Services

> *A complete guide to the API Management (APIM) Gateway — what it is, how it differs from a plain reverse proxy, how a request flows from the client through the gateway and a BI (Business Integration / Logic) service to downstream services and databases, plus security, resilience, caching, observability, deployment and interview Q&A.*

---

## Table of Contents
1. [What is an API Management Gateway?](#1-what-is-an-api-management-gateway)
2. [API Gateway vs API Management](#2-api-gateway-vs-api-management)
3. [End-to-End Architecture](#3-end-to-end-architecture)
4. [Request Lifecycle](#4-request-lifecycle)
5. [Gateway Responsibilities](#5-gateway-responsibilities)
6. [Policy Pipeline (Inbound / Backend / Outbound)](#6-policy-pipeline-inbound--backend--outbound)
7. [Authentication & Authorization](#7-authentication--authorization)
8. [Rate Limiting, Quotas & Throttling](#8-rate-limiting-quotas--throttling)
9. [The BI Service Layer](#9-the-bi-service-layer)
10. [Downstream Calls: Sequential vs Parallel](#10-downstream-calls-sequential-vs-parallel)
11. [Resilience Patterns](#11-resilience-patterns)
12. [Caching](#12-caching)
13. [API Versioning & Lifecycle](#13-api-versioning--lifecycle)
14. [Network & Security Zones](#14-network--security-zones)
15. [Observability](#15-observability)
16. [Deployment Topologies](#16-deployment-topologies)
17. [Gateway Patterns: BFF, Aggregation, Offloading](#17-gateway-patterns-bff-aggregation-offloading)
18. [Product Comparison](#18-product-comparison)
19. [Configuration Examples](#19-configuration-examples)
20. [Common Failure Modes & Troubleshooting](#20-common-failure-modes--troubleshooting)
21. [Pitfalls & Best Practices](#21-pitfalls--best-practices)
22. [System Design Interview Q&A](#22-system-design-interview-qa)
23. [Key Takeaways](#23-key-takeaways)

**See also:** [API Audit & Footprinting](api-audit-and-footprinting.md) — audit logging, security audits, reconnaissance/footprinting, shadow & zombie API discovery.

---

## 1. What is an API Management Gateway?

An **API Management (APIM) Gateway** is the **single, public entry point** for all API traffic. It sits between external clients (web, mobile, partners) and your internal services, and enforces cross-cutting concerns *once*, centrally — instead of re-implementing them in every service.

```mermaid
flowchart LR
    W[Web App] --> GW
    M[Mobile App] --> GW
    P[Partner System] --> GW
    GW{{API Management Gateway<br/>Auth · Rate limit · Routing · Logging}}
    GW --> BI[BI Service]
    BI --> A[Downstream A]
    BI --> B[Downstream B]
    BI --> C[Downstream C]
```

**Core idea:** *"Clients talk to one door. The door checks ID, counts visitors, and points them to the right room."*

---

## 2. API Gateway vs API Management

They are related but not identical.

| Aspect | **API Gateway** (data plane) | **API Management** (control plane + portal) |
|---|---|---|
| Role | Runtime traffic proxy | Governance of the API lifecycle |
| Does | Route, authenticate, throttle, transform, cache | Publish, document, version, onboard developers, monetize, analytics |
| Runs | Per request | Admin / design time |
| Examples | Envoy, Kong runtime, NGINX | Azure APIM, Apigee, Kong Konnect, IBM API Connect |

```mermaid
flowchart TB
    subgraph CP[Control Plane - API Management]
        PORTAL[Developer Portal]
        ADMIN[Admin / Publisher UI]
        POL[Policy Store]
        ANA[Analytics & Billing]
        KEYS[Subscription & Key Management]
    end
    subgraph DP[Data Plane - API Gateway]
        G1[Gateway Node 1]
        G2[Gateway Node 2]
        G3[Gateway Node N]
    end
    ADMIN --> POL
    PORTAL --> KEYS
    POL -- config sync --> DP
    KEYS -- keys sync --> DP
    DP -- metrics/logs --> ANA
    CLIENT[API Consumers] --> DP
    CLIENT -. register / get key .-> PORTAL
```

---

## 3. End-to-End Architecture

```mermaid
flowchart TB
    subgraph Internet[Public Internet]
        C1[Web / Mobile / Partner Clients]
    end

    subgraph Edge[Edge Layer]
        DNS[DNS]
        CDN[CDN / WAF / DDoS Protection]
        LB1[External Load Balancer<br/>TLS termination]
    end

    subgraph GWZone[Gateway Zone - DMZ]
        GW[API Management Gateway<br/>AuthN/Z · Rate limit · Routing · Policies]
        IDP[(Identity Provider<br/>OAuth2 / OIDC)]
        CACHE1[(Gateway Cache)]
    end

    subgraph Private[Private Network - not internet reachable]
        LB2[Internal Load Balancer]
        BI[BI Service<br/>Business rules · Orchestration · Aggregation]
        subgraph DS[Downstream Services]
            SA[Customer Service]
            SB[Account Service]
            SC[Payment Service]
        end
        DBA[(DB A)]
        DBB[(DB B)]
        DBC[(DB C)]
        MQ[[Message Broker]]
    end

    C1 --> DNS --> CDN --> LB1 --> GW
    GW <--> IDP
    GW <--> CACHE1
    GW --> LB2 --> BI
    BI --> SA --> DBA
    BI --> SB --> DBB
    BI --> SC --> DBC
    BI -.async events.-> MQ

    GW -.logs/metrics/traces.-> OBS[(Observability Stack)]
    BI -.logs/metrics/traces.-> OBS
```

### Layer responsibilities
| Layer | Responsibility | Should NOT do |
|---|---|---|
| **CDN / WAF** | Cache static, block attacks (OWASP Top 10, bots) | Business logic |
| **Load Balancer** | Distribute traffic, health checks, TLS | Auth decisions |
| **API Gateway** | Edge security, routing, throttling, protocol translation | Complex business logic, DB access |
| **BI Service** | Business rules, orchestration, aggregation | Public exposure, edge auth |
| **Downstream services** | Own domain logic and own data | Know about external clients |
| **Databases** | Persist domain data (one per service) | Be shared across services |

---

## 4. Request Lifecycle

**Example:** `GET https://api.company.com/v1/customers/42/summary`

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GW as API Gateway
    participant IDP as Identity Provider
    participant BI as BI Service
    participant A as Customer Svc
    participant B as Account Svc
    participant P as Payment Svc

    C->>GW: GET /v1/customers/42/summary (Bearer JWT)
    GW->>GW: TLS terminate, validate JWT signature/expiry
    GW->>IDP: (if needed) fetch JWKS / introspect token
    IDP-->>GW: keys / token active
    GW->>GW: Check subscription key, rate limit, IP rules
    GW->>GW: Cache lookup (miss)
    GW->>BI: Forward + X-Correlation-Id + user claims
    par Parallel calls
        BI->>A: GET /customers/42
        BI->>B: GET /accounts?customerId=42
        BI->>P: GET /payments?customerId=42
    end
    A-->>BI: profile
    B-->>BI: balances
    P-->>BI: history
    BI->>BI: Aggregate + apply business rules
    BI-->>GW: 200 summary JSON
    GW->>GW: Outbound policy: strip headers, cache store, log
    GW-->>C: 200 OK
```

### Step-by-step
1. **Client** calls the public hostname with a token / API key.
2. **Gateway** terminates TLS, validates identity, enforces policies, applies rate limits.
3. **Gateway** routes to the **BI service** via the private network (often mTLS).
4. **BI service** applies business rules and fans out to downstream services.
5. **Downstream services** read/write their own databases.
6. **BI service** aggregates and shapes the result.
7. **Gateway** applies outbound policies (header cleanup, caching, logging) and returns the response.

---

## 5. Gateway Responsibilities

```mermaid
mindmap
  root((API Gateway))
    Security
      Authentication
      Authorization / scopes
      TLS termination / mTLS
      IP allow/deny
      WAF integration
      Secret/key validation
    Traffic Management
      Routing
      Load balancing
      Rate limiting
      Quotas
      Throttling
      Retry / timeout
      Circuit breaker
    Transformation
      Header rewrite
      Body transform XML to JSON
      Protocol translation REST to gRPC / SOAP
      Request validation
    Performance
      Response caching
      Compression
      Connection pooling
    Observability
      Access logs
      Metrics
      Distributed tracing
      Audit trail
    Governance
      Versioning
      Developer portal
      Subscriptions
      Monetization
```

---

## 6. Policy Pipeline (Inbound / Backend / Outbound)

Most APIM products process each request through ordered **policy stages**:

```mermaid
flowchart LR
    REQ[Request] --> IN
    subgraph IN[Inbound Policies]
        direction TB
        I1[Validate JWT] --> I2[Check subscription key]
        I2 --> I3[Rate limit / quota]
        I3 --> I4[Validate schema]
        I4 --> I5[Rewrite URL / set headers]
        I5 --> I6[Cache lookup]
    end
    IN --> BE
    subgraph BE[Backend Policies]
        direction TB
        B1[Select backend / load balance] --> B2[Timeout + retry]
        B2 --> B3[Circuit breaker]
    end
    BE --> BI[(BI Service)]
    BI --> OUT
    subgraph OUT[Outbound Policies]
        direction TB
        O1[Remove internal headers] --> O2[Transform body]
        O2 --> O3[Cache store]
        O3 --> O4[Add CORS / security headers]
    end
    OUT --> RES[Response]
    BE -. on failure .-> ERR
    IN -. on failure .-> ERR
    subgraph ERR[On-Error Policies]
        E1[Map to standard error JSON]
        E2[Log + alert]
    end
    ERR --> RES
```

> **Order matters:** authenticate **before** rate-limiting by user, and rate-limit **before** expensive validation/routing so rejected traffic is cheap.

---

## 7. Authentication & Authorization

### Common mechanisms
| Mechanism | Use case | Notes |
|---|---|---|
| **API Key / Subscription Key** | Identify the *application*; partner/billing | Not strong auth alone; rotate keys |
| **OAuth 2.0 + JWT** | User/app identity with scopes | Validate signature (JWKS), `exp`, `aud`, `iss` |
| **OpenID Connect** | User login (SSO) | Builds on OAuth2 |
| **mTLS** | Service-to-service, B2B | Client certificates |
| **HMAC signature** | Webhooks, signed requests | Prevents tampering |
| **IP allow-list** | Fixed partners | Weak alone |

### JWT validation at the gateway

```mermaid
sequenceDiagram
    participant C as Client
    participant IDP as Identity Provider
    participant GW as Gateway
    participant BI as BI Service

    C->>IDP: Authenticate (OAuth2 flow)
    IDP-->>C: Access token (JWT)
    C->>GW: Request + Authorization: Bearer JWT
    GW->>GW: Verify signature using cached JWKS
    GW->>GW: Check iss, aud, exp, nbf, scope
    alt Valid
        GW->>BI: Forward + trusted identity headers (sub, roles)
        BI-->>GW: Response
        GW-->>C: 200
    else Invalid / expired
        GW-->>C: 401 Unauthorized
    else Missing scope
        GW-->>C: 403 Forbidden
    end
```

### Defence in depth — don't trust only the edge
- Gateway authenticates the **caller**.
- BI / downstream services should still **authorize** (RBAC/ABAC) and accept requests **only from the gateway** (mTLS, network policy, signed internal token).
- Use **token exchange / on-behalf-of** so downstream services receive a token scoped for them, not the original public token.

---

## 8. Rate Limiting, Quotas & Throttling

| Concept | Meaning | Example |
|---|---|---|
| **Rate limit** | Max requests per short window | 100 req / second per key |
| **Quota** | Max requests per long window | 1M req / month per subscription |
| **Throttling** | Slow or reject on overload | 429 when exceeded |
| **Concurrency limit** | Max in-flight requests | 50 concurrent per backend |

### Algorithms
```mermaid
flowchart LR
    subgraph TB1[Token Bucket]
        T1[Bucket refills at fixed rate] --> T2[Request takes a token] --> T3{Token available?}
        T3 -- yes --> T4[Allow - bursts OK]
        T3 -- no --> T5[429]
    end
    subgraph LB[Leaky Bucket]
        L1[Requests enter queue] --> L2[Drain at constant rate] --> L3[Smooth output]
    end
    subgraph FW[Fixed / Sliding Window]
        F1[Count requests in window] --> F2{count > limit?}
        F2 -- yes --> F3[429]
        F2 -- no --> F4[Allow]
    end
```

### Distributed rate limiting
Multiple gateway nodes must share counters (commonly **Redis** with atomic `INCR` + `EXPIRE` or Lua script).

```mermaid
flowchart LR
    C[Client] --> GWA[Gateway Node A]
    C --> GWB[Gateway Node B]
    GWA <--> R[(Redis counters)]
    GWB <--> R
```

### Response headers
```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1735700000
```

> Limit by the right **key**: API key, user id, IP, tenant, or endpoint. Per-IP alone is unfair behind NAT.

---

## 9. The BI Service Layer

The **BI service** (Business Integration / Business Logic) sits *behind* the gateway and owns **orchestration**.

| Gateway does | BI Service does |
|---|---|
| Who are you? (authN) | What may you see for this business case? (domain authZ) |
| How fast may you call? | Which downstream services are needed? |
| Route to the right API | Call them in the right order / in parallel |
| Generic transformation | Business transformation & aggregation |
| Cache generic responses | Apply business rules, validations, workflows |

```mermaid
flowchart TB
    GW[Gateway] --> CTRL[BI Controller / API layer]
    subgraph BI[BI Service]
        CTRL --> ORCH[Orchestrator]
        ORCH --> RULES[Business Rules Engine]
        ORCH --> CLIENTS[Downstream Clients<br/>timeouts · retries · breakers]
        ORCH --> AGG[Aggregator / Mapper]
    end
    CLIENTS --> A[Service A]
    CLIENTS --> B[Service B]
    CLIENTS --> C[Service C]
    AGG --> CTRL
```

### Why not put orchestration in the gateway?
- Gateways are optimised for **generic, stateless** policies; business logic makes them hard to test, version and scale.
- Business changes would require **gateway redeploys**, risking the shared entry point.
- Separation lets **different teams** own edge security vs domain logic.

### Typical BI responsibilities
- Fan-out / fan-in to multiple services
- Data enrichment & field mapping (DTO → public contract)
- Partial-failure handling (return partial data with warnings)
- Business validation & workflow state
- Anti-corruption layer for legacy systems

---

## 10. Downstream Calls: Sequential vs Parallel

```mermaid
flowchart LR
    subgraph SEQ[Sequential - dependent calls]
        S0[BI] --> S1[Get customer] --> S2[Use customerType to<br/>pick pricing service] --> S3[Get pricing]
    end
    subgraph PAR[Parallel - independent calls]
        P0[BI] --> PA[Customer Svc]
        P0 --> PB[Account Svc]
        P0 --> PC[Payment Svc]
        PA --> PJ[Join / aggregate]
        PB --> PJ
        PC --> PJ
    end
```

| | Sequential | Parallel |
|---|---|---|
| Latency | **Sum** of all calls | **Max** of slowest call |
| Complexity | Low | Higher (join, partial failure) |
| Use when | Output of one feeds the next | Calls are independent |
| Example | A=100ms, B=150ms, C=200ms → **450ms** | → **200ms** |

### Partial failure handling

```mermaid
flowchart TD
    A[Fan-out to A, B, C] --> B{All succeeded?}
    B -- Yes --> C[Return 200 full result]
    B -- No --> D{Is failed service critical?}
    D -- Yes --> E[Return 502/503 error]
    D -- No --> F[Return 200/206 partial data<br/>+ warnings field / fallback]
```

---

## 11. Resilience Patterns

Gateway **and** BI service must both protect themselves from slow or failing dependencies.

| Pattern | Purpose |
|---|---|
| **Timeout** | Never wait forever; set per-hop budgets |
| **Retry with backoff + jitter** | Recover from transient failures (only for idempotent calls) |
| **Circuit breaker** | Stop calling a failing service; fail fast |
| **Bulkhead** | Isolate thread/connection pools per dependency |
| **Fallback** | Return cached/default data on failure |
| **Load shedding** | Reject excess load early to stay healthy |
| **Health checks** | Remove unhealthy instances from rotation |

### Circuit breaker states

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate > threshold
    Open --> HalfOpen: after cool-down timeout
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial call fails
    note right of Open: Calls fail fast / fallback
```

### Timeout budget across hops
The client timeout must be **larger** than gateway timeout, which must be larger than BI's, which exceeds downstream:

```mermaid
flowchart LR
    C[Client 30s] --> G[Gateway 25s] --> B[BI 20s] --> D[Downstream 5s each]
```

> If inner timeouts are longer than outer ones, the outer caller gives up while inner work continues — wasting resources and causing duplicate retries. Retries on non-idempotent calls need an **Idempotency-Key**.

### Retry storm danger
```mermaid
flowchart LR
    A[Client retries x3] --> B[Gateway retries x3] --> C[BI retries x3] --> D[Downstream]
    D --> E[1 request becomes 27 requests!]
```
Retry at **one layer** only (typically closest to the failing dependency) and use retry budgets.

---

## 12. Caching

```mermaid
flowchart TD
    REQ[GET request] --> G{Gateway cache hit?}
    G -- Yes --> R1[Return cached response]
    G -- No --> BI[BI Service]
    BI --> B{BI / Redis cache hit?}
    B -- Yes --> R2[Return cached data]
    B -- No --> DS[Downstream + DB]
    DS --> STORE[Store in caches with TTL]
    STORE --> R3[Return response]
```

| Cache level | Good for | Notes |
|---|---|---|
| **CDN** | Static & public content | Cache-Control headers |
| **Gateway** | Public/read-heavy GETs | Vary by headers/query/user; never cache personalised data under a shared key |
| **BI (Redis)** | Aggregated or expensive results | Invalidate on domain events |
| **Downstream/DB** | Query results | Close to data |

**Rules:** cache only safe methods (`GET`), include user/tenant in cache key for private data, honour `Cache-Control`/`ETag`, set TTLs, and watch for cache stampede.

---

## 13. API Versioning & Lifecycle

| Strategy | Example | Notes |
|---|---|---|
| **URI path** | `/v1/customers` | Most common, explicit |
| **Header** | `Accept: application/vnd.company.v2+json` | Clean URLs, harder to test |
| **Query param** | `/customers?api-version=2024-01` | Used by Azure |

```mermaid
flowchart LR
    D[Design - OpenAPI spec] --> M[Mock & Review]
    M --> P[Publish to Portal]
    P --> S[Subscribers onboard]
    S --> U[Use / Monitor]
    U --> V[New version v2]
    V --> DEP[Deprecate v1<br/>Sunset header]
    DEP --> R[Retire v1]
```

```
Deprecation: true
Sunset: Wed, 31 Dec 2027 23:59:59 GMT
Link: </v2/customers>; rel="successor-version"
```

- Treat the **OpenAPI spec as the contract**; validate requests/responses against it at the gateway.
- Support old and new versions side by side; deprecate with notice and metrics on remaining usage.

---

## 14. Network & Security Zones

```mermaid
flowchart LR
    subgraph Z1[Zone 1: Internet - untrusted]
        U[Clients]
    end
    subgraph Z2[Zone 2: DMZ]
        WAF[WAF / LB]
        GW[API Gateway]
    end
    subgraph Z3[Zone 3: Application - private]
        BI[BI Service]
        DS[Downstream Services]
    end
    subgraph Z4[Zone 4: Data - most restricted]
        DB[(Databases)]
    end
    U -->|HTTPS 443| WAF --> GW
    GW -->|mTLS, allow-list only| BI
    BI -->|mTLS| DS
    DS -->|DB port, app subnet only| DB
```

### Security checklist
- ✅ Only the gateway/WAF has a public IP; BI, downstream and DBs are private.
- ✅ Security groups / NSGs permit **gateway → BI** only on required ports.
- ✅ **mTLS** or signed internal tokens between gateway and BI.
- ✅ Secrets in a vault, not in policy files.
- ✅ Validate input (schema, size limits) to defend against injection and oversized payloads.
- ✅ Strip internal headers on the way out; never leak stack traces.
- ✅ Follow OWASP API Security Top 10 (BOLA, broken auth, excessive data exposure, lack of rate limiting, SSRF, etc.).

---

## 15. Observability

Use a **correlation ID** generated (or accepted) at the gateway and propagated through every hop.

```mermaid
flowchart LR
    C[Client] -- "X-Correlation-Id abc123" --> GW[Gateway]
    GW -- "traceparent + abc123" --> BI[BI Service]
    BI -- "traceparent + abc123" --> A[Svc A]
    BI -- "traceparent + abc123" --> B[Svc B]
    GW & BI & A & B --> LOG[(Central Logs)]
    GW & BI & A & B --> TR[(Tracing: Jaeger / Zipkin / OTel)]
    GW & BI & A & B --> MET[(Metrics: Prometheus)]
```

### The golden signals at the gateway
| Signal | Metric |
|---|---|
| **Latency** | p50/p95/p99 total, gateway overhead vs backend time |
| **Traffic** | Requests/sec per API, per consumer |
| **Errors** | 4xx vs 5xx rate, 429 rate, 401/403 rate |
| **Saturation** | CPU, connections, queue depth, cache hit ratio |

**Also track:** per-consumer usage, top slow endpoints, circuit-breaker state, token validation failures, audit log of who called what.

W3C trace header example:
```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

---

## 16. Deployment Topologies

### A. Centralized gateway
```mermaid
flowchart LR
    C[Clients] --> GW[Single Gateway cluster] --> S1[Svc 1] & S2[Svc 2] & S3[Svc 3]
```
Simple governance, but can become a bottleneck/blast-radius.

### B. Gateway per domain / team (federated)
```mermaid
flowchart LR
    C[Clients] --> EDGE[Edge Gateway]
    EDGE --> GA[Payments Gateway] --> PS[Payment services]
    EDGE --> GB[Accounts Gateway] --> AS[Account services]
```

### C. Multi-region active-active
```mermaid
flowchart TB
    U[Users] --> GDNS[Geo DNS / Global LB]
    GDNS --> R1
    GDNS --> R2
    subgraph R1[Region 1]
        GW1[Gateway cluster] --> BI1[BI] --> D1[(Data)]
    end
    subgraph R2[Region 2]
        GW2[Gateway cluster] --> BI2[BI] --> D2[(Data)]
    end
    D1 <-. replication .-> D2
```

### D. Service mesh alongside gateway
```mermaid
flowchart LR
    C[Client] --> GW[API Gateway<br/>north-south traffic]
    GW --> BI
    subgraph MESH[Service Mesh - east-west traffic]
        BI[BI + sidecar] <--> A[Svc A + sidecar]
        BI <--> B[Svc B + sidecar]
    end
```
- **Gateway** = *north-south* (external → internal).
- **Service mesh** = *east-west* (service ↔ service: mTLS, retries, telemetry).

### Self-hosted vs managed vs hybrid
| Option | Pros | Cons |
|---|---|---|
| **Managed (Azure APIM, AWS API Gateway, Apigee)** | Less ops, autoscale, built-in portal | Cost at scale, vendor lock-in, limits |
| **Self-hosted (Kong, Envoy, NGINX, Tyk)** | Full control, portable | You operate HA, upgrades, scaling |
| **Hybrid (managed control plane + self-hosted gateway)** | Governance + data locality | More moving parts |

---

## 17. Gateway Patterns: BFF, Aggregation, Offloading

### Gateway Routing
One public URL, many backends by path/host/header.
```mermaid
flowchart LR
    C[Client] --> GW{Gateway}
    GW -- /customers/** --> CS[Customer Svc]
    GW -- /orders/** --> OS[Order Svc]
    GW -- /reports/** --> BI[BI Service]
```

### Gateway Aggregation
Gateway (or BI) combines multiple calls into one response → fewer client round-trips.

### Gateway Offloading
Move shared concerns (TLS, auth, rate limit, logging, CORS, compression) out of services.

### Backend for Frontend (BFF)
Different gateways/BI shapes per client type.
```mermaid
flowchart LR
    W[Web] --> BW[Web BFF]
    M[Mobile] --> BM[Mobile BFF]
    P[Partner] --> BP[Partner API]
    BW & BM & BP --> SVC[Shared downstream services]
```

### Protocol translation
```mermaid
flowchart LR
    C[REST / JSON client] --> GW[Gateway] --> G[gRPC service]
    C2[SOAP client] --> GW --> R[REST service]
    C3[WebSocket client] --> GW --> E[Event service]
```

---

## 18. Product Comparison

| Product | Type | Strengths | Notes |
|---|---|---|---|
| **Azure API Management** | Managed | XML policy pipeline, portal, Entra ID integration | Tiers; self-hosted gateway option |
| **AWS API Gateway** | Managed | Serverless, Lambda, usage plans, Cognito | REST / HTTP / WebSocket APIs |
| **Google Apigee** | Managed/hybrid | Enterprise analytics, monetization | Heavier, enterprise-focused |
| **Kong Gateway** | Self-host / SaaS | Plugin ecosystem, Lua/Go, Kubernetes ingress | Open-source core |
| **NGINX / NGINX Plus** | Self-host | Very fast reverse proxy | Fewer APIM features natively |
| **Envoy / Istio / Ambassador** | Self-host | Cloud-native, xDS, mesh integration | Steeper learning curve |
| **Spring Cloud Gateway** | Library | JVM-native, code-level filters | Fits Spring ecosystem |
| **IBM API Connect / MuleSoft / WSO2** | Enterprise | Integration + governance suite | Common in large enterprises |
| **Traefik / Tyk / KrakenD** | Self-host | Lightweight, declarative | Good for Kubernetes / simple needs |

---

## 19. Configuration Examples

### A. Azure APIM policy (XML)
```xml
<policies>
  <inbound>
    <base />
    <validate-jwt header-name="Authorization" failed-validation-httpcode="401">
      <openid-config url="https://login.microsoftonline.com/{tenant}/v2.0/.well-known/openid-configuration" />
      <required-claims>
        <claim name="scp" match="any"><value>customer.read</value></claim>
      </required-claims>
    </validate-jwt>
    <rate-limit-by-key calls="100" renewal-period="60"
                       counter-key="@(context.Request.Headers.GetValueOrDefault("Authorization","").AsJwt()?.Subject)" />
    <set-header name="X-Correlation-Id" exists-action="skip">
      <value>@(Guid.NewGuid().ToString())</value>
    </set-header>
    <cache-lookup vary-by-developer="false" vary-by-developer-groups="false" />
    <set-backend-service base-url="https://bi.internal.company.com" />
  </inbound>
  <backend><forward-request timeout="20" /></backend>
  <outbound>
    <base />
    <cache-store duration="60" />
    <set-header name="X-Powered-By" exists-action="delete" />
  </outbound>
  <on-error><base /></on-error>
</policies>
```

### B. Kong declarative config
```yaml
_format_version: "3.0"
services:
  - name: bi-service
    url: http://bi.internal:8080
    routes:
      - name: customer-summary
        paths: ["/v1/customers"]
        methods: ["GET"]
    plugins:
      - name: jwt
      - name: rate-limiting
        config: { minute: 100, policy: redis, redis_host: redis }
      - name: correlation-id
        config: { header_name: X-Correlation-Id, generator: uuid }
      - name: proxy-cache
        config: { response_code: [200], request_method: [GET], cache_ttl: 60, strategy: memory }
```

### C. NGINX (minimal gateway)
```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

upstream bi_service { server bi1.internal:8080; server bi2.internal:8080; }

server {
  listen 443 ssl;
  server_name api.company.com;

  location /v1/ {
    limit_req zone=api burst=20 nodelay;
    auth_request /auth;                      # delegate to auth service
    proxy_set_header X-Correlation-Id $request_id;
    proxy_connect_timeout 2s;
    proxy_read_timeout 20s;
    proxy_pass http://bi_service;
  }
}
```

### D. BI service fan-out (Node.js, parallel with partial failure)
```javascript
async function getSummary(customerId, ctx) {
  const opts = { headers: { "X-Correlation-Id": ctx.cid }, timeout: 3000 };
  const [profile, accounts, payments] = await Promise.allSettled([
    http.get(`${CUSTOMER_URL}/customers/${customerId}`, opts),
    http.get(`${ACCOUNT_URL}/accounts?customerId=${customerId}`, opts),
    http.get(`${PAYMENT_URL}/payments?customerId=${customerId}`, opts),
  ]);

  if (profile.status === "rejected") throw new BadGateway("customer service failed"); // critical

  return {
    profile: profile.value.data,
    accounts: accounts.status === "fulfilled" ? accounts.value.data : null,
    payments: payments.status === "fulfilled" ? payments.value.data : null,
    warnings: [accounts, payments].filter(r => r.status === "rejected").map(() => "partial data"),
  };
}
```

### E. Standard error format (RFC 7807)
```json
{
  "type": "https://api.company.com/errors/rate-limit",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "Limit of 100 requests per minute exceeded.",
  "instance": "/v1/customers/42/summary",
  "correlationId": "abc123"
}
```

---

## 20. Common Failure Modes & Troubleshooting

| Status | Meaning at gateway | Typical cause | First check |
|---|---|---|---|
| **400** | Bad request | Schema validation failed | Request body vs OpenAPI |
| **401** | Unauthenticated | Missing/expired/invalid token | Token `exp`, `iss`, `aud`, JWKS cache |
| **403** | Forbidden | Missing scope/role, IP blocked, WAF | Claims vs policy |
| **404** | Not found | No matching route / wrong version | Route table, path rewrite |
| **405** | Method not allowed | Method not defined in API | API operations |
| **413** | Payload too large | Body over limit | Max body size policy |
| **429** | Throttled | Rate limit / quota exceeded | Limit key, `Retry-After` |
| **502** | Bad gateway | BI returned invalid response / connection reset | BI logs, TLS, protocol |
| **503** | Unavailable | BI down, circuit open, no healthy instance | Health checks, breaker |
| **504** | Gateway timeout | BI or downstream slower than gateway timeout | Trace slow hop, timeout budget |

### Triage flow

```mermaid
flowchart TD
    A[Client reports error] --> B{Status code?}
    B -- 4xx --> C{401/403?}
    C -- Yes --> D[Check token, scopes, subscription key, IP rules]
    C -- No --> E[Check route, schema, rate limit]
    B -- 5xx --> F{502/503/504?}
    F --> G[Find correlation ID in gateway log]
    G --> H[Gateway log: backend time vs gateway time]
    H --> I{Backend slow or unreachable?}
    I -- Unreachable --> J[Check network rules, DNS, TLS cert, health]
    I -- Slow --> K[Open trace: which downstream / DB is slow?]
    K --> L[Fix query / scale / adjust timeouts / breaker]
```

---

## 21. Pitfalls & Best Practices

| Pitfall | Consequence | Better approach |
|---|---|---|
| Business logic inside gateway policies | Hard to test, tightly coupled, risky deploys | Keep gateway thin; logic in BI |
| Gateway as single point of failure | Total outage | Multiple nodes/zones, autoscaling, health checks |
| Trusting only edge auth | Lateral movement if breached | mTLS + downstream authZ |
| Backends reachable directly | Bypasses all policies | Private network, allow-list gateway only |
| Retries at every layer | Retry storms | Retry at one layer + budgets + idempotency keys |
| Timeouts misaligned | Zombie work, duplicate requests | Decreasing timeout budget per hop |
| No correlation IDs | Impossible debugging | Generate at gateway, propagate everywhere |
| Caching personalised data under shared key | Data leak between users | Vary by user/tenant or don't cache |
| Rate limit by IP only | Unfair to NAT users, bypassable | Limit by key/user/tenant |
| Breaking changes without versioning | Client outages | Version + deprecate with Sunset header |
| Shared database across downstreams | Hidden coupling | Database per service |
| Heavy transformations at the gateway | Latency, CPU | Push to BI or service |

### Best-practice checklist
- ✅ Keep the gateway **thin and stateless**; scale horizontally.
- ✅ **OpenAPI-first**: validate against contract.
- ✅ Standardise **error format**, headers, pagination, versioning.
- ✅ Enforce **TLS 1.2+**, HSTS, security headers.
- ✅ Apply **least privilege** scopes per API.
- ✅ Set **timeouts, circuit breakers, bulkheads** between BI and each downstream.
- ✅ **Automate** config via IaC / GitOps; version-control policies.
- ✅ Load-test the gateway, measuring its own overhead (target low single-digit ms).
- ✅ Alert on 5xx rate, p99 latency, 429 spikes, auth failures, cert expiry.

---

## 22. System Design Interview Q&A

**Q1. What is an API Gateway and why use one?**
A single entry point that centralises cross-cutting concerns — auth, rate limiting, routing, TLS, logging, caching — so clients see one API and services stay focused on business logic.

**Q2. API Gateway vs API Management?**
The gateway is the runtime proxy (data plane). API Management adds the control plane: developer portal, subscriptions/keys, policies, versioning, analytics, monetization.

**Q3. API Gateway vs Load Balancer vs Reverse Proxy?**
A reverse proxy forwards requests; a load balancer distributes them across instances (L4/L7); an API gateway is an L7 reverse proxy plus API-aware features: authN/Z, quotas, transformation, API versioning, and developer onboarding.

**Q4. Why a BI service between the gateway and downstream services?**
To keep business orchestration (fan-out, aggregation, business rules) out of the gateway, letting teams change domain logic independently of edge policies and keeping downstream services hidden from clients.

**Q5. How do you secure the path gateway → BI → downstream?**
Private network, security-group allow-lists, mTLS or signed internal JWTs, token exchange, and authorization checks in each service — not only at the edge.

**Q6. How do you implement rate limiting across many gateway instances?**
Use a shared store (Redis) with atomic counters or token-bucket Lua scripts, keyed by consumer/API key; or approximate local limits with periodic sync for lower latency.

**Q7. A request returns 504 — how do you debug?**
Take the correlation ID, find the gateway log (compare gateway vs backend time), open the distributed trace to find the slow hop (BI, downstream, DB), then check timeouts, saturation, and circuit-breaker state.

**Q8. Sequential vs parallel downstream calls?**
Parallel when independent (latency = slowest call); sequential when one result feeds the next (latency = sum). Handle partial failures and set per-call timeouts.

**Q9. How do you avoid the gateway becoming a bottleneck/SPOF?**
Stateless horizontal scaling behind a load balancer across availability zones, autoscaling, caching, lightweight policies, health checks, and optionally per-domain/federated gateways.

**Q10. How do you version APIs without breaking clients?**
URI or header versioning, additive (backwards-compatible) changes, side-by-side versions, deprecation notices with `Sunset` headers, usage analytics, then retirement.

**Q11. Where should caching happen?**
CDN for public/static, gateway for common GETs, BI/Redis for aggregated data, DB-level for queries. Key by user/tenant for private data; use TTLs and event-driven invalidation.

**Q12. How do you make retries safe?**
Retry only idempotent operations (or use an Idempotency-Key for POST), use exponential backoff with jitter, retry at one layer, and bound with timeouts and retry budgets.

**Q13. Gateway vs service mesh?**
Gateway handles north-south (external) traffic with API management features; the mesh handles east-west (service-to-service) traffic with mTLS, retries and telemetry. They are complementary.

**Q14. What is the BFF pattern?**
A tailored backend/gateway per client type (web, mobile, partner) that shapes data to that client's needs, avoiding one-size-fits-all APIs.

**Q15. How do you handle a downstream outage?**
Timeouts, circuit breaker, fallback to cache/default or partial response, bulkheads to isolate the failure, alerting, and graceful degradation rather than cascading failure.

---

## 23. Key Takeaways

1. The **API Management Gateway is the single front door**: security, throttling, routing, and observability handled once.
2. **Gateway = data plane; API Management = control plane** (portal, keys, policies, analytics).
3. Keep the gateway **thin and stateless**; put **business orchestration in the BI service**.
4. BI **fans out** to downstream services — **parallel** for independence, **sequential** for dependency — and handles **partial failure**.
5. Downstream services and databases live on a **private network**, reachable only via the gateway/BI path.
6. **Defence in depth:** authenticate at the edge, authorize again inside, use mTLS between hops.
7. Apply **timeouts, circuit breakers, bulkheads, and a single retry layer**; make retried writes idempotent.
8. Use **correlation IDs + tracing + golden-signal metrics** to debug across hops.
9. **Version and deprecate** APIs deliberately; OpenAPI is the contract.
10. Design the gateway for **high availability** — it is the front door for everything.

```mermaid
flowchart LR
    C[Client] --> GW[API Gateway<br/>Secure · Throttle · Route]
    GW --> BI[BI Service<br/>Orchestrate · Aggregate]
    BI --> D1[Downstream A] --> DB1[(DB A)]
    BI --> D2[Downstream B] --> DB2[(DB B)]
    BI --> D3[Downstream C] --> DB3[(DB C)]
    BI --> GW --> C
```
