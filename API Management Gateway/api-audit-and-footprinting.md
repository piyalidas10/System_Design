# API Audit & Footprinting

> *How to **audit** an API estate (audit logging, security audits, compliance evidence) and how to understand its **footprint** — both from the attacker's side (reconnaissance / footprinting) and the defender's side (inventory, shadow & zombie API discovery, attack-surface reduction) — in an API Gateway → BI Service → downstream services architecture.*

Related: [API Management Gateway README](README.md)

---

## Table of Contents
1. [Definitions](#1-definitions)
2. [Where Audit & Footprinting Fit in the Architecture](#2-where-audit--footprinting-fit-in-the-architecture)
3. [API Footprinting (Reconnaissance)](#3-api-footprinting-reconnaissance)
4. [Footprinting Techniques & Tools](#4-footprinting-techniques--tools)
5. [Defending Against Footprinting](#5-defending-against-footprinting)
6. [API Footprint Management (Defender Side)](#6-api-footprint-management-defender-side)
7. [Shadow, Zombie & Rogue APIs](#7-shadow-zombie--rogue-apis)
8. [API Audit Logging](#8-api-audit-logging)
9. [Audit Log Pipeline & Tamper-Evidence](#9-audit-log-pipeline--tamper-evidence)
10. [API Security Audit / Assessment](#10-api-security-audit--assessment)
11. [Compliance & Retention](#11-compliance--retention)
12. [Detection: Using Audit Data to Spot Footprinting](#12-detection-using-audit-data-to-spot-footprinting)
13. [Implementation Examples](#13-implementation-examples)
14. [Audit Checklist](#14-audit-checklist)
15. [Pitfalls & Best Practices](#15-pitfalls--best-practices)
16. [Interview Q&A](#16-interview-qa)
17. [Key Takeaways](#17-key-takeaways)

---

## 1. Definitions

| Term | Meaning |
|---|---|
| **API footprinting** | Gathering information about an API — endpoints, versions, parameters, auth scheme, tech stack, error behaviour — usually as the **first phase of an attack** (reconnaissance) or a penetration test. |
| **API footprint (attack surface)** | The total set of API endpoints, methods, parameters, data and credentials exposed to callers. |
| **API audit (logging)** | A **chronological, trustworthy record** of *who* did *what*, *when*, *from where*, and *with what result*. |
| **API audit (assessment)** | A **review** of APIs against security, quality and compliance standards (OWASP API Top 10, PCI-DSS, GDPR, internal policy). |
| **Discovery** | Finding all APIs that actually exist, including undocumented ones. |

```mermaid
flowchart LR
    subgraph Attacker
        FP[Footprinting<br/>learn the API]
    end
    subgraph Defender
        INV[Inventory<br/>know your footprint]
        AUD[Audit<br/>record and review]
        DET[Detect<br/>spot recon]
    end
    FP -- generates traffic --> AUD
    AUD --> DET
    INV --> DET
    DET --> RESP[Block / alert / reduce surface]
```

> **Key idea:** you cannot protect or audit what you do not know exists. Footprinting by the attacker and inventory by the defender are the *same activity* — the question is who completes it first.

---

## 2. Where Audit & Footprinting Fit in the Architecture

```mermaid
flowchart TB
    ATT[Attacker / Scanner] -->|probing| EDGE
    USR[Legitimate Clients] --> EDGE

    subgraph EDGE[Edge: WAF / CDN / LB]
        W1[Bot & scanner detection]
    end
    EDGE --> GW

    subgraph GW[API Management Gateway]
        G1[AuthN / AuthZ]
        G2[Rate limit]
        G3[Schema validation]
        G4[Audit log emitter]
    end

    GW --> BI[BI Service<br/>business audit events]
    BI --> DS[Downstream Services<br/>data-access audit]
    DS --> DB[(Databases<br/>DB audit)]

    G4 --> PIPE[[Log pipeline]]
    BI --> PIPE
    DS --> PIPE
    DB --> PIPE
    PIPE --> SIEM[(SIEM / Immutable Store)]
    SIEM --> ALERT[Alerts / Dashboards / Compliance reports]

    DISC[API Discovery / Inventory scanner] -.compares.-> GW
    DISC -.compares.-> SIEM
```

Audit evidence is collected at **every hop**, tied together by a **correlation ID**:

| Layer | What it audits |
|---|---|
| **WAF / CDN** | Blocked attacks, bot scores, geo/IP |
| **Gateway** | Every request: caller identity, API, method, status, policy decisions |
| **BI service** | Business actions: *"user X approved transfer Y"* |
| **Downstream services** | Domain data access and changes |
| **Database** | Queries / row-level changes (DB audit, CDC) |
| **Admin plane** | Who changed gateway policies, keys, subscriptions |

---

## 3. API Footprinting (Reconnaissance)

Footprinting is typically the **first stage of the API attack chain**.

```mermaid
flowchart LR
    A[1. Footprinting<br/>discover endpoints, versions, tech] --> B[2. Enumeration<br/>params, users, IDs, roles]
    B --> C[3. Vulnerability analysis<br/>BOLA, auth flaws, injection]
    C --> D[4. Exploitation]
    D --> E[5. Data exfiltration / persistence]
```

### What an attacker tries to learn

| Category | Information sought | Where it leaks |
|---|---|---|
| **Endpoints** | Paths, methods, versions (`/v1`, `/v2`, `/internal`) | Docs, JS bundles, mobile apps, Swagger/OpenAPI, Postman collections |
| **Authentication** | Scheme (JWT, API key, OAuth), token location, scopes | `WWW-Authenticate` header, error messages |
| **Technology stack** | Framework, server, language, gateway product | `Server`, `X-Powered-By`, default error pages, stack traces |
| **Parameters / schema** | Field names, types, hidden/admin fields | OpenAPI spec, verbose validation errors, GraphQL introspection |
| **Business logic** | Workflows, ID formats, rate limits | Responses, behaviour under load |
| **Infrastructure** | Hostnames, IPs, cloud provider, internal URLs | DNS, TLS certs, CNAMEs, headers (`Via`, `X-Forwarded-*`) |
| **Credentials** | Keys/tokens in code or traffic | Public GitHub repos, mobile apps, logs, URLs |
| **Environments** | `dev`, `staging`, `test` APIs | Subdomain enumeration, cert transparency |

### Passive vs Active footprinting

```mermaid
flowchart TB
    subgraph PASSIVE[Passive - no direct contact, undetectable]
        P1[Google dorking / search engines]
        P2[GitHub / GitLab code search]
        P3[Certificate transparency logs]
        P4[Public Postman workspaces / SwaggerHub]
        P5[Wayback Machine archives]
        P6[Shodan / Censys]
        P7[Mobile app / JS decompile]
    end
    subgraph ACTIVE[Active - touches the API, detectable]
        A1[Subdomain brute force]
        A2[Endpoint / path fuzzing]
        A3[HTTP method probing OPTIONS]
        A4[Version probing v1..v9]
        A5[Parameter fuzzing]
        A6[Error-message harvesting]
        A7[Header & response analysis]
        A8[GraphQL introspection query]
    end
    PASSIVE --> ACTIVE
```

> **Defender insight:** only **active** footprinting leaves traces in your logs. Passive recon happens on third-party systems — the only defence is not leaking in the first place.

---

## 4. Footprinting Techniques & Tools

### A. Passive techniques

| Technique | Example |
|---|---|
| **Google dorking** | `site:company.com inurl:/api/ filetype:json`, `intitle:"Swagger UI" site:company.com` |
| **Code search** | GitHub: `"api.company.com" api_key`, `"Authorization: Bearer" company` |
| **Cert transparency** | `crt.sh` → `%.company.com` reveals `api-dev`, `api-staging` hosts |
| **DNS** | Subdomain enumeration via passive DNS datasets |
| **Archives** | Wayback Machine for removed docs / old endpoints |
| **Internet scanners** | Shodan/Censys: exposed gateways, admin consoles |
| **Client inspection** | Browser DevTools network tab, decompiled APK/IPA, JS source maps |
| **Public collections** | Postman public workspaces, SwaggerHub |

### B. Active techniques

| Technique | Example / what it reveals |
|---|---|
| **Common doc paths** | `/swagger.json`, `/openapi.json`, `/v3/api-docs`, `/swagger-ui.html`, `/api-docs`, `/redoc`, `/graphql`, `/graphiql` |
| **Admin / ops paths** | `/actuator/*`, `/metrics`, `/health`, `/debug`, `/admin`, `/.env`, `/console` |
| **Method probing** | `OPTIONS /users` → `Allow: GET, POST, PUT, DELETE` |
| **Version probing** | `/v1/users` ok, `/v0/users` or `/beta/users` forgotten & unprotected |
| **Fuzzing** | Wordlists against paths and parameters (`ffuf`, `Kiterunner`, `Arjun`) |
| **Error harvesting** | Send malformed JSON/types to read stack traces, framework names, SQL errors |
| **Header analysis** | `Server: nginx`, `X-Powered-By: Express`, `X-Kong-Proxy-Latency`, `x-amzn-RequestId` → gateway/tech fingerprint |
| **Auth probing** | Differences between `401` vs `403` vs `404` reveal which resources exist |
| **User enumeration** | "User not found" vs "Wrong password" differences |
| **Introspection** | GraphQL `__schema` query dumps full schema |
| **Timing analysis** | Response-time differences reveal valid IDs / caches |

### C. Common tools (for authorized testing)

| Tool | Use |
|---|---|
| **Postman / Insomnia / Bruno** | Manual exploration, collections |
| **Burp Suite / OWASP ZAP** | Intercepting proxy, scanner, API import from OpenAPI |
| **ffuf / Gobuster / Feroxbuster** | Path & parameter fuzzing |
| **Kiterunner** | API-aware route discovery |
| **Arjun** | Hidden parameter discovery |
| **Amass / Subfinder / crt.sh** | Subdomain enumeration |
| **Nmap / httpx / WhatWeb / Wappalyzer** | Service and tech fingerprinting |
| **Shodan / Censys** | Internet-exposed services |
| **GraphQL Voyager / InQL / clairvoyance** | GraphQL schema recon |
| **Nuclei** | Template-based misconfiguration checks |
| **truffleHog / gitleaks** | Secrets in repositories |

> ⚠️ **Only run active footprinting against systems you own or have written authorization to test.** Unauthorised scanning may be illegal.

### D. Example reconnaissance sequence

```mermaid
sequenceDiagram
    participant A as Attacker
    participant G as Public Gateway
    participant S as Third-party sources

    A->>S: crt.sh, GitHub, Wayback (passive)
    S-->>A: api.company.com, api-dev.company.com, /v1 /v2 hints
    A->>G: GET /swagger.json
    G-->>A: 200 full OpenAPI spec (leak!)
    A->>G: OPTIONS /v1/users
    G-->>A: Allow: GET, POST, DELETE
    A->>G: GET /v0/users (old version)
    G-->>A: 200 (no auth - zombie API)
    A->>G: POST /v1/users {bad json}
    G-->>A: 500 + stack trace (framework leak)
    A->>G: GET /v1/users/1 ... /v1/users/2 ...
    G-->>A: 200 for each (BOLA - no ownership check)
```

---

## 5. Defending Against Footprinting

```mermaid
flowchart TD
    A[Reduce what is discoverable] --> A1[Disable public docs / introspection in prod]
    A --> A2[Remove version & tech headers]
    A --> A3[Generic error messages]
    A --> A4[Uniform 401/404 responses]
    B[Make probing costly] --> B1[Rate limiting + quotas]
    B --> B2[Bot / WAF rules]
    B --> B3[Auth required for everything]
    B --> B4[Allow-list routes only]
    C[Detect probing] --> C1[Alert on 404 / 401 spikes]
    C --> C2[Honeypot endpoints]
    C --> C3[Behavioural analytics]
    D[Prevent leakage] --> D1[Secret scanning in CI]
    D --> D2[No internal URLs in public docs]
    D --> D3[Restrict public Postman / Swagger sharing]
```

| Leak | Mitigation at the gateway |
|---|---|
| `/swagger.json`, `/v3/api-docs` public | Block or require auth in prod; publish docs only via developer portal behind login |
| `Server`, `X-Powered-By`, `X-Kong-*`, `Via` headers | Strip in **outbound policy** |
| Stack traces / SQL errors | Global error handler → RFC 7807 generic error + correlation ID |
| `401` vs `404` vs `403` differences | Return identical response for "no access" and "doesn't exist" where appropriate |
| User enumeration on login/reset | Same message and timing for valid/invalid users |
| GraphQL introspection | Disable in prod; use persisted queries; depth/complexity limits |
| `OPTIONS` revealing methods | Restrict to needed methods; return minimal `Allow` |
| Old API versions | Retire or protect with same policies; sunset |
| `/actuator`, `/metrics`, `/debug`, `.env` | Not routable via gateway; internal network only |
| Dev/staging hosts exposed | Separate network, IP allow-list, no public DNS |
| Hardcoded keys in apps/repos | Secret scanning, short-lived tokens, rotation |
| Unbounded sequential IDs | Use UUIDs **plus** object-level authorization (BOLA checks) |

### Allow-list (positive security model)
The strongest defence: the gateway only routes requests that match a **known OpenAPI definition**. Everything else gets a generic reject — which collapses fuzzing and hidden-route discovery.

```mermaid
flowchart LR
    R[Request] --> M{Matches method + path<br/>in OpenAPI allow-list?}
    M -- No --> X[Generic 404 + audit log 'unknown route']
    M -- Yes --> V{Schema valid?}
    V -- No --> Y[400 generic + audit log]
    V -- Yes --> OK[Forward to BI Service]
```

### Honeypots / canary endpoints
Publish fake attractive routes (e.g., `/admin/export`, `/v0/users`, fake API key in a decoy file). **No legitimate client ever calls them**, so any hit is a high-confidence recon/attack signal.

```mermaid
flowchart LR
    S[Scanner] --> H["/api/internal/debug<br/>decoy route"]
    H --> L[Audit log: HIGH severity]
    L --> B[Auto-block IP / token<br/>+ alert SOC]
```

---

## 6. API Footprint Management (Defender Side)

Measure and shrink your own attack surface.

```mermaid
flowchart LR
    D[Discover<br/>all APIs] --> C[Classify<br/>owner, data sensitivity, exposure]
    C --> I[Inventory<br/>central catalogue]
    I --> A[Assess<br/>risk & compliance]
    A --> R[Remediate / retire]
    R --> M[Monitor continuously]
    M --> D
```

### API inventory record (minimum fields)

| Field | Example |
|---|---|
| API name / ID | `customer-summary` |
| Owner / team / on-call | `payments-team@company.com` |
| Environment | prod / staging |
| Base URL & version | `https://api.company.com/v1` |
| Exposure | public / partner / internal |
| Auth type & scopes | OAuth2, `customer.read` |
| Data classification | PII, financial, public |
| Consumers | mobile-app, partner-X |
| Backend (BI → downstream) | BI → Customer Svc → DB-A |
| Spec location | OpenAPI URL in repo |
| Lifecycle state | active / deprecated / sunset date |
| Last audited | 2026-11-01 |
| Traffic (last 30 days) | 1.2M req |

### Sources for discovery

```mermaid
flowchart TB
    subgraph Sources
        S1[API Gateway config / routes]
        S2[OpenAPI specs in Git]
        S3[Traffic logs and traces]
        S4[Network flows / service mesh]
        S5[DNS, cloud LBs, K8s Ingress]
        S6[Code scanning - route annotations]
        S7[External attack-surface scan]
    end
    Sources --> MERGE[Reconcile and de-duplicate]
    MERGE --> CAT[(API Catalogue / Inventory)]
    CAT --> GAP{Seen in traffic but<br/>not in catalogue?}
    GAP -- Yes --> SHADOW[Shadow API - investigate]
    GAP -- No --> OK[Governed]
```

### Footprint metrics (KPIs)

| Metric | Target |
|---|---|
| % of APIs with an owner and spec | 100% |
| Public endpoints without authentication | 0 (except explicit, reviewed) |
| Shadow APIs found per quarter | → 0 |
| Deprecated versions still receiving traffic | trending to 0 |
| Endpoints returning sensitive data without audit logging | 0 |
| Mean time to retire a zombie API | days, not months |

---

## 7. Shadow, Zombie & Rogue APIs

| Type | Definition | Risk | Example |
|---|---|---|---|
| **Shadow API** | In production but **unknown/undocumented** to security & governance | Unmonitored, unpatched | Dev-team endpoint deployed straight to the cluster |
| **Zombie API** | Deprecated/forgotten but **still reachable** | Old vulnerabilities, no auth | `/v1` kept alive after `/v3` launched |
| **Rogue API** | Unauthorised or malicious | Data exfiltration | Test API with prod data copy |
| **Orphan API** | No owner | Nobody fixes it | Team disbanded |
| **Internal exposed** | Meant to be private, reachable publicly | Direct backend access | `/actuator`, direct BI service on public IP |

```mermaid
flowchart TD
    A[Traffic observed at gateway / mesh / LB] --> B{Endpoint in API catalogue?}
    B -- No --> C[Shadow API]
    B -- Yes --> D{Lifecycle = deprecated / retired?}
    D -- Yes, still has traffic --> E[Zombie API]
    D -- No --> F{Has owner + spec + auth?}
    F -- No --> G[Orphan / non-compliant]
    F -- Yes --> H[Governed API]
    C --> R[Register or remove]
    E --> R2[Migrate consumers then decommission]
    G --> R3[Assign owner, add auth and spec]
```

### Decommission flow
```mermaid
flowchart LR
    A[Announce deprecation<br/>Deprecation + Sunset headers] --> B[Monitor remaining callers via audit logs]
    B --> C[Notify top consumers]
    C --> D[Brownout: temporary 410 Gone windows]
    D --> E[Return 410 Gone permanently]
    E --> F[Remove route and backend]
```

---

## 8. API Audit Logging

### The 5 W's of an audit record

| Question | Field |
|---|---|
| **Who** | `user_id`, `client_id`, `api_key_id`, `tenant`, roles |
| **What** | API / operation, method, resource ID, action (`read/create/update/delete`) |
| **When** | UTC timestamp (ms), duration |
| **Where** | Source IP, geo, user-agent, gateway node, environment |
| **Result** | HTTP status, policy decision (allow/deny + reason), error code |
| **How to trace** | `correlation_id`, `trace_id`, `request_id` |

### What to log — and what NOT to log

| ✅ Log | ❌ Never log |
|---|---|
| Authentication success/failure | Passwords, secrets |
| Authorization decisions (allow/deny + policy) | Full tokens (log `jti` / last 4 chars / hash) |
| Access to sensitive resources (PII, financial) | Full card numbers (PAN), CVV |
| Create / update / delete operations | Raw PII in cleartext (mask / tokenize) |
| Admin & config changes (policy, keys, subscriptions) | Entire request/response bodies by default |
| Rate-limit and WAF blocks | Health-check noise (separate stream) |
| Schema-validation failures, unknown routes | Anything that makes the log itself a leak |
| Key creation / rotation / revocation | |

### Sample structured audit record (JSON)

```json
{
  "timestamp": "2026-12-31T14:47:48.187Z",
  "event_type": "api.access",
  "correlation_id": "c0a8-4f2e-9b11",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "environment": "prod",
  "gateway_node": "gw-eu-2",
  "actor": {
    "user_id": "u-42",
    "client_id": "mobile-app",
    "roles": ["customer"],
    "auth_method": "oauth2-jwt",
    "token_id": "jti-9f8a"
  },
  "request": {
    "method": "GET",
    "path": "/v1/customers/42/summary",
    "api": "customer-summary",
    "api_version": "v1",
    "source_ip": "203.0.113.10",
    "user_agent": "Company/5.2 (Android 14)",
    "bytes_in": 412
  },
  "decision": { "result": "ALLOW", "policies": ["jwt", "rate-limit", "schema"] },
  "response": { "status": 200, "latency_ms": 184, "backend_ms": 171, "bytes_out": 2831 },
  "data": { "resource_type": "customer", "resource_id": "42", "classification": "PII" }
}
```

### Audit log vs application log vs access log

| | Access log | Application log | **Audit log** |
|---|---|---|---|
| Purpose | Traffic stats | Debugging | **Accountability / evidence** |
| Audience | Ops | Developers | Security, compliance, legal |
| Integrity | Best effort | Best effort | **Tamper-evident, immutable** |
| Retention | Days | Days–weeks | **Months–years** |
| Completeness | Sampled OK | Sampled OK | **Must not be dropped** |

### Multi-layer audit trail for one request

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Gateway
    participant BI as BI Service
    participant DS as Customer Svc
    participant DB as Database
    participant AL as Audit Store

    C->>GW: GET /v1/customers/42/summary
    GW->>AL: [GW] ALLOW user u-42, api customer-summary, cid=c0a8
    GW->>BI: forward (cid=c0a8)
    BI->>AL: [BI] user u-42 viewed summary for customer 42, cid=c0a8
    BI->>DS: GET /customers/42
    DS->>DB: SELECT ...
    DS->>AL: [DS] read customer 42 (PII), cid=c0a8
    DS-->>BI: data
    BI-->>GW: 200
    GW->>AL: [GW] response 200, 184ms, cid=c0a8
    GW-->>C: 200
```

The shared `correlation_id` lets an investigator reconstruct the entire chain.

---

## 9. Audit Log Pipeline & Tamper-Evidence

```mermaid
flowchart LR
    subgraph Sources
        G[Gateway]
        B[BI]
        D[Downstream]
        DBA[DB audit]
        ADM[Admin / portal actions]
    end
    Sources --> AGENT[Log agent / sidecar<br/>Fluent Bit / OTel Collector]
    AGENT --> Q[[Durable queue<br/>Kafka / Kinesis]]
    Q --> ENR[Enrich + mask PII + sign]
    ENR --> HOT[(Hot store<br/>OpenSearch / Splunk<br/>30-90 days)]
    ENR --> COLD[(Immutable archive<br/>S3 Object Lock WORM<br/>1-7+ years)]
    HOT --> SIEM[SIEM rules + dashboards]
    SIEM --> AL[Alerts / SOC]
    COLD --> AUDITOR[Auditors / legal / forensics]
```

### Design requirements

| Requirement | How |
|---|---|
| **Don't lose events** | Durable queue, retries, back-pressure; audit write must not be best-effort for critical events |
| **Don't slow the API** | Async emission (non-blocking), local buffer |
| **Tamper-evident** | Append-only/WORM storage (S3 Object Lock), hash chaining, digital signatures |
| **Separation of duties** | Admins of the API **cannot** modify/delete audit logs |
| **Time integrity** | NTP-synced clocks, UTC, server-side timestamps |
| **Privacy** | Mask / tokenize PII; encrypt at rest and in transit; role-based access to logs |
| **Queryability** | Index by `correlation_id`, `actor`, `resource`, `time` |
| **Completeness check** | Compare gateway request counts vs audit event counts |

### Hash-chained logs (tamper evidence)

```mermaid
flowchart LR
    E1["Event 1<br/>hash h1 = H(e1)"] --> E2["Event 2<br/>h2 = H(e2 + h1)"] --> E3["Event 3<br/>h3 = H(e3 + h2)"] --> E4["Event 4<br/>h4 = H(e4 + h3)"]
    E2 -. altered .-> X[Chain breaks:<br/>h3, h4 no longer verify]
```

### Fail-open vs fail-closed audit

| Policy | Behaviour | Use for |
|---|---|---|
| **Fail-open** | If audit sink is down, buffer locally and continue | Low-risk reads |
| **Fail-closed** | If audit can't be written, **reject the request** | Payments, admin changes, regulated data |

---

## 10. API Security Audit / Assessment

### Audit lifecycle

```mermaid
flowchart LR
    S[1. Scope<br/>APIs, environments, authorization] --> D[2. Discover<br/>inventory + footprinting]
    D --> A[3. Assess<br/>config, auth, logic, data]
    A --> T[4. Test<br/>DAST, fuzzing, manual pentest]
    T --> R[5. Report<br/>risk-ranked findings]
    R --> F[6. Fix<br/>owners + deadlines]
    F --> V[7. Verify / retest]
    V --> M[8. Monitor continuously]
    M --> D
```

### OWASP API Security Top 10 (2023) audit map

| # | Risk | What the audit checks | Typical evidence |
|---|---|---|---|
| API1 | **Broken Object Level Authorization (BOLA)** | Can user A read/modify user B's object by changing the ID? | Test with two accounts; log `ALLOW` on cross-tenant access |
| API2 | **Broken Authentication** | Weak tokens, no expiry, credential stuffing protections, JWT `alg:none` | Token policy review, login throttling |
| API3 | **Broken Object Property Level Authorization** | Excessive data exposure, mass assignment | Compare response fields vs need; try writing `role`, `isAdmin` |
| API4 | **Unrestricted Resource Consumption** | Rate limits, quotas, payload & pagination limits | Load test; check 429 behaviour |
| API5 | **Broken Function Level Authorization** | Can a normal user call admin endpoints (`DELETE`, `/admin`)? | Role-based test matrix |
| API6 | **Unrestricted Access to Sensitive Business Flows** | Bot abuse of purchase, signup, promo flows | Flow-level rate/bot controls |
| API7 | **Server-Side Request Forgery (SSRF)** | URL-accepting params reaching internal network | Test with internal/metadata URLs |
| API8 | **Security Misconfiguration** | CORS `*`, verbose errors, default creds, missing TLS, debug on | Config review, scanner |
| API9 | **Improper Inventory Management** | Shadow/zombie APIs, old versions, undocumented endpoints, dev exposed | Inventory vs traffic diff (**footprint!**) |
| API10 | **Unsafe Consumption of APIs** | Trusting third-party API data without validation | Review outbound integration validation |

> **API9 is exactly the footprinting problem:** if you can't list your APIs, you can't secure them.

### Audit layers

```mermaid
flowchart TB
    subgraph L1[Design & Governance]
        a1[OpenAPI contract review]
        a2[Threat model]
        a3[Data classification]
    end
    subgraph L2[Gateway & Config]
        b1[Policies: auth, rate-limit, schema]
        b2[TLS / mTLS config]
        b3[Header & error hygiene]
        b4[CORS, allow-lists]
    end
    subgraph L3[Application Logic]
        c1[BOLA / BFLA tests]
        c2[Mass assignment]
        c3[Business-flow abuse]
    end
    subgraph L4[Infrastructure]
        d1[Network zones: backends private?]
        d2[Secrets management]
        d3[Dependency / image scanning]
    end
    subgraph L5[Operations]
        e1[Audit logging coverage]
        e2[Alerting and incident response]
        e3[Key rotation and offboarding]
    end
    L1 --> L2 --> L3 --> L4 --> L5
```

### Finding severity workflow
```mermaid
flowchart LR
    F[Finding] --> S{Severity}
    S -- Critical --> C[Fix within 24-72h + hotfix]
    S -- High --> H[Fix within 7-14 days]
    S -- Medium --> M[Next sprint]
    S -- Low --> L[Backlog / accept with sign-off]
    C & H & M --> RT[Retest and close]
```

---

## 11. Compliance & Retention

| Regulation / standard | API audit relevance | Typical retention |
|---|---|---|
| **PCI-DSS** (Req. 10) | Log all access to cardholder data & admin actions; daily review | 12 months (3 months immediately available) |
| **HIPAA** | Access to PHI, audit controls | 6 years |
| **GDPR** | Accountability, breach detection; log minimisation, right to erasure vs retention | As needed + minimised |
| **SOX** | Financial system change & access trail | ~7 years |
| **SOC 2** | Evidence of access control and monitoring | 1 year typical |
| **ISO 27001 (A.8.15 logging)** | Event logs, protection of log information | Per policy |
| **RBI / PSD2 / local financial rules** | Transaction traceability, strong customer authentication | Per regulator |

> Retention values vary by jurisdiction and policy — confirm with your compliance team.

### Privacy vs audit balance
```mermaid
flowchart LR
    A[Need evidence<br/>who did what] --- B{Balance}
    C[Privacy<br/>data minimisation] --- B
    B --> D[Log identifiers, not payloads]
    B --> E[Mask / tokenize PII]
    B --> F[Encrypt + restrict log access]
    B --> G[Defined retention + deletion]
```

---

## 12. Detection: Using Audit Data to Spot Footprinting

Recon has a recognisable **signature in gateway audit logs**.

| Signal | What it looks like | Likely meaning |
|---|---|---|
| **404 spike** from one IP/token | 500 distinct paths, mostly 404 | Path fuzzing / forced browsing |
| **Many 401/403** across endpoints | Same client hitting many protected routes | Auth probing / access mapping |
| Requests to **doc/admin paths** | `/swagger.json`, `/actuator`, `/.env`, `/graphql` | Doc & config discovery |
| **OPTIONS** / unusual methods | `TRACE`, `PUT` on read-only API | Method enumeration |
| **Version sweep** | `/v0 /v1 /v2 /beta /internal` in sequence | Hunting for zombie APIs |
| **Sequential ID walking** | `/users/1`, `/users/2`, `/users/3`… | BOLA / enumeration |
| **Scanner User-Agents** | `sqlmap`, `Nikto`, `ffuf`, `python-requests`, `Burp` | Automated tooling |
| **Known-bad IPs / Tor / cloud ranges** | Threat-intel match | Anonymised recon |
| **Honeypot hit** | Any call to decoy route | High-confidence malicious |
| **Malformed payload bursts** | Many 400/422/500 with fuzz-like bodies | Parameter fuzzing |
| **Low & slow** | Few requests over days across many IPs | Evasive recon |

```mermaid
flowchart TD
    L[Gateway audit logs] --> P[Stream processing / SIEM rules]
    P --> R1{404 rate > N in 1 min per client?}
    P --> R2{Distinct paths > M per client?}
    P --> R3{Honeypot or doc-path hit?}
    P --> R4{Scanner UA / bad reputation IP?}
    R1 & R2 & R3 & R4 --> SCORE[Risk score]
    SCORE --> T{Score}
    T -- Low --> LOG[Log + dashboard]
    T -- Medium --> CH[CAPTCHA / step-up auth / stricter rate limit]
    T -- High --> BLK[Block token or IP + alert SOC]
    BLK --> IR[Incident response]
```

### Example SIEM-style queries

```sql
-- Path enumeration: many distinct 404 paths from one client in 5 minutes
SELECT client_id, source_ip,
       COUNT(*) AS total,
       COUNT(DISTINCT path) AS distinct_paths
FROM gateway_audit
WHERE status = 404
  AND timestamp > now() - interval '5 minutes'
GROUP BY client_id, source_ip
HAVING COUNT(DISTINCT path) > 50;

-- Hits on sensitive discovery paths
SELECT source_ip, path, COUNT(*)
FROM gateway_audit
WHERE path ~* '(swagger|openapi|api-docs|actuator|\.env|graphql|debug)'
GROUP BY source_ip, path;

-- Sequential ID walking (BOLA attempt)
SELECT actor_user_id, COUNT(DISTINCT resource_id) AS ids_touched
FROM gateway_audit
WHERE api = 'customer-summary' AND status IN (200, 403)
  AND timestamp > now() - interval '10 minutes'
GROUP BY actor_user_id
HAVING COUNT(DISTINCT resource_id) > 100;
```

---

## 13. Implementation Examples

### A. Gateway: hide fingerprints and docs (NGINX)

```nginx
# Remove version/tech headers
server_tokens off;
proxy_hide_header X-Powered-By;
proxy_hide_header Server;
proxy_hide_header X-AspNet-Version;

# Block documentation and ops endpoints from the public gateway
location ~* ^/(swagger|api-docs|v3/api-docs|openapi|actuator|metrics|debug|\.env|graphql-playground) {
    access_log /var/log/nginx/audit_recon.log audit_json;   # keep evidence
    return 404;                                              # same as unknown route
}

# Positive security: only known API prefixes are routed
location /v1/ {
    proxy_pass http://bi_service;
}
location / {
    return 404;
}
```

### B. Azure APIM — strip headers, uniform errors, audit event

```xml
<outbound>
  <base />
  <set-header name="Server" exists-action="delete" />
  <set-header name="X-Powered-By" exists-action="delete" />
  <set-header name="X-AspNet-Version" exists-action="delete" />
</outbound>
<on-error>
  <log-to-eventhub logger-id="audit-logger">@{
    return new JObject(
      new JProperty("ts", DateTime.UtcNow),
      new JProperty("cid", context.RequestId),
      new JProperty("api", context.Api.Name),
      new JProperty("op", context.Operation?.Name),
      new JProperty("ip", context.Request.IpAddress),
      new JProperty("status", context.Response.StatusCode),
      new JProperty("error", context.LastError.Reason)
    ).ToString();
  }</log-to-eventhub>
  <return-response>
    <set-status code="500" reason="Error" />
    <set-header name="Content-Type" exists-action="override"><value>application/problem+json</value></set-header>
    <set-body>@{ return new JObject(new JProperty("title","Request failed"),
                                     new JProperty("correlationId", context.RequestId)).ToString(); }</set-body>
  </return-response>
</on-error>
```

### C. Structured audit middleware (Node.js / Express)

```javascript
const crypto = require("crypto");

function auditMiddleware(auditSink) {
  return (req, res, next) => {
    const start = Date.now();
    const cid = req.header("X-Correlation-Id") || crypto.randomUUID();
    req.cid = cid;
    res.setHeader("X-Correlation-Id", cid);

    res.on("finish", () => {
      auditSink.emit({                       // async, non-blocking (queue)
        timestamp: new Date().toISOString(),
        event_type: "api.access",
        correlation_id: cid,
        actor: { user_id: req.user?.sub, client_id: req.user?.azp, roles: req.user?.roles },
        request: { method: req.method, path: req.route?.path || req.path,
                   source_ip: req.ip, user_agent: req.get("user-agent") },
        response: { status: res.statusCode, latency_ms: Date.now() - start },
        decision: { result: res.statusCode < 400 ? "ALLOW" : "DENY" }
        // NOTE: never include Authorization header or body by default
      });
    });
    next();
  };
}
```

### D. Hash-chained audit writer (Python)

```python
import hashlib, json

class ChainedAuditLog:
    def __init__(self):
        self.prev_hash = "0" * 64

    def append(self, event: dict) -> dict:
        payload = json.dumps(event, sort_keys=True)
        current = hashlib.sha256((payload + self.prev_hash).encode()).hexdigest()
        record = {**event, "prev_hash": self.prev_hash, "hash": current}
        self.prev_hash = current
        return record            # persist to WORM / append-only store

def verify(records):
    prev = "0" * 64
    for r in records:
        body = {k: v for k, v in r.items() if k not in ("hash", "prev_hash")}
        expect = hashlib.sha256((json.dumps(body, sort_keys=True) + prev).encode()).hexdigest()
        if r["prev_hash"] != prev or r["hash"] != expect:
            return False
        prev = r["hash"]
    return True
```

### E. Footprint diff: spec vs observed traffic (Python)

```python
import yaml, re

# Documented operations from OpenAPI
spec = yaml.safe_load(open("openapi.yaml"))
documented = {(m.upper(), p) for p, ops in spec["paths"].items() for m in ops
              if m in ("get", "post", "put", "patch", "delete")}

def normalise(path):                       # /customers/42 -> /customers/{id}
    return re.sub(r"/\d+|/[0-9a-f-]{36}", "/{id}", path)

# Observed from gateway audit logs (method, path)
observed = {(m, normalise(p)) for m, p in load_gateway_logs(days=30)}

documented_norm = {(m, re.sub(r"\{[^}]+\}", "{id}", p)) for m, p in documented}

shadow = observed - documented_norm          # in traffic, not in spec  -> SHADOW APIs
unused = documented_norm - observed          # in spec, no traffic      -> candidates to retire

print("Shadow endpoints:", sorted(shadow))
print("Unused endpoints:", sorted(unused))
```

### F. Honeypot route (Express)

```javascript
app.all(["/admin/export", "/v0/users", "/internal/debug"], (req, res) => {
  audit.emit({ event_type: "honeypot.hit", severity: "HIGH",
               source_ip: req.ip, path: req.path, user_agent: req.get("user-agent") });
  blocklist.add(req.ip, { ttl: 3600 });      // auto-block
  res.status(404).end();                      // look like any unknown route
});
```

### G. S3 Object Lock for immutable audit archive (Terraform)

```hcl
resource "aws_s3_bucket" "audit" {
  bucket              = "company-api-audit-archive"
  object_lock_enabled = true
}

resource "aws_s3_bucket_object_lock_configuration" "audit" {
  bucket = aws_s3_bucket.audit.id
  rule {
    default_retention {
      mode  = "COMPLIANCE"   # cannot be shortened or deleted by anyone, even root
      years = 7
    }
  }
}
```

---

## 14. Audit Checklist

### Footprint / inventory
- [ ] Central API catalogue exists, with owner, spec, data class and lifecycle for every API
- [ ] Inventory reconciled **monthly** against gateway config, traffic logs, DNS, K8s ingress and external scan
- [ ] No shadow / zombie / orphan APIs (or all tracked with remediation date)
- [ ] Old API versions retired or protected identically to current
- [ ] Dev/staging APIs not reachable from the internet
- [ ] Backend (BI, downstream, DB) not directly reachable bypassing the gateway

### Information leakage
- [ ] Swagger/OpenAPI/GraphQL introspection disabled or authenticated in prod
- [ ] `Server`, `X-Powered-By`, gateway-specific headers stripped
- [ ] Generic error responses; no stack traces/SQL errors
- [ ] No secrets in repos, mobile apps, JS bundles, URLs or logs
- [ ] Uniform response for unauthorized vs non-existent resources
- [ ] Public Postman/Swagger collections reviewed

### Controls
- [ ] Every endpoint authenticated unless explicitly approved
- [ ] Object- and function-level authorization tested (BOLA/BFLA)
- [ ] Rate limits, quotas, payload size and pagination limits enforced
- [ ] Positive security model (OpenAPI allow-list) at the gateway
- [ ] TLS 1.2+/mTLS between hops; secrets in a vault

### Audit logging
- [ ] Authentication, authorization decisions, sensitive-data access, writes and admin changes logged
- [ ] Correlation ID propagated across gateway → BI → downstream → DB
- [ ] No secrets/PAN/full tokens/raw PII in logs
- [ ] Logs shipped to a central, access-controlled, **immutable** store
- [ ] Time-synced, UTC, server-generated timestamps
- [ ] Retention matches regulations; deletion process defined
- [ ] Alerts for recon patterns, honeypot hits, auth-failure bursts, policy changes
- [ ] Log completeness verified (gateway request count ≈ audit event count)
- [ ] Incident-response runbook uses audit logs; periodic **audit-log drills**

---

## 15. Pitfalls & Best Practices

| Pitfall | Impact | Better approach |
|---|---|---|
| Treating docs endpoints as harmless | Full API map handed to attackers | Authenticate/hide in prod |
| Logging everything incl. bodies & tokens | Audit log becomes the biggest data leak | Log identifiers; mask/tokenize |
| Audit logs on the same system admins control | Tampering / deletion | Separate account, WORM storage |
| No correlation ID | Cannot reconstruct a request | Generate at gateway; propagate |
| Auditing only the gateway | Misses internal/BI/data actions | Audit at each layer |
| Different error messages for 401/403/404 | Resource enumeration | Uniform responses |
| One-time audit | Drift, new shadow APIs | Continuous discovery & monitoring |
| Sampling audit logs | Missing evidence | Never sample security events |
| Relying on obscurity (hidden URLs) | Fuzzers find them | AuthN/Z + allow-list |
| No owner per API | Nobody fixes findings | Mandatory owner in catalogue |
| Alerts without response plan | Alert fatigue | Runbooks, tiered response |
| Block only by IP | Rotating proxies bypass | Combine token, fingerprint, behaviour |

### Best practices
- ✅ **Inventory first**: discover → classify → catalogue → monitor.
- ✅ **Positive security model**: route only what the OpenAPI spec allows.
- ✅ **Defence in depth**: WAF + gateway + service-level authZ + DB audit.
- ✅ **Minimise disclosure**: strip headers, generic errors, no public docs in prod.
- ✅ **Audit by design**: structured JSON, 5 W's, correlation ID, immutable, retained.
- ✅ **Detect recon**: alert on 404 spikes, doc-path hits, version sweeps, honeypots.
- ✅ **Automate**: spec-vs-traffic diff in CI/CD and scheduled jobs.
- ✅ **Test like an attacker** (authorized): periodic pen-test and footprinting exercises.
- ✅ **Retire aggressively**: deprecate → brownout → 410 → remove.

---

## 16. Interview Q&A

**Q1. What is API footprinting?**
Information gathering about an API — endpoints, versions, parameters, auth scheme, technology stack — typically the first phase of an attack or pentest. It can be passive (public sources) or active (probing the API).

**Q2. How would you reduce an API's footprint?**
Maintain an inventory, remove shadow/zombie APIs, route only OpenAPI-defined paths (allow-list), hide docs/introspection and tech headers in prod, use generic errors, require auth everywhere, and keep backends private.

**Q3. Difference between audit log and access log?**
An access log records traffic for operations; an **audit log** is a tamper-evident, long-retained record of who did what, when, from where and the outcome — built for accountability and compliance.

**Q4. What should an audit record contain?**
Actor identity, action/resource, timestamp (UTC), source IP/user-agent, decision/result, status, latency, and a correlation/trace ID — without secrets or raw sensitive payloads.

**Q5. How do you make audit logs tamper-proof?**
Ship asynchronously to a separate, access-restricted store; use append-only/WORM storage (e.g., S3 Object Lock), hash chaining or signatures, separation of duties, and time-synced timestamps.

**Q6. What are shadow and zombie APIs, and how do you find them?**
Shadow = live but undocumented; zombie = deprecated but still reachable. Find them by diffing the catalogue/OpenAPI specs against observed traffic, gateway/ingress/DNS config, and external attack-surface scans.

**Q7. How can the gateway detect reconnaissance?**
Alerts on 404/401 spikes from one client, many distinct paths, requests to doc/admin paths, version sweeps, scanner user-agents, sequential ID walking, and honeypot hits — then rate-limit, challenge or block.

**Q8. Why is API9 (Improper Inventory Management) critical?**
Unknown or forgotten API versions and environments often lack current security controls, so attackers target them; you can't secure or audit what isn't inventoried.

**Q9. Should the audit write block the API response?**
Normally async (buffered/queued) to protect latency. For high-risk operations (payments, admin changes) use fail-closed — reject if the audit event can't be durably recorded.

**Q10. How do you balance audit logging with privacy (GDPR)?**
Log identifiers and metadata rather than payloads, mask or tokenise PII, encrypt and restrict log access, apply defined retention, and have a lawful basis/documented purpose.

**Q11. What is a honeypot endpoint and why use it?**
A decoy route that legitimate clients never call. Any hit is a high-confidence malicious signal enabling early detection and auto-blocking.

**Q12. How does the BI service participate in auditing?**
It records business-level events (*"user X approved transfer Y"*) with the propagated correlation ID, complementing gateway-level access records and downstream data-access audit.

**Q13. How do you audit across gateway → BI → downstream → DB?**
Propagate a correlation/trace ID through every hop; each layer emits structured events to a common pipeline, allowing end-to-end reconstruction of any request.

**Q14. How often should API audits be done?**
Continuous discovery and monitoring, automated spec-vs-traffic checks per release, and formal security assessments/pentests at least annually or after major changes.

---

## 17. Key Takeaways

1. **Footprinting = learning your API from the outside**; attackers do it first, so defenders must do it **before** them.
2. Only **active** footprinting touches your systems — and therefore **only active** recon is visible in your audit logs.
3. **Inventory is the foundation**: shadow, zombie and orphan APIs are the biggest blind spots (OWASP API9).
4. Shrink the surface: **allow-list routes, hide docs/headers, uniform errors, authenticate everything, keep backends private**.
5. **Audit logs are evidence**: structured, correlation-ID-linked, minimal-PII, immutable, retained per regulation.
6. Audit at **every layer** — WAF, gateway, BI, downstream services, database, admin plane.
7. **Use audit data to detect recon**: 404/401 spikes, doc-path hits, version sweeps, ID walking, honeypots.
8. Make it **continuous and automated**: spec-vs-traffic diffs, scheduled scans, retire APIs on a defined path.

```mermaid
mindmap
  root((API Audit and Footprinting))
    Footprinting
      Passive recon
      Active recon
      Tools
      What leaks
    Defence
      Allow-list routes
      Hide docs and headers
      Generic errors
      Rate limit and WAF
      Honeypots
    Footprint management
      Discovery
      Inventory
      Shadow APIs
      Zombie APIs
      Decommission
    Audit logging
      5 W's
      Correlation ID
      Immutable store
      Retention
      Privacy
    Security audit
      OWASP API Top 10
      Pentest
      Config review
      Compliance
    Detection
      404 spikes
      Doc path hits
      Version sweeps
      SIEM alerts
```
