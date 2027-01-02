# Zero Trust — Never Trust, Always Verify

> **Zero Trust** assumes the network is already hostile. No user, device or service is trusted just because of *where* it is (inside the VPN, inside the VPC). Every request is authenticated, authorized and continuously evaluated.

## Table of Contents
1. [Core idea](#1-core-idea)
2. [Principles](#2-principles)
3. [NIST SP 800-207](#3-nist-sp-800-207)
4. [Reference architecture](#4-reference-architecture)
5. [Microsoft's view](#5-microsofts-view)
6. [Perimeter model vs Zero Trust](#6-perimeter-model-vs-zero-trust)
7. [Building blocks](#7-building-blocks)
8. [Implementation roadmap](#8-implementation-roadmap)
9. [Zero Trust in a microservice system](#9-zero-trust-in-a-microservice-system)
10. [Pitfalls](#10-pitfalls)
11. [Interview Q&A](#11-interview-qa)
12. [Key takeaways](#12-key-takeaways)
13. [Sources](#sources)

---

## 1. Core idea

```mermaid
flowchart LR
    subgraph Castle["Perimeter (castle & moat)"]
      direction TB
      FW[Firewall / VPN] --> TRUSTED[Everything inside is trusted<br/>flat network]
    end
    subgraph ZT["Zero Trust"]
      direction TB
      R[Every request] --> PDP{Verify identity,<br/>device, context,<br/>policy}
      PDP -- allow, least privilege --> RES[Single resource]
      PDP -- deny --> X[Blocked]
    end
```

A stolen VPN credential in a perimeter model gives an attacker the whole internal network (lateral movement). In Zero Trust that credential reaches only what policy allows, for as long as the risk signals stay good.

## 2. Principles

Microsoft's guidance distils Zero Trust into three principles:

| Principle | Meaning |
|---|---|
| **Verify explicitly** | Authenticate and authorize on *all* available signals: identity, location, device health, service, workload, data classification, anomalies |
| **Use least-privilege access** | Just-in-time / just-enough access, risk-based adaptive policy, data protection |
| **Assume breach** (assume compromise) | Minimise blast radius, segment access, encrypt end-to-end, use analytics to detect and respond |

## 3. NIST SP 800-207

[NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) (August 2020) is the reference standard. Per its abstract:

- Zero trust provides concepts to **minimise uncertainty** in enforcing accurate, least-privilege, per-request access decisions in information systems **under a network viewed as compromised**.
- There is **no implicit trust** granted to assets or users based on physical or network location (LAN vs internet) or ownership (enterprise vs personal).
- **Authentication and authorization are discrete functions performed before a session** to an enterprise resource is established.
- The focus is on **protecting resources** (assets, services, workflows, accounts), **not network segments**.

NIST's seven tenets (from the standard; summarised):

1. All data sources and computing services are **resources**.
2. All communication is **secured regardless of network location**.
3. Access is granted **per session**.
4. Access is determined by **dynamic policy** (identity, application, asset state, behavioural/environmental attributes).
5. The enterprise **monitors and measures** the integrity/security posture of all assets.
6. Authentication and authorization are **dynamic and strictly enforced** before access.
7. The enterprise **collects as much information as possible** to improve its posture.

## 4. Reference architecture

NIST's logical components:

```mermaid
flowchart LR
    S[Subject<br/>user / service / device] --> PEP
    subgraph CP["Control plane"]
      PE[Policy Engine<br/>decides: grant / deny / revoke]
      PA[Policy Administrator<br/>establishes / tears down session]
      PE <--> PA
    end
    PEP[Policy Enforcement Point<br/>gateway / proxy / agent] <--> PA
    PEP ==> R[(Enterprise resource)]
    subgraph SIG["Signal sources"]
      IDP[Identity provider / MFA]
      DEV[Device posture / EDR]
      TI[Threat intel]
      SIEM[SIEM / logs]
      CDM[Compliance / CDM]
      POL[Data & access policies]
    end
    SIG --> PE
```

| Component | Role |
|---|---|
| **Policy Engine (PE)** | Decides whether to grant access, using policy + signals + a trust algorithm |
| **Policy Administrator (PA)** | Executes the decision: issues tokens/credentials, tells the PEP to open or close the path |
| **Policy Enforcement Point (PEP)** | Enables, monitors and terminates connections; the only path to the resource |
| **Signals** | IdP, device posture, threat intelligence, SIEM, compliance data |

Deployment approaches described in NIST: **enhanced identity governance**, **micro-segmentation**, and **software-defined perimeters / network-based**.

## 5. Microsoft's view

Microsoft frames Zero Trust as a security foundation across the whole digital estate — identity, endpoints, data, apps, infrastructure and network — with a unified policy engine and telemetry.

![Zero Trust assumptions](https://learn.microsoft.com/en-us/security/zero-trust/media/zero-trust-assumptions.png)

*Image: Microsoft Learn — Zero Trust.*

![Zero Trust principles and adoption](https://learn.microsoft.com/en-us/security/zero-trust/media/zero-trust-principles-adoption.png)

*Image: Microsoft Learn — Zero Trust principles and adoption.*

Microsoft's Secure Access Framework organises adoption into **business scenarios**, **security disciplines**, and **technology pillars** (identity, endpoints, data, apps, infrastructure, network).

## 6. Perimeter model vs Zero Trust

| | Perimeter / VPN | Zero Trust |
|---|---|---|
| Trust basis | Network location | Identity + device + context |
| Access scope | Whole network segment | Single app / resource |
| Authentication | Once at the edge | Per session, continuous |
| Lateral movement | Easy | Hard (micro-segmentation) |
| Remote / cloud | Backhaul through VPN | Direct to app via broker |
| Failure mode | One breach = broad access | Breach contained |

Related deeper comparison in this repo: [Traditional VPN vs Zero Trust](../VPN/traditional-vpn-vs-zero-trust.md).

## 7. Building blocks

| Pillar | Controls |
|---|---|
| **Identity** | SSO + MFA/passkeys, conditional access, [OAuth/OIDC](../OIDC/README.md), PAM / just-in-time admin |
| **Device** | Inventory, MDM, posture checks (patched, encrypted, EDR healthy) |
| **Network** | Micro-segmentation, ZTNA/SDP instead of broad VPN, DNS filtering |
| **Workload** | [mTLS](../mTLS/README.md) + workload identity (SPIFFE), service-mesh authz policy |
| **Application** | Per-request authorization ([RBAC/ABAC](../Security%20%26%20Observability/REAME.md)), secure SDLC |
| **Data** | Classification, encryption at rest/in transit, DLP, key management |
| **Visibility & automation** | Central logs, [OpenTelemetry](../OpenTelemetry/README.md), SIEM, automated response |

## 8. Implementation roadmap

```mermaid
flowchart LR
    A[1. Inventory<br/>users, devices, apps,<br/>data flows] --> B[2. Strong identity<br/>SSO + MFA everywhere]
    B --> C[3. Device trust<br/>posture signals]
    C --> D[4. Protect apps first<br/>ZTNA / identity-aware proxy<br/>instead of VPN]
    D --> E[5. Micro-segment<br/>east-west + mTLS]
    E --> F[6. Continuous monitoring<br/>& adaptive policy]
    F --> G[7. Automate response<br/>and iterate]
```

Treat it as a **journey**, not a product: start with the highest-value assets and expand. (CISA's Zero Trust Maturity Model similarly scores progress from *Traditional → Initial → Advanced → Optimal* across identity, devices, networks, applications/workloads and data — general knowledge, not fetched.)

## 9. Zero Trust in a microservice system

```mermaid
sequenceDiagram
    participant U as User
    participant GW as API Gateway (PEP)
    participant IdP as IdP / AS
    participant A as Service A
    participant B as Service B
    U->>IdP: Login (MFA, device posture)
    IdP-->>U: Short-lived access token
    U->>GW: Request + token
    GW->>GW: Validate token, check policy (user, device, risk)
    GW->>A: Forward over mTLS + propagated identity
    A->>A: Authorize (RBAC/ABAC) for this action
    A->>B: Call over mTLS (SPIFFE identity), downscoped token
    B->>B: AuthorizationPolicy: may A call this?
    B-->>A: Response
    Note over GW,B: Every hop authenticated, authorized, logged
```

## 10. Pitfalls

| Pitfall | Why it hurts |
|---|---|
| Treating Zero Trust as a product you buy | It's an architecture and operating model |
| "Big bang" rollout | Breaks workflows; start with a crown-jewel app |
| MFA only at login, no continuous evaluation | Session hijack stays valid |
| Ignoring service-to-service traffic | Attackers move laterally via workloads |
| Overly broad service accounts / long-lived secrets | Defeats least privilege (see secrets management) |
| No telemetry | You can't make risk-based decisions or detect abuse |
| Poor user experience | Users find bypasses |

## 11. Interview Q&A

**Q: What does "never trust, always verify" mean in practice?**
Every request is authenticated and authorized using identity, device and context, regardless of network location; access is least-privilege and short-lived.

**Q: Zero Trust vs VPN?**
VPN grants network-level access after one login; Zero Trust grants per-application access via an identity-aware broker, continuously evaluated.

**Q: What are PE, PA and PEP?**
Policy Engine decides, Policy Administrator executes/communicates the decision, Policy Enforcement Point sits in the data path and enforces it.

**Q: How does Zero Trust apply inside a Kubernetes cluster?**
mTLS with workload identity, deny-by-default NetworkPolicy and AuthorizationPolicy, short-lived tokens, secrets from a vault.

**Q: Is Zero Trust "no perimeter"?**
No — it moves enforcement from one big network perimeter to many small perimeters around each resource.

## 12. Key takeaways
- **No implicit trust from network location.**
- Three principles: **verify explicitly, least privilege, assume breach**.
- Architecture: **PE + PA + PEP** fed by identity, device, and threat signals.
- Authenticate *and* authorize **per session / per request**; protect **resources, not segments**.
- It's a **journey**: identity first, then devices, apps, segmentation, monitoring.

---

## Sources
- NIST SP 800-207, *Zero Trust Architecture* — <https://csrc.nist.gov/pubs/sp/800/207/final>
- Microsoft Learn, *Zero Trust security* — <https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview> (both images)

> **Note on provenance:** The NIST abstract points (no implicit trust, minimise uncertainty, authentication/authorization as discrete pre-session functions, protect resources not segments) and Microsoft's three principles / framework outline come from the pages fetched. The two Microsoft images returned HTTP 200 when checked. The seven tenets, the PE/PA/PEP architecture detail, deployment approaches, the CISA maturity-model note, Mermaid diagrams, tables, pitfalls and Q&A are from the author's general knowledge, not from fetched pages — verify against the NIST PDF if you need exact wording.
