# Service Mesh

> A **service mesh** is an **infrastructure layer that gives applications capabilities like zero-trust security, observability, and advanced traffic management, without code changes.** **Istio** is the most widely used one — founded by Google, IBM and Lyft in 2016 and a graduated CNCF project. (Source: [istio.io — The Istio service mesh](https://istio.io/latest/about/service-mesh/))

## Table of Contents
1. [Why a service mesh](#1-why-a-service-mesh)
2. [Core idea: data plane and control plane](#2-core-idea-data-plane-and-control-plane)
3. [Istio architecture](#3-istio-architecture)
4. [Sidecar vs ambient mode](#4-sidecar-vs-ambient-mode)
5. [Traffic management](#5-traffic-management)
6. [Security](#6-security)
7. [Observability](#7-observability)
8. [L4 vs L7 features](#8-l4-vs-l7-features)
9. [Mesh vs API gateway vs Kubernetes Service](#9-mesh-vs-api-gateway-vs-kubernetes-service)
10. [Other meshes](#10-other-meshes)
11. [When to adopt it](#11-when-to-adopt-it)
12. [Pitfalls](#12-pitfalls)
13. [Interview Q&A](#13-interview-qa)
14. [Key takeaways](#14-key-takeaways)
15. [Sources](#sources)

---

## 1. Why a service mesh

In a [microservices](../Microservices/README.md) system, every service needs the same cross-cutting capabilities: retries, timeouts, [circuit breaking](../circuit%20breaker/README.md), load balancing, [mTLS](../mTLS/README.md), authorization, metrics, tracing. Implementing them in each service's code, in each language, is repetitive and error-prone.

A mesh moves them **out of the application and into the platform**:

```mermaid
flowchart LR
    subgraph Before["Without a mesh: logic in every app"]
      A1[Service A<br/>retry + TLS + metrics + auth code] --> B1[Service B<br/>retry + TLS + metrics + auth code]
    end
    subgraph After["With a mesh: logic in proxies"]
      A2[Service A<br/>business code only] --> PA[Proxy]
      PA == mTLS, retries, telemetry ==> PB[Proxy]
      PB --> B2[Service B<br/>business code only]
    end
```

The Istio site describes the overall idea:

![Service mesh — Istio](https://istio.io/latest/img/service-mesh.svg)

*Image: istio.io — "By using application proxies, Istio lets you program application-aware traffic management, incredible observability, and robust security capabilities into your network."*

## 2. Core idea: data plane and control plane

Per the Istio docs, a mesh is logically split into two planes:

- The **data plane** — the set of proxies that mediate and control all network communication between microservices, and collect and report telemetry on all mesh traffic.
- The **control plane** — manages and configures the proxies to route traffic.

```mermaid
flowchart TB
    subgraph CP["Control plane (Istiod)"]
      SD[Service discovery]
      CFG[Config → proxy config]
      CA[Certificate Authority]
    end
    subgraph DP["Data plane"]
      P1[Proxy] <--> P2[Proxy]
      P2 <--> P3[Proxy]
    end
    CP -- xDS config + certs --> P1
    CP -- xDS config + certs --> P2
    CP -- xDS config + certs --> P3
    P1 & P2 & P3 -. telemetry .-> OBS[(Prometheus / tracing backend)]
```

## 3. Istio architecture

Istio's official architecture diagram (sidecar mode):

![Istio architecture in sidecar mode](https://istio.io/latest/docs/ops/deployment/architecture/arch.svg)

*Image: istio.io — Architecture.*

### Envoy (data plane)
Istio uses an extended version of the **Envoy** proxy — a high-performance C++ proxy that mediates all inbound and outbound traffic for services in the mesh. Envoy proxies are the only Istio components that interact with data-plane traffic. Built-in features listed by the docs include:

- Dynamic service discovery and load balancing
- TLS termination
- HTTP/2 and gRPC proxying
- Circuit breakers and health checks
- Staged rollouts with %-based traffic split
- Fault injection
- Rich metrics

Sidecar deployment lets you add these capabilities to an existing deployment **without re-architecting or rewriting code**. A pluggable **WebAssembly** extension model allows custom policy and telemetry.

### Istiod (control plane)
Istiod provides **service discovery, configuration and certificate management**:
- Converts high-level routing rules into Envoy-specific configuration and propagates it to sidecars at runtime.
- Abstracts platform-specific discovery (Kubernetes, VMs) into one standard format.
- Acts as a **Certificate Authority**, issuing certificates that enable secure **mTLS** in the data plane.
- Enables policies based on **service identity** rather than unstable L3/L4 network identifiers.

## 4. Sidecar vs ambient mode

Istio supports two data-plane modes:

- **Sidecar mode** — an Envoy proxy is deployed with each pod (or alongside VM workloads). Used since Istio's first release (2017); battle-tested but with resource cost and operational overhead. Every proxy handles both L4 and L7.
- **Ambient mode** — launched in 2022 to address sidecar shortcomings; production-ready for single-cluster use since Istio 1.22. Traffic goes through a per-node **L4-only proxy (ztunnel)**; apps opt in to a per-namespace Envoy **waypoint proxy** for L7 features.

```mermaid
flowchart LR
    subgraph Sidecar["Sidecar mode"]
      direction LR
      subgraph PodA[Pod A]
        AppA[App] --- SA[Envoy sidecar L4+L7]
      end
      subgraph PodB[Pod B]
        AppB[App] --- SB[Envoy sidecar L4+L7]
      end
      SA == mTLS ==> SB
    end
    subgraph Ambient["Ambient mode"]
      direction LR
      subgraph Node1[Node 1]
        AA[App A] --- Z1[ztunnel L4]
      end
      subgraph Node2[Node 2]
        AB[App B] --- Z2[ztunnel L4]
      end
      Z1 == HBONE mTLS ==> W[Waypoint proxy<br/>optional L7] ==> Z2
    end
```

Comparison from the Istio docs:

| | Sidecar | Ambient |
|---|---|---|
| Adding workloads | Label namespace **and restart pods** | Label namespace — **no restart** |
| Adoption | Binary: injected or not | Gradual: L4 always on, L7 added by configuration |
| Proxy lifecycle | Managed by app developer | Platform administrator |
| Resource use | Wasteful: provision for worst case per pod | Waypoints autoscale; one waypoint can serve many replicas |
| Average resource cost | Large | Small |
| Latency (p90/p99) | 0.63–0.88 ms | ztunnel 0.16–0.20 ms; waypoint 0.40–0.50 ms |
| L7 processing steps | 2 (source + destination sidecar) | 1 (destination waypoint) |
| Security model | Strongest: each workload has its own keys | Strong: node agent holds only keys for workloads on that node |
| Compromised app pod exposes mesh keys | Yes | No |
| Kubernetes Jobs | Complicated by long-lived sidecar | Transparent |
| Platforms | Kubernetes (any CNI) and VMs | Kubernetes (any CNI) |
| Support | Stable, including multi-cluster | Stable, **single-cluster only** |

The fetched docs also list features available in sidecar mode but not yet in ambient: sidecar-to-waypoint interoperability, multi-cluster, multi-network and VM support. Ambient is evolving quickly — check the current page.

## 5. Traffic management

What the mesh can do for traffic, because every request passes through a proxy:

| Feature | Example |
|---|---|
| Request routing | Route by header, path, version |
| Traffic shifting / canary | 90% → v1, 10% → v2 |
| Timeouts and retries | Per request, with budgets |
| Circuit breaking and outlier detection | Eject unhealthy endpoints |
| Fault injection | Delay or abort X% of requests to test resilience |
| Mirroring | Copy live traffic to a shadow version |
| Rate limiting | Local or global |
| Ingress / egress control | Gateways at the mesh edge |
| Locality-aware load balancing | Prefer same-zone endpoints, fail over |

Canary example (illustrative):

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: { host: reviews, subset: v1 }
      weight: 90
    - destination: { host: reviews, subset: v2 }
      weight: 10
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - name: v1
    labels: { version: v1 }
  - name: v2
    labels: { version: v2 }
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
```

```mermaid
flowchart LR
    C[Caller] --> VS{VirtualService<br/>90 / 10}
    VS -- 90% --> V1[reviews v1]
    VS -- 10% --> V2[reviews v2]
```

> The YAML follows Istio's documented `VirtualService` / `DestinationRule` shape but was not applied to a cluster here.

## 6. Security

Istio's pitch is "secure by default": **workload identity, mutual TLS and strong policy controls**.

```mermaid
sequenceDiagram
    participant A as Service A + proxy
    participant I as Istiod (CA)
    participant B as Service B + proxy
    A->>I: CSR (workload identity)
    I-->>A: Short-lived X.509 cert (SPIFFE ID from service account)
    B->>I: CSR
    I-->>B: Short-lived X.509 cert
    A->>B: mTLS connection (both verify certs)
    B->>B: AuthorizationPolicy: may A call GET /orders ?
    B-->>A: 200 / 403
```

- **Service-to-service authentication** — SPIFFE identity via short-lived mTLS certificates encoding the service account. See [mTLS](../mTLS/README.md#4-service-mesh-mtls-istio).
- **Service-to-service authorization** — `AuthorizationPolicy`; at L4 e.g. "A can call B"; at L7 e.g. "A can GET /foo on B only with an end-user credential that has the READ scope".
- **End-user authentication** — local JWT validation and OAuth/OIDC flows (see [OAuth](../OAuth/README.md), [OIDC](../OIDC/README.md)).
- **External authorization** — delegate per-request decisions to a service such as OPA.

This directly implements the workload layer of [Zero Trust](../Zero%20Trust/README.md).

## 7. Observability

Because all traffic passes through proxies, the mesh produces telemetry **without app changes**:

| Signal | L4 (ztunnel) | L7 (sidecar / waypoint) |
|---|---|---|
| Metrics | TCP only: bytes, packets | **RED**: request Rate, Errors, Duration |
| Logging | Network 5-tuple, bytes | Full request metadata |
| Tracing | Not today | Envoy participates in distributed tracing |

Integrations: **Prometheus**, **Grafana**, **Jaeger**, **Zipkin**, **Kiali** (mesh topology), and OpenTelemetry for traces/logs. Note: apps must still **propagate trace headers** (e.g. W3C `traceparent`) between inbound and outbound calls — the proxy cannot link them for you. See [OpenTelemetry](../OpenTelemetry/README.md#5-context-propagation) and [SLO](../SLO/README.md) (RED metrics feed SLIs).

## 8. L4 vs L7 features

From the Istio docs, L7 processing costs substantially more than L4, so only pay for it where needed:

| | L4 | L7 |
|---|---|---|
| Encryption | mTLS between all pods | (identity is TLS-based) |
| Authorization | Network + identity (A can call B, CIDR rules) | Method/path/JWT-scope rules |
| Load balancing | Per connection | **Per request** (canary, gRPC) |
| Circuit breaking | TCP only | HTTP settings too |
| Retries / timeouts | Connection establishment | Per request |
| Fault injection | Not possible | Delays, aborts |
| Mirroring | No | Yes |
| Rate limiting | Connection level | Per request |

Many teams adopt the mesh first for **zero-trust L4 (mTLS)**, then enable L7 selectively.

## 9. Mesh vs API gateway vs Kubernetes Service

| | API Gateway | Service Mesh | K8s Service / kube-proxy |
|---|---|---|---|
| Traffic direction | **North–south** (clients → system) | **East–west** (service → service) | East–west, basic |
| Concerns | Auth, rate limit, API keys, routing, aggregation | mTLS, retries, traffic shifting, telemetry | L4 load balancing / discovery |
| Audience | External API consumers | Internal services | Cluster |
| Deployed | Edge | Beside every workload / per node | Cluster-wide |

They are complementary; the mesh's own **ingress gateway** often fronts the mesh, and an API gateway may sit in front of that.

## 10. Other meshes

| Mesh | Notes (general knowledge) |
|---|---|
| **Istio** | Feature-rich, Envoy-based; sidecar and ambient |
| **Linkerd** | Lightweight, Rust-based micro-proxy, simpler to operate |
| **Consul Connect** | Integrates with HashiCorp Consul; multi-platform |
| **Cilium Service Mesh** | eBPF-based, sidecar-less options |
| **AWS App Mesh / cloud-native meshes** | Managed variants; check current availability |

## 11. When to adopt it

Adopt when:
- Dozens+ of services, multiple languages, and inconsistent resilience/security code.
- You need **mTLS everywhere** (compliance, [Zero Trust](../Zero%20Trust/README.md)) with automatic cert rotation.
- You want canary/blue-green and traffic policy without app changes.
- You need uniform golden-signal telemetry.

Avoid / defer when:
- Few services; a library + ingress is enough.
- Team lacks Kubernetes and ops maturity — a mesh adds components, CRDs and failure modes.
- Latency/resource budgets are extremely tight (consider ambient / L4-only).

## 12. Pitfalls

| Pitfall | Fix |
|---|---|
| Treating the mesh as a silver bullet | It doesn't fix bad service design or missing trace-header propagation |
| Retries on non-idempotent calls / retry storms | Idempotency keys, retry budgets, [circuit breakers](../circuit%20breaker/README.md) |
| Sidecar resource overhead | Right-size, scope sidecar config, consider ambient |
| Jumping to `STRICT` mTLS blindly | Migrate with `PERMISSIVE` first |
| Control plane as single point of failure | Run HA; data plane keeps last-known config |
| Config sprawl, hard debugging | `istioctl analyze`, Kiali, standard conventions |
| Mesh and app both retrying | Retry in one layer only |
| Server-first protocols (e.g. some DBs) in sidecar mode | Need explicit configuration |

## 13. Interview Q&A

**Q: What problem does a service mesh solve?**
Uniform, language-agnostic handling of traffic management, security (mTLS, authz) and telemetry for service-to-service calls, without changing application code.

**Q: Data plane vs control plane?**
Data plane = proxies handling traffic and emitting telemetry. Control plane (Istiod) = discovery, config distribution, certificate authority.

**Q: Sidecar vs ambient?**
Sidecar = Envoy per pod: strongest per-workload isolation, higher resource cost, pod restarts. Ambient = per-node L4 ztunnel + optional L7 waypoints: lower cost, gradual adoption, no restarts.

**Q: How does a mesh give mTLS?**
Istiod issues short-lived SPIFFE-identity certs to each proxy; proxies establish mTLS and enforce `PeerAuthentication` and `AuthorizationPolicy`.

**Q: Service mesh vs API gateway?**
Gateway handles north–south client traffic; mesh handles east–west service traffic. Often used together.

**Q: Can the mesh do distributed tracing alone?**
It generates spans for each hop, but the application must forward trace headers so the spans join into one trace.

## 14. Key takeaways
- A mesh = **infrastructure layer** adding security, observability and traffic control **without code changes**.
- **Data plane** (Envoy/ztunnel) does the work; **control plane** (Istiod) configures and issues certs.
- **Sidecar** = isolation, cost; **ambient** = lighter, gradual L4→L7.
- Biggest wins: **automatic mTLS**, **canary/traffic shifting**, **uniform golden-signal telemetry**.
- Adopt only when scale and operational maturity justify the extra moving parts.

---

## Sources
- Istio — The Istio service mesh (what a mesh is, features) — <https://istio.io/latest/about/service-mesh/>
- Istio — Architecture (Envoy, Istiod, diagram) — <https://istio.io/latest/docs/ops/deployment/architecture/>
- Istio — Sidecar or ambient? (modes, comparison tables, L4 vs L7) — <https://istio.io/latest/docs/overview/dataplane-modes/>
- Istio — Security concepts — <https://istio.io/latest/docs/concepts/security/>

> **Note on provenance:** The definition, plane split, Envoy/Istiod descriptions and feature lists, sidecar/ambient comparison (including latency figures) and the L4-vs-L7 tables come from the Istio documentation — I read the page sources from the istio.io GitHub repository because the rendered pages returned only navigation. Both Istio images returned HTTP 200 when checked. The Mermaid diagrams, the mesh-vs-gateway table, the other-meshes list, adoption advice, pitfalls and Q&A are general knowledge / author synthesis. The YAML was **not** applied to a cluster. Istio is evolving fast (ambient limitations in particular) — verify against the current docs.
