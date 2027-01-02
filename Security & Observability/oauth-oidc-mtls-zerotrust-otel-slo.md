# OAuth, OIDC, mTLS, Zero Trust, OpenTelemetry & SLO: Reference Guide

> *A diagram-driven reference for six core building blocks of secure, observable systems. Content is synthesized from the primary sources listed in [Sources](#sources): IETF RFCs, OpenID Connect Core 1.0, NIST SP 800-207, OpenTelemetry documentation, and Google's SRE Book / SRE Workbook.*

---

## Table of Contents

**Security**
1. [OAuth 2.0](#1-oauth-20)
2. [OpenID Connect (OIDC)](#2-openid-connect-oidc)
3. [mTLS (Mutual TLS)](#3-mtls-mutual-tls)
4. [Zero Trust](#4-zero-trust)

**Observability & Reliability**
5. [OpenTelemetry](#5-opentelemetry)
6. [SLI, SLO, SLA & Error Budgets](#6-sli-slo-sla--error-budgets)

**Wrap-up**
7. [How They Fit Together](#7-how-they-fit-together)
8. [Quick Comparison Cheat Sheet](#8-quick-comparison-cheat-sheet)
9. [Sources](#sources)

---

# Part A: Security

## 1. OAuth 2.0

**OAuth 2.0 is the industry-standard protocol for *authorization*** ([RFC 6749](https://www.rfc-editor.org/rfc/rfc6749)). It lets an application obtain **limited access** to a resource on behalf of a user (or on its own behalf) **without ever handling the user's password**. It is developed by the IETF OAuth Working Group.

> OAuth 2.0 by itself is **not** an authentication protocol. It says *what an app may do*, not *who the user is*. That is what OIDC adds ([section 2](#2-openid-connect-oidc)).

### 1.1 Roles

| Role | Description | Example |
|---|---|---|
| **Resource Owner** | Entity that grants access to a protected resource | The end user |
| **Client** | App requesting access on behalf of the resource owner | Mobile app, web app, backend service |
| **Authorization Server (AS)** | Authenticates the owner and issues tokens | Keycloak, Auth0, Okta, Entra ID, Cognito |
| **Resource Server (RS)** | API hosting the protected resource; accepts access tokens | Orders API |

### 1.2 Client types (RFC 6749)

| Type | Can keep a secret? | Examples |
|---|---|---|
| **Confidential** | Yes | Server-side web app, backend service |
| **Public** | No | SPA, mobile/desktop app (must use PKCE) |

### 1.3 Tokens

| Token | Purpose | Typical lifetime | Notes |
|---|---|---|---|
| **Access token** | Presented to the RS to call the API | Minutes | Opaque string or a JWT ([RFC 9068](https://www.rfc-editor.org/rfc/rfc9068)). Bearer tokens: [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) |
| **Refresh token** | Obtain a new access token without user interaction | Days to months | Store securely; rotate on use; revocable |
| **Authorization code** | Short-lived, one-time credential exchanged for tokens | Seconds to a minute | Single use |
| **Scope** | Space-delimited permissions, e.g. `read:orders write:orders` | n/a | Coarse-grained "what the client may do" |

### 1.4 Grant types

| Grant | Use case | Status |
|---|---|---|
| **Authorization Code (+ PKCE)** | Web, SPA, mobile, desktop; any user-facing client | **Recommended default** |
| **Client Credentials** | Machine-to-machine; no user involved | Current |
| **Device Code** ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)) | TVs, CLIs, input-constrained devices | Current |
| **Refresh Token** | Silent token renewal | Current |
| **Implicit** | Legacy SPA flow; tokens exposed in the URL | **Legacy / avoid** |
| **Resource Owner Password** | Client collects the user's password | **Legacy / avoid** |

OAuth 2.1 is an in-progress effort that consolidates OAuth 2.0 and its common extensions. It makes PKCE mandatory for the code flow and removes the Implicit and Password grants.

### 1.5 Authorization Code Flow with PKCE

**PKCE** ([RFC 7636](https://www.rfc-editor.org/rfc/rfc7636), "Proof Key for Code Exchange") binds the authorization request to the token request so a stolen authorization code is useless to an attacker.

```mermaid
sequenceDiagram
    autonumber
    participant U as User (Browser)
    participant C as Client App
    participant AS as Authorization Server
    participant RS as Resource Server (API)

    C->>C: Generate code_verifier (random), code_challenge = SHA256(code_verifier)
    C->>AS: GET /authorize ?response_type=code &client_id &redirect_uri &scope &state &code_challenge &code_challenge_method=S256
    AS->>U: Login page + consent screen
    U->>AS: Authenticate and approve
    AS->>C: 302 redirect_uri ?code=AUTH_CODE &state
    C->>C: Verify state (CSRF check)
    C->>AS: POST /token (grant_type=authorization_code, code, redirect_uri, code_verifier)
    AS->>AS: Verify SHA256(code_verifier) == code_challenge
    AS->>C: access_token, refresh_token (and id_token if openid scope)
    C->>RS: GET /api/orders, Authorization: Bearer access_token
    RS->>RS: Validate token (signature, exp, aud, scope)
    RS->>C: 200 OK
```

### 1.6 Client Credentials Flow (machine-to-machine)

```mermaid
sequenceDiagram
    participant S as Service A (confidential client)
    participant AS as Authorization Server
    participant RS as Service B (API)
    S->>AS: POST /token (grant_type=client_credentials, client auth, scope)
    AS->>S: access_token (no refresh token, no user)
    S->>RS: Call with Bearer access_token
    RS->>S: Response
```

Client authentication options: `client_secret_basic` / `client_secret_post`, **private key JWT** ([RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)), and **mutual TLS** ([RFC 8705](https://www.rfc-editor.org/rfc/rfc8705)). Asymmetric options are stronger than shared secrets.

### 1.7 Related standards

| Standard | RFC | What it does |
|---|---|---|
| OAuth 2.0 Security Best Current Practice | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) | Current security recommendations |
| PKCE | [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) | Protects the code flow |
| Token Introspection | [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662) | RS asks the AS whether a token is active |
| Token Revocation | [RFC 7009](https://www.rfc-editor.org/rfc/rfc7009) | Client signals a token is no longer needed |
| Token Exchange | [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) | Swap one token for another (delegation, impersonation) |
| JWT Profile for Access Tokens | [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) | Standard structure for JWT access tokens |
| Authorization Server Metadata | [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) | Discovery (`/.well-known/oauth-authorization-server`) |
| Pushed Authorization Requests (PAR) | [RFC 9126](https://www.rfc-editor.org/rfc/rfc9126) | Send request params over a back channel |
| DPoP | [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449) | Sender-constrain tokens with a client key pair |
| Mutual TLS | [RFC 8705](https://www.rfc-editor.org/rfc/rfc8705) | mTLS client auth + certificate-bound tokens |
| Rich Authorization Requests (RAR) | [RFC 9396](https://www.rfc-editor.org/rfc/rfc9396) | Fine-grained authorization details |
| Native Apps / Browser-Based Apps BCP | [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252) | Guidance for mobile and SPA clients |

### 1.8 Security best practices

- Use **Authorization Code + PKCE** for every user-facing client; avoid Implicit and Password grants.
- **Exact-match `redirect_uri`** validation. Always send and verify `state`.
- Keep access tokens **short-lived**; **rotate refresh tokens**.
- Validate `iss`, `aud`, `exp`, and scope on the resource server.
- For high-security APIs (banking, FAPI) **sender-constrain tokens** with **mTLS** or **DPoP** so a stolen token cannot be replayed.
- Do not store tokens in `localStorage`; prefer a Backend-for-Frontend (BFF) with `HttpOnly` cookies for browser apps.
- Never put tokens in URLs or logs.

---

## 2. OpenID Connect (OIDC)

**OpenID Connect 1.0 is "a simple identity layer on top of the OAuth 2.0 protocol"** ([OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)). It lets a Client verify the identity of the end-user based on authentication performed by an Authorization Server, and obtain basic profile information.

> **OAuth 2.0 answers "what can this app do?" OIDC answers "who is this user?"**

An OIDC request is an OAuth 2.0 request that includes the **`openid` scope**. The result adds an **ID Token** (a signed JWT).

### 2.1 Terminology

| OIDC term | OAuth 2.0 equivalent |
|---|---|
| **OpenID Provider (OP)** | Authorization Server |
| **Relying Party (RP)** | Client |
| **End-User** | Resource Owner |
| **ID Token** | New: a JWT with claims about the authentication event |
| **UserInfo Endpoint** | A protected resource returning claims about the user |

### 2.2 Abstract protocol (from the spec)

```mermaid
sequenceDiagram
    participant RP as Relying Party (Client)
    participant EU as End-User
    participant OP as OpenID Provider
    RP->>OP: (1) Authentication request (scope=openid ...)
    OP->>EU: (2) Authenticate and obtain authorization
    EU->>OP: Credentials and consent
    OP->>RP: (3) Authentication response (ID Token + usually Access Token)
    RP->>OP: (4) UserInfo request (Access Token)
    OP->>RP: (5) UserInfo response (claims)
```

### 2.3 ID Token

The ID Token is a **JWT, signed with JWS** (optionally then encrypted with JWE). Claims defined by the spec:

| Claim | Required? | Meaning |
|---|---|---|
| `iss` | **Yes** | Issuer identifier, an `https` URL |
| `sub` | **Yes** | Subject identifier: locally unique, never reassigned, at most 255 ASCII chars |
| `aud` | **Yes** | Audience; **must contain the client's `client_id`** |
| `exp` | **Yes** | Expiry; the RP must not accept the token after it |
| `iat` | **Yes** | Issued-at time |
| `auth_time` | Conditional | When the user authenticated (required if `max_age` was requested) |
| `nonce` | If sent in request | Binds the token to the client session; **mitigates replay**. RP must verify it equals the sent value |
| `acr` | Optional | Authentication Context Class Reference (assurance level) |
| `amr` | Optional | Authentication Methods References (e.g. `pwd`, `otp`, `mfa`) |
| `azp` | Optional | Authorized party |

```json
{
  "iss": "https://server.example.com",
  "sub": "24400320",
  "aud": "s6BhdRkqt3",
  "nonce": "n-0S6_WzA2Mj",
  "exp": 1311281970,
  "iat": 1311280970,
  "auth_time": 1311280969,
  "acr": "urn:mace:incommon:iap:silver"
}
```

> **ID token vs access token:** the ID token is for the **client** to learn who logged in. The access token is for the **API**. Never send an ID token to an API as a credential.

### 2.4 Authentication flows (selected by `response_type`)

| `response_type` | Flow | Tokens come from |
|---|---|---|
| `code` | **Authorization Code Flow** | Token endpoint |
| `id_token`, `id_token token` | Implicit Flow | Authorization endpoint |
| `code id_token`, `code token`, `code id_token token` | Hybrid Flow | Mixed |

| Property | Code | Implicit | Hybrid |
|---|---|---|---|
| All tokens returned from Authorization Endpoint | no | yes | no |
| All tokens returned from Token Endpoint | **yes** | no | no |
| Tokens not revealed to the user agent | **yes** | no | no |
| Client can be authenticated | **yes** | no | yes |
| Refresh token possible | **yes** | no | yes |

The **Authorization Code Flow** is the one to use: no tokens pass through the browser, and the client can be authenticated at the token endpoint.

### 2.5 Standard scopes and claims

| Scope | Claims returned |
|---|---|
| `openid` | **Required.** Triggers OIDC (`sub`) |
| `profile` | `name`, `family_name`, `given_name`, `preferred_username`, `picture`, `locale`, ... |
| `email` | `email`, `email_verified` |
| `address` | `address` |
| `phone` | `phone_number`, `phone_number_verified` |
| `offline_access` | Request a refresh token for use when the user is not present |

### 2.6 Useful request parameters

| Parameter | Meaning |
|---|---|
| `state` | CSRF protection; round-tripped to the callback |
| `nonce` | Replay protection; appears in the ID token |
| `prompt` | `none` (silent check), `login` (force re-auth), `consent`, `select_account` |
| `max_age` | Maximum age of the authentication; forces re-auth if older (adds `auth_time`) |
| `acr_values` | Requested authentication assurance (e.g. MFA) |

### 2.7 Discovery

OIDC providers publish metadata at:

```
GET https://issuer.example.com/.well-known/openid-configuration
```

It lists `authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`, `jwks_uri` (the public signing keys), supported scopes, and algorithms.

### 2.8 ID Token validation checklist (client side)

1. Verify the **signature** using keys from `jwks_uri` (pin the expected algorithm; reject `none`).
2. `iss` equals the expected issuer.
3. `aud` contains **your** `client_id`.
4. `exp` is in the future (allow small clock skew); `iat` is sane.
5. `nonce` equals the value you sent.
6. If `max_age` or `auth_time` was requested, check `auth_time`.
7. If you need a specific assurance, check `acr` / `amr`.

---

## 3. mTLS (Mutual TLS)

In standard TLS only the **server** presents a certificate. In **mutual TLS (mTLS)** the **client also presents an X.509 certificate**, and the server validates it. Both sides are cryptographically authenticated and the channel is encrypted.

### 3.1 TLS vs mTLS

| | TLS (one-way) | mTLS (two-way) |
|---|---|---|
| Server proves identity | Yes | Yes |
| Client proves identity | No (uses passwords/tokens at app layer) | **Yes (certificate)** |
| Typical use | Browser to website | Service-to-service, B2B APIs, banking/FAPI, IoT |
| Key material on client | None | Client private key + certificate |

### 3.2 Handshake (TLS 1.3, simplified)

```mermaid
sequenceDiagram
    participant C as Client (Service A)
    participant S as Server (Service B)
    C->>S: ClientHello (versions, ciphers, key share)
    S->>C: ServerHello (key share)
    Note over C,S: Handshake traffic is now encrypted
    S->>C: EncryptedExtensions
    S->>C: CertificateRequest (asks the client for a cert)
    S->>C: Certificate (server cert chain)
    S->>C: CertificateVerify (proof of private key)
    S->>C: Finished
    C->>C: Validate server cert chain, hostname, expiry
    C->>S: Certificate (client cert chain)
    C->>S: CertificateVerify (proof of private key)
    C->>S: Finished
    S->>S: Validate client cert chain against trusted CA, expiry, revocation
    Note over C,S: Mutually authenticated, encrypted channel
    C->>S: Application data
```

### 3.3 What mTLS gives you

- **Mutual authentication**: a workload identity based on a private key, not a network address.
- **Confidentiality and integrity** in transit.
- **Authorization input**: the certificate subject / SAN becomes the caller identity for policies ("only `payments` may call `ledger`").
- **Resistance to credential theft** for API calls: a stolen bearer secret is useless without the private key.

### 3.4 mTLS in OAuth 2.0 ([RFC 8705](https://www.rfc-editor.org/rfc/rfc8705))

mTLS provides two things in OAuth:

1. **Client authentication**: the client presents its X.509 certificate during the TLS handshake and the authorization server validates it (`tls_client_auth` / `self_signed_tls_client_auth`).
2. **Certificate-bound access tokens**: the authorization server embeds a **fingerprint of the client certificate** in the access token (the `cnf` claim, member `x5t#S256`). The resource server checks that the presenting client's certificate matches on every request, so **a stolen token cannot be used without the certificate**.

```mermaid
sequenceDiagram
    participant C as Client (holds cert + private key)
    participant AS as Authorization Server
    participant RS as Resource Server
    C->>AS: mTLS handshake + POST /token
    AS->>AS: Authenticate client by certificate
    AS->>C: access_token with cnf: {x5t#S256: SHA256(cert)}
    C->>RS: mTLS handshake + Bearer access_token
    RS->>RS: Compare cnf thumbprint with presented client certificate
    RS->>C: 200 OK (or 401 if the cert does not match)
```

Use it when you already run certificate infrastructure (common in finance); it is required or recommended by **FAPI 2.0**. If you lack PKI, **DPoP** ([RFC 9449](https://www.rfc-editor.org/rfc/rfc9449)) offers similar sender-constraining with plain asymmetric keys.

### 3.5 Operating mTLS at scale

| Concern | Typical approach |
|---|---|
| **Issuing certificates** | Private CA: HashiCorp Vault PKI, AWS Private CA, cert-manager (Kubernetes), SPIFFE/SPIRE |
| **Workload identity** | **SPIFFE ID**, e.g. `spiffe://prod.example.com/ns/payments/sa/api`, carried as an X.509 SVID |
| **Rotation** | Short-lived certs (hours to days), fully automated |
| **Terminating mTLS** | **Service mesh sidecars** (Istio, Linkerd) or ambient mesh, so app code needs no TLS logic |
| **Revocation** | Prefer short lifetimes over CRL/OCSP |
| **Policy** | Mesh `PeerAuthentication`-style "STRICT" mode plus authorization policies |

```mermaid
flowchart LR
    subgraph PodA["Pod: Service A"]
      A["App A"] <-->|"localhost, plain"| PA["Sidecar proxy"]
    end
    subgraph PodB["Pod: Service B"]
      PB["Sidecar proxy"] <-->|"localhost, plain"| B["App B"]
    end
    PA <==>|"mTLS (SPIFFE identities)"| PB
    CA[("Mesh CA / SPIRE")] -.->|"issues short-lived certs"| PA
    CA -.->|"issues short-lived certs"| PB
```

### 3.6 Pitfalls

- **Expired certificates** are a leading cause of outages, so monitor expiry and automate renewal.
- Trusting any certificate from a shared CA without an **authorization policy**.
- Long-lived certificates and unprotected private keys.
- No path for workloads outside the mesh.
- TLS-terminating load balancers in the middle can break end-to-end identity; forward the verified identity or use passthrough.

---

## 4. Zero Trust

**Zero trust (ZT)** is "an evolving set of cybersecurity paradigms that move defenses from static, network-based perimeters to focus on users, assets, and resources" ([NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final), *Zero Trust Architecture*, August 2020).

> **No implicit trust** is granted to assets or user accounts based solely on **network location** (LAN vs internet) or **asset ownership**. Authentication and authorization are **discrete functions performed before a session** to a resource is established.

Zero trust responds to remote users, BYOD, and cloud assets that live outside any enterprise-owned network boundary. It protects **resources** (assets, services, workflows, accounts), not network segments.

### 4.1 Perimeter model vs zero trust

```mermaid
flowchart LR
    subgraph Perimeter["Traditional perimeter (castle and moat)"]
      direction TB
      I1["Internet"] --> FW["Firewall / VPN"]
      FW --> N1["Trusted internal network<br/>flat, implicit trust"]
      N1 --> R1["App"]
      N1 --> R2["Database"]
      N1 --> R3["File share"]
    end
    subgraph ZT["Zero trust"]
      direction TB
      U["User + device"] --> PEP2["Policy enforcement<br/>per request"]
      PEP2 -->|"authN + authZ + posture"| A1["App"]
      PEP2 -->|"authN + authZ + posture"| A2["Database"]
    end
```

| | Perimeter | Zero trust |
|---|---|---|
| Trust based on | Network location | Identity, device health, context, risk |
| After breach | Lateral movement is easy | Blast radius limited by segmentation and least privilege |
| Access scope | Whole network (VPN) | Specific resource, per session |
| Policy | Static | Dynamic, continuously evaluated |

### 4.2 NIST's seven tenets of zero trust (SP 800-207)

1. **All data sources and computing services are considered resources.**
2. **All communication is secured regardless of network location.**
3. **Access to individual resources is granted on a per-session basis.**
4. **Access is determined by dynamic policy**: client identity, application/service, and requesting asset state, plus behavioral and environmental attributes.
5. **The enterprise monitors and measures the integrity and security posture** of all owned and associated assets.
6. **All resource authentication and authorization are dynamic and strictly enforced** before access is allowed.
7. **The enterprise collects as much information as possible** about assets, network infrastructure, and communications, and uses it to improve its security posture.

### 4.3 Logical architecture (NIST)

```mermaid
flowchart LR
    SUB["Subject<br/>user, device, service"] --> PEP["Policy Enforcement Point (PEP)<br/>gateway, proxy, agent"]
    PEP -->|"trusted session"| RES["Enterprise resource<br/>app, API, data"]
    subgraph PDP["Policy Decision Point (PDP)"]
      PE["Policy Engine (PE)<br/>grant / deny decision"]
      PA["Policy Administrator (PA)<br/>sets up / tears down session"]
      PE --- PA
    end
    PEP <-->|"request / decision"| PDP
    subgraph Inputs["Policy information sources"]
      IAM["ID management / IdP"]
      CDM["Device posture / CDM"]
      TI["Threat intel"]
      SIEM["SIEM / activity logs"]
      PKI["PKI / certificates"]
      POL["Data access policy"]
    end
    Inputs --> PE
```

| Component | Role |
|---|---|
| **Policy Engine (PE)** | Decides to grant, deny, or revoke access, using policy plus signals (trust algorithm) |
| **Policy Administrator (PA)** | Establishes or shuts down the communication path; issues session credentials/tokens |
| **Policy Decision Point (PDP)** | PE + PA together |
| **Policy Enforcement Point (PEP)** | Enables, monitors, and terminates the connection between subject and resource |

### 4.4 Deployment approaches (NIST)

| Approach | Idea |
|---|---|
| **Enhanced identity governance** | Identity and policy are the core; access depends on identity attributes and device state |
| **Micro-segmentation** | Resources isolated in small segments guarded by gateways/firewalls/agents |
| **Software-defined perimeter (SDP)** | Network overlay hides resources; access brokered after authentication (ZTNA) |

### 4.5 CISA Zero Trust Maturity Model: five pillars

| Pillar | Examples |
|---|---|
| **Identity** | SSO, phishing-resistant MFA / passkeys, continuous validation |
| **Devices** | Inventory, MDM, posture and compliance checks |
| **Networks** | Micro-segmentation, encrypted traffic (mTLS), software-defined access |
| **Applications & Workloads** | Per-request authorization, secure SDLC, workload identity |
| **Data** | Classification, encryption, DLP, fine-grained access |

Cross-cutting capabilities: **visibility and analytics**, **automation and orchestration**, **governance**.

### 4.6 How the other building blocks implement zero trust

| Zero trust need | Implemented with |
|---|---|
| Verify the user explicitly | OIDC + MFA/passkeys ([section 2](#2-openid-connect-oidc)) |
| Delegated, scoped API access | OAuth 2.0 scopes, short-lived tokens ([section 1](#1-oauth-20)) |
| Verify the workload | mTLS + SPIFFE identity ([section 3](#3-mtls-mutual-tls)) |
| Bind tokens to the caller | Certificate-bound tokens / DPoP |
| Assume breach, detect fast | Traces, logs, metrics, SLO alerts ([sections 5-6](#5-opentelemetry)) |
| Least privilege | RBAC / ABAC, policy as code (OPA, Cedar), JIT access |

### 4.7 Adoption tips

- It is a **journey, not a product**: start with identity and your most critical resources.
- Inventory assets and data flows first; you cannot protect what you cannot see.
- Replace the flat VPN with per-application access (ZTNA) incrementally.
- Run in **monitor mode** before enforcing, to avoid breaking legitimate access.
- Keep a **break-glass** path and monitor the policy engine as critical infrastructure (it becomes a high-value target and dependency).

---

# Part B: Observability & Reliability

## 5. OpenTelemetry

**OpenTelemetry (OTel)** is a vendor-neutral, open-source (CNCF) observability framework to **collect, process, and export signals**: telemetry that describes what your systems are doing. It standardizes APIs, SDKs, a wire protocol (**OTLP**), semantic conventions, and the **Collector**, so you instrument once and send data to any backend.

### 5.1 Signals

| Signal | What it is | Status |
|---|---|---|
| **Traces** | The path of a request through your application | Stable |
| **Metrics** | A measurement captured at runtime | Stable |
| **Logs** | A recording of an event | Stable |
| **Baggage** | Contextual key-value info passed between signals/services | Stable |
| **Events** | A specific type of log | Under development |
| **Profiles** | Resource usage at the code level | Under development |

### 5.2 End-to-end architecture

```mermaid
flowchart LR
    subgraph App["Your application"]
      API["OTel API"] --> SDK["OTel SDK<br/>samplers, processors, exporters"]
      LIB["Auto / manual instrumentation"] --> API
    end
    SDK -->|"OTLP (gRPC 4317 / HTTP 4318)"| COL
    subgraph COL["OpenTelemetry Collector"]
      direction LR
      R["Receivers<br/>otlp, prometheus, ..."] --> P["Processors<br/>batch, memory_limiter,<br/>attributes, tail_sampling"] --> E["Exporters<br/>otlp, prometheus, ..."]
    end
    E --> T["Traces: Jaeger / Tempo"]
    E --> M["Metrics: Prometheus / Mimir"]
    E --> L["Logs: OpenSearch / Loki"]
    E --> V["Commercial backends"]
```

### 5.3 Traces in depth

A **trace** is the end-to-end journey of a request; it is made of **spans**. Every span carries the same `trace_id`; the `parent_id` forms a tree. A span with no parent is the **root span**. A trace can be thought of as a collection of structured logs with correlation and hierarchy built in.

A **span** contains:

| Field | Meaning |
|---|---|
| **Name** | Operation name, e.g. `GET /checkout` |
| **Span context** | Immutable: `trace_id`, `span_id`, **trace flags** (e.g. sampled), **trace state** (vendor key-values) |
| **Parent span ID** | Empty for the root span |
| **Start / end timestamps** | Duration |
| **Attributes** | Key-value metadata (`http.method`, `db.system`, `user.id`). Prefer adding at span creation so samplers can see them |
| **Events** | Timestamped annotations within a span (like a structured log line) |
| **Links** | Causal relationship to other spans, e.g. an async job linked to the request that enqueued it |
| **Status** | `Unset` (default; completed without error), `Error`, `Ok` (explicitly marked successful) |
| **Kind** | `Client`, `Server`, `Internal`, `Producer`, `Consumer` |

**Span kinds:** a `Server` span's parent is often a remote `Client` span; a `Consumer` span's parent is a `Producer`. `Internal` spans do not cross a process boundary.

```mermaid
gantt
    title One trace (waterfall view)
    dateFormat  X
    axisFormat %L ms
    section api-gateway
    "GET /checkout (Server, root)"    :0, 480
    section order-service
    "POST /orders (Server)"           :20, 430
    "validate cart (Internal)"        :25, 40
    section inventory
    "reserve stock (Client + Server)" :70, 120
    section payment
    "charge card (Client + Server)"   :195, 230
    section database
    "INSERT order (Client)"           :430, 40
```

SDK building blocks: **Tracer Provider** (factory, initialized once per app; configures Resource and Exporters), **Tracer** (creates spans), **Span Processor**, **Exporter**.

### 5.4 Context propagation

**Context propagation** is the core mechanism that makes distributed tracing work: spans created in different processes are correlated into one trace because the span context travels with the request. The default propagator is the **W3C Trace Context** standard:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             |   |                                |                |
             |   trace-id (16 bytes, hex)         span-id (8 bytes) trace-flags (01 = sampled)
             version
tracestate:  vendor1=value1,vendor2=value2
baggage:     userId=alice,tier=gold
```

```mermaid
sequenceDiagram
    participant A as Service A
    participant B as Service B
    participant Q as Message queue
    participant C as Worker C
    A->>A: Start span, create trace_id and span_id
    A->>B: HTTP request + traceparent header
    B->>B: Extract context, start child span (same trace_id)
    B->>Q: Publish message + traceparent in message headers
    Q->>C: Deliver message
    C->>C: Extract context, start Consumer span (same trace_id or a span link)
```

Propagate across **async boundaries** (Kafka headers, SQS attributes) too, or traces break at queues. Use **span links** when the consumer's work should be a new trace but must be related.

### 5.5 Metrics and logs

| Instrument (metrics) | Use for |
|---|---|
| **Counter** / **UpDownCounter** | Monotonic count (requests) / value that can go down (queue size) |
| **Gauge** | Current value (CPU temperature) |
| **Histogram** | Distribution (request duration), enables percentiles |
| *Asynchronous* variants | Values observed via callbacks |

- **Logs**: OTel does not replace your logging library; it **bridges** existing loggers and attaches `trace_id` / `span_id` to each record so logs and traces correlate.
- **Exemplars** link a metric data point to a trace that contributed to it.
- **Resource**: attributes describing the producing entity (`service.name`, `service.version`, `deployment.environment`, `k8s.pod.name`). Always set `service.name`.
- **Semantic conventions**: standard attribute names (`http.request.method`, `db.system`, `messaging.system`) so data looks the same across languages and vendors.

### 5.6 Instrumentation approaches

| Approach | Description | Trade-off |
|---|---|---|
| **Zero-code / auto-instrumentation** | Agent or wrapper hooks common frameworks (Java agent, Python `opentelemetry-instrument`, Node, .NET, Kubernetes Operator injection) | Fast to adopt; less control |
| **Library instrumentation** | Install instrumentation packages for HTTP, DB, messaging clients | Good coverage with small changes |
| **Manual instrumentation** | Create spans/metrics in business code | Most meaningful (order ID, tenant) but more effort |

Typically combine auto-instrumentation for the baseline with manual spans for business logic.

```python
# Minimal manual tracing example (Python)
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider(resource=Resource.create({"service.name": "order-service"}))
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(endpoint="http://localhost:4317")))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("create_order") as span:
    span.set_attribute("order.id", "o-123")
    span.add_event("inventory reserved")
    # ... business logic ...
```

### 5.7 The Collector

A vendor-agnostic way to **receive, process, and export** telemetry. It removes the need to run multiple agents, and one binary handles traces, metrics, and logs. Recommended alongside your services so they can **offload data quickly** while the collector handles **retries, batching, encryption, and sensitive-data filtering**.

| Component | Role | Examples |
|---|---|---|
| **Receivers** | How data gets in | `otlp`, `prometheus`, `jaeger`, `filelog`, `kafka` |
| **Processors** | Transform, filter, batch | `batch`, `memory_limiter`, `attributes`, `resource`, `filter`, `tail_sampling` |
| **Exporters** | Where data goes | `otlp`, `otlphttp`, `prometheusremotewrite`, `debug`, vendor exporters |
| **Connectors** | Pipe one pipeline into another (e.g. spans to metrics) | `spanmetrics` |
| **Extensions** | Auxiliary features | `health_check`, `pprof`, auth |

```yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }

processors:
  memory_limiter: { check_interval: 1s, limit_percentage: 75 }
  batch: {}
  attributes/redact:
    actions:
      - { key: http.request.header.authorization, action: delete }

exporters:
  otlp/tempo:   { endpoint: tempo:4317, tls: { insecure: true } }
  prometheusremotewrite: { endpoint: http://mimir:9009/api/v1/push }

service:
  pipelines:
    traces:  { receivers: [otlp], processors: [memory_limiter, attributes/redact, batch], exporters: [otlp/tempo] }
    metrics: { receivers: [otlp], processors: [memory_limiter, batch], exporters: [prometheusremotewrite] }
```

**Deployment patterns**

```mermaid
flowchart LR
    subgraph P1["Agent pattern (per host / sidecar / DaemonSet)"]
      A1["App"] --> AG["Collector agent"]
    end
    subgraph P2["Gateway pattern (central, scalable)"]
      GW["Collector gateway pool<br/>tail sampling, routing"]
    end
    AG --> GW
    GW --> BE["Backends"]
```

- **Agent**: close to the workload; low latency; adds host metadata.
- **Gateway**: central pool; enables **tail-based sampling** (needs all spans of a trace on one instance), cross-cutting policies, and credential isolation.

### 5.8 Sampling

| Strategy | Where | How | Trade-off |
|---|---|---|---|
| **Head sampling** | SDK, at trace start | e.g. `ParentBased(TraceIdRatioBased(0.05))` | Cheap; may drop interesting traces |
| **Tail sampling** | Collector, after trace completes | Keep traces with errors, high latency, specific attributes | Better signal; needs buffering and sticky routing |

Always use **parent-based** sampling so a trace is kept or dropped as a whole.

### 5.9 Best practices

- Set `service.name`, `service.version`, `deployment.environment` on every service.
- Use semantic conventions; keep attribute cardinality bounded (no raw user IDs as metric labels).
- Never record secrets, tokens, or PII in attributes. Redact in the Collector.
- Put `trace_id` into logs to jump between signals.
- Run a Collector; secure it (TLS, auth, least-privilege network access).
- Derive RED metrics and SLIs from spans/metrics, feeding [section 6](#6-sli-slo-sla--error-budgets).

---

## 6. SLI, SLO, SLA & Error Budgets

Reliability must be **defined, measured, and agreed**. This framework comes from Google's SRE practice ([SRE Book, ch. 4](https://sre.google/sre-book/service-level-objectives/); [SRE Workbook, ch. 5](https://sre.google/workbook/alerting-on-slos/)).

### 6.1 Definitions

| Term | Definition | Example |
|---|---|---|
| **SLI** (Service Level **Indicator**) | A carefully defined **quantitative measure** of some aspect of the level of service provided | Fraction of requests served successfully in under 300 ms |
| **SLO** (Service Level **Objective**) | A **target value or range** for a service level measured by an SLI. Structure: `SLI >= target` (or lower <= SLI <= upper) | 99.9% of requests are good over 30 days |
| **SLA** (Service Level **Agreement**) | An explicit or implicit **contract** with users that includes **consequences** of meeting or missing the SLOs it contains | 99.5% monthly uptime or a service credit |

> **How to tell SLO from SLA:** ask *"what happens if the SLO isn't met?"* If there is **no explicit consequence**, it is almost certainly an SLO. Most people who say "SLA violation" really mean a missed SLO.

```mermaid
flowchart LR
    SLI["SLI<br/>what we measure<br/>(good events / total events)"] --> SLO["SLO<br/>internal target<br/>(e.g. 99.9% / 30 days)"] --> SLA["SLA<br/>external contract<br/>(consequences, e.g. credits)"]
    SLO -.->|"tighter than"| SLA
```

### 6.2 Choosing SLIs

Don't track everything as an SLI: pick **a handful** that reflect what users care about. Start from what users need, then find the closest measurable proxy.

| Service type | Typical SLIs |
|---|---|
| **User-facing serving system** | Availability, latency, throughput |
| **Storage system** | Latency, availability, **durability** |
| **Big-data / pipeline** | Throughput, end-to-end latency, freshness |
| **All systems** | **Correctness** (right answer / right data) |

**Recommended SLI form:** the ratio of **good events to total events**.

```
SLI = good events / valid events   (expressed as %, 0 to 100)

Availability SLI : successful requests / total valid requests
Latency SLI      : requests faster than 300 ms / total requests
```

This naturally scales with user impact and maps directly to an error budget.

**Measurement tips**

- Prefer **percentiles (p50 / p95 / p99 / p99.9) over averages**. Averages hide tail latency: a typical request may take 50 ms while 5% take 20x longer.
- Measure **close to the user**: server-side metrics can miss client-side problems (e.g. slow JavaScript). Use load-balancer metrics, synthetic probes, or client instrumentation.
- Standardize SLI definitions (aggregation interval, region, which requests count, how data is collected) and reuse templates.
- Define separate SLOs for different **workload classes** (interactive vs batch).

### 6.3 Setting SLOs

Guidance from the SRE Book:

| Principle | Meaning |
|---|---|
| **Start from users, not from what is easy to measure** | Work backward from desired objectives to indicators |
| **Don't pick a target from current performance** | It can lock you into heroics or a design that cannot improve |
| **Keep it simple** | Complex aggregations obscure behavior |
| **Avoid absolutes** | 100% is the wrong target: it is unachievable, slows releases, and is costly |
| **Have as few SLOs as possible** | Just enough to cover the system's key attributes; if an SLO never wins a priority conversation, drop it |
| **Perfection can wait** | Start loose and tighten with experience |
| **Keep a safety margin** | Internal SLO tighter than the advertised SLO |
| **Don't overachieve** | Users depend on actual, not advertised, behavior. Google's Chubby service had planned outages to avoid over-reliance |

SLO examples (with the conditions stated):

- 99% of `Get` RPC calls complete in less than 100 ms (measured across all backend servers).
- 90% of `Get` calls < 1 ms, 99% < 10 ms, 99.9% < 100 ms (shows the shape of the curve).

### 6.4 Availability and the "nines"

| SLO | Allowed downtime / 30 days | Allowed downtime / year |
|---|---|---|
| 99% | 7.2 hours | 3.65 days |
| 99.9% | **43.2 minutes** | 8.76 hours |
| 99.95% | 21.6 minutes | 4.38 hours |
| 99.99% | 4.32 minutes | 52.6 minutes |
| 99.999% | 26 seconds | 5.26 minutes |

For serial dependencies, availabilities **multiply**: two 99.9% dependencies give about 99.8% overall.

### 6.5 Error budget

```
Error budget = 1 - SLO
SLO 99.9%    ->  budget 0.1% of events (about 43.2 minutes per 30 days of total outage)
```

An error budget is **the allowed rate at which the SLO may be missed**. It converts the reliability-versus-velocity debate into data:

```mermaid
flowchart TD
    M["Measure SLI"] --> C{"Error budget remaining?"}
    C -->|"Yes"| F["Ship features, take risks, run experiments"]
    C -->|"No / burning fast"| H["Freeze risky releases,<br/>prioritize reliability work"]
    F --> M
    H --> M
```

The SLO control loop: **(1) measure SLIs, (2) compare to SLOs, (3) decide what must change, (4) act**. Document the response in an **error budget policy** agreed by product, development, and SRE.

### 6.6 Burn rate

**Burn rate** is how fast the service consumes error budget **relative to the SLO**. A burn rate of 1 uses exactly 100% of the budget by the end of the SLO window.

```
burn rate           = observed error rate / (1 - SLO)
time to exhaustion  = SLO window / burn rate
budget consumed     = burn rate x alert window / SLO window
```

For a 99.9% SLO over 30 days:

| Burn rate | Error rate | Time to exhaust the budget |
|---|---|---|
| 1 | 0.1% | 30 days |
| 2 | 0.2% | 15 days |
| 10 | 1% | 3 days |
| 1,000 | 100% (total outage) | 43 minutes |

### 6.7 Alerting on SLOs

The goal is to alert on **significant events**: those that consume a meaningful fraction of the error budget. The SRE Workbook evaluates alerting strategies on four attributes:

| Attribute | Meaning |
|---|---|
| **Precision** | Share of alerts that were for significant events |
| **Recall** | Share of significant events that raised an alert |
| **Detection time** | How long until you are notified |
| **Reset time** | How long the alert keeps firing after the problem is fixed |

Strategies, from worst to best:

| # | Strategy | Verdict |
|---|---|---|
| 1 | Error rate over a short window >= SLO threshold | Good recall, **poor precision** (up to 144 pointless alerts/day) |
| 2 | Longer alert window | Better precision, **very poor reset time** |
| 3 | Alert `for:` duration | Poor recall and detection; spikes reset the timer. **Not recommended** |
| 4 | **Burn-rate** alert (single window) | Good precision and detection; low recall for slow burns |
| 5 | **Multiple burn rates** | Adds ticket-level alerts for slow burns |
| 6 | **Multiwindow, multi-burn-rate** | **Recommended**: best precision, recall, detection, and reset time |

**Recommended starting parameters for a 99.9% SLO** (short window = 1/12 of the long window):

| Severity | Long window | Short window | Burn rate | Budget consumed |
|---|---|---|---|---|
| **Page** | 1 hour | 5 minutes | 14.4 | 2% |
| **Page** | 6 hours | 30 minutes | 6 | 5% |
| **Ticket** | 3 days | 6 hours | 1 | 10% |

The alert fires only when **both** windows exceed the threshold: the long window shows significance, and the short window shows the budget is **still being burned**, which also makes the alert stop quickly after recovery.

```yaml
# Prometheus multiwindow, multi-burn-rate alert (99.9% SLO => error budget 0.001)
groups:
- name: slo-burn-rate
  rules:
  - alert: ErrorBudgetFastBurn            # 2% of budget in 1h
    expr: |
      (job:slo_errors_per_request:ratio_rate1h{job="myjob"} > (14.4 * 0.001)
        and job:slo_errors_per_request:ratio_rate5m{job="myjob"} > (14.4 * 0.001))
      or
      (job:slo_errors_per_request:ratio_rate6h{job="myjob"} > (6 * 0.001)
        and job:slo_errors_per_request:ratio_rate30m{job="myjob"} > (6 * 0.001))
    labels: { severity: page }
  - alert: ErrorBudgetSlowBurn            # 10% of budget in 3d
    expr: |
      job:slo_errors_per_request:ratio_rate3d{job="myjob"} > 0.001
      and job:slo_errors_per_request:ratio_rate6h{job="myjob"} > 0.001
    labels: { severity: ticket }
```

```promql
# Recording rule behind the above
record: job:slo_errors_per_request:ratio_rate1h
expr: sum(rate(slo_errors[1h])) by (job) / sum(rate(slo_requests[1h])) by (job)
```

Implement **alert suppression/inhibition** so one incident does not trigger all three notifications.

### 6.8 Special cases

| Case | Guidance |
|---|---|
| **Low-traffic services** | One failed request can look like a huge burn rate. Options: synthetic traffic, combine related services, client retries with exponential backoff and jitter, relax the SLO, or lengthen windows |
| **Very high availability (99.999%)** | A total outage consumes the monthly budget in **26 seconds**, faster than most alert pipelines. Defend it by design: canary releases (1% of users burns budget at 1%, giving ~43 minutes), redundancy, fast automatic rollback |
| **Low availability (e.g. 90%)** | A 100% outage burns only 1.4% in an hour, so a "2% in 1h" page can never fire. Tune parameters |
| **Many services** | Don't tune each one. Bucket request types into classes with shared parameters |

Example request-class buckets:

| Class | Availability | Latency @ 90% | Latency @ 99% |
|---|---|---|---|
| `CRITICAL` (e.g. login) | 99.99% | 100 ms | 200 ms |
| `HIGH_FAST` | 99.9% | 100 ms | 200 ms |
| `HIGH_SLOW` (e.g. reports) | 99.9% | 1,000 ms | 5,000 ms |
| `LOW` | 99% | none | none |
| `NO_SLO` (dark launches) | none | none | none |

### 6.9 Putting SLOs into practice (checklist)

1. Identify critical user journeys (login, payment, search).
2. Define 1-3 SLIs per journey as good/total ratios.
3. Pick an SLO and window (commonly 28 or 30 days rolling) with stakeholders.
4. Compute the error budget; agree on an **error budget policy**.
5. Instrument (OpenTelemetry metrics/spans, load balancer metrics, synthetic probes).
6. Build dashboards (SLI, remaining budget, burn rate) and **multiwindow burn-rate alerts**.
7. Review monthly; adjust SLOs; publish internally.
8. Keep the SLA looser than the SLO.

---

# Wrap-up

## 7. How They Fit Together

```mermaid
flowchart TB
    USER["User + device"] -->|"1. OIDC login, MFA<br/>ID token + access token (PKCE)"| IDP["Identity Provider<br/>OAuth 2.0 AS + OIDC OP"]
    USER -->|"2. HTTPS + Bearer token"| GW["API gateway (PEP)<br/>validate JWT, scopes, rate limit"]
    GW -->|"3. mTLS + propagated trace context"| S1["Order service"]
    S1 -->|"4. mTLS + authZ policy<br/>OAuth client credentials or token exchange"| S2["Payment service"]
    GW & S1 & S2 -.->|"5. OTLP: traces, metrics, logs"| COL["OpenTelemetry Collector"]
    COL --> BE["Backends: traces, metrics, logs"]
    BE --> SLO["6. SLIs, SLOs, error budgets,<br/>burn-rate alerts"]
    SLO -->|"page / ticket"| OPS["On-call + error budget policy"]
    IDP -.->|"signals feed policy engine"| PDP["Zero Trust policy decision<br/>identity + device + risk"]
    PDP -.-> GW
    BE -.->|"audit and anomaly detection"| PDP
```

| Layer | Security (this guide) | Observability (this guide) |
|---|---|---|
| User -> edge | OIDC + OAuth 2.0 (code + PKCE), MFA | Access logs, RED metrics, root spans |
| Edge -> services | Token validation, scopes, policy (PEP/PDP) | `traceparent` propagation |
| Service -> service | **mTLS**, SPIFFE identity, token exchange | Client/server spans, service graph |
| Whole system | **Zero Trust**: verify explicitly, least privilege, assume breach | **SLOs**, error budgets, burn-rate alerts |

**Key idea:** zero trust *depends on observability* (continuous monitoring, telemetry feeding the policy engine), and SLOs make security-related failures (login errors, token validation latency, certificate expiry) **visible and measurable**.

---

## 8. Quick Comparison Cheat Sheet

| Topic | One-line summary | Key artifact | Typical standard / spec |
|---|---|---|---|
| **OAuth 2.0** | Delegated **authorization** | Access token, scopes | RFC 6749, RFC 9700, PKCE (RFC 7636) |
| **OIDC** | **Authentication** layer over OAuth | ID token (JWT), UserInfo, discovery | OpenID Connect Core 1.0 |
| **mTLS** | Both sides present certificates | X.509 client + server certs, SPIFFE ID | TLS 1.3, RFC 8705, SPIFFE |
| **Zero Trust** | Never trust by network location; verify every request | PE / PA / PEP, dynamic policy | NIST SP 800-207, CISA ZTMM |
| **OpenTelemetry** | Vendor-neutral traces, metrics, logs | `trace_id`, spans, OTLP, Collector | OTel spec, W3C Trace Context |
| **SLO** | Reliability target over a window | SLI ratio, error budget, burn rate | Google SRE Book and Workbook |

| Common confusion | Clarification |
|---|---|
| "OAuth logs users in" | OAuth authorizes; **OIDC** authenticates |
| "ID token works as an API credential" | No; use the **access token** for APIs |
| "mTLS replaces OAuth" | No; mTLS authenticates the channel/workload; OAuth carries delegated, scoped authorization. They combine (RFC 8705) |
| "Zero trust is a product" | It is an architecture and strategy implemented with many controls |
| "SLA and SLO are the same" | SLO is an internal target; SLA has contractual consequences |
| "Average latency is a good SLI" | Use percentiles; averages hide the tail |
| "Alert when CPU is high" | Alert on **SLO burn** (user impact), not on causes |

---

## Sources

**OAuth 2.0**
- OAuth 2.0 overview and spec index: https://oauth.net/2/
- RFC 6749, The OAuth 2.0 Authorization Framework: https://www.rfc-editor.org/rfc/rfc6749
- RFC 9700, OAuth 2.0 Security Best Current Practice: https://www.rfc-editor.org/rfc/rfc9700
- RFC 7636, PKCE: https://www.rfc-editor.org/rfc/rfc7636
- RFC 8705, OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens: https://www.rfc-editor.org/rfc/rfc8705 (summary: https://oauth.net/2/mtls/)
- RFC 9449, DPoP: https://www.rfc-editor.org/rfc/rfc9449

**OpenID Connect**
- OpenID Connect Core 1.0 (incorporating errata set 2): https://openid.net/specs/openid-connect-core-1_0.html
- OpenID Connect Discovery 1.0: https://openid.net/specs/openid-connect-discovery-1_0.html

**Zero Trust**
- NIST SP 800-207, Zero Trust Architecture (Aug 2020): https://csrc.nist.gov/pubs/sp/800/207/final
- CISA Zero Trust Maturity Model: https://www.cisa.gov/zero-trust-maturity-model

**OpenTelemetry**
- Signals: https://opentelemetry.io/docs/concepts/signals/
- Traces: https://opentelemetry.io/docs/concepts/signals/traces/
- Collector: https://opentelemetry.io/docs/collector/
- Context propagation: https://opentelemetry.io/docs/concepts/context-propagation/
- W3C Trace Context: https://www.w3.org/TR/trace-context/

**SLO / SRE**
- Google SRE Book, ch. 4, Service Level Objectives: https://sre.google/sre-book/service-level-objectives/
- Google SRE Workbook, ch. 5, Alerting on SLOs: https://sre.google/workbook/alerting-on-slos/

> Companion document in this folder: [`REAME.md`](REAME.md), a broader overview that also covers JWT, RBAC/ABAC, secrets management, logging, and Prometheus/Grafana.
