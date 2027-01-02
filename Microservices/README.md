# Microservices Architecture

> **Microservice Architecture** structures an application as a set of **two or more independently deployable, loosely coupled services**. Each service consists of one or more subdomains and is owned by the team that owns those subdomains. (Source: [microservices.io — Pattern: Microservice Architecture](https://microservices.io/patterns/microservices.html))

## Table of Contents
1. [The problem it solves](#1-the-problem-it-solves)
2. [The solution](#2-the-solution)
3. [Example: e-commerce](#3-example-e-commerce)
4. [The forces (dark energy and dark matter)](#4-the-forces-dark-energy-and-dark-matter)
5. [Benefits and drawbacks](#5-benefits-and-drawbacks)
6. [Monolith vs microservices](#6-monolith-vs-microservices)
7. [Communication](#7-communication)
8. [Distributed data: database per service](#8-distributed-data-database-per-service)
9. [Service collaboration patterns](#9-service-collaboration-patterns)
10. [Supporting patterns](#10-supporting-patterns)
11. [Known uses](#11-known-uses)
12. [When NOT to use microservices](#12-when-not-to-use-microservices)
13. [Pitfalls](#13-pitfalls)
14. [Interview Q&A](#14-interview-qa)
15. [Key takeaways](#15-key-takeaways)
16. [Sources](#sources)

---

## 1. The problem it solves

You are building a business-critical application and must **deliver changes rapidly, frequently and reliably** (measured by the DORA metrics). The engineering organisation is made of small, loosely coupled, cross-functional teams practising continuous deployment. The question the pattern answers:

> *How do we organise the subdomains into one or more deployable/executable components?*

A **subdomain** is an implementable slice of business capability: business logic (entities/aggregates and rules) plus adapters that talk to the outside world.

![Teams own subdomains](https://microservices.io/i/posts/teams-own-subdomains.png)

*Image: microservices.io.*

## 2. The solution

Structure the application as independently deployable, loosely coupled services. Each subdomain belongs to exactly one service (except shared library subdomains). A service is owned by the team that owns its subdomains, usually with its own source repo and its own deployment pipeline (build → test → deploy).

![Microservices, teams and subdomains](https://microservices.io/i/posts/microservices-teams-subdomains.png)

*Image: microservices.io.*

An **API gateway** is typically the entry point. Some operations are local to one service; others span services and are implemented with the *service collaboration patterns* (section 9).

```mermaid
flowchart LR
    C[Clients<br/>web / mobile / partners] --> GW[API Gateway]
    GW --> S1[Order Service]
    GW --> S2[Customer Service]
    GW --> S3[Catalog Service]
    S1 --- D1[(Orders DB)]
    S2 --- D2[(Customers DB)]
    S3 --- D3[(Catalog DB)]
    S1 -. events .-> MQ{{Message broker}}
    MQ -. events .-> S4[Shipping Service]
    S4 --- D4[(Shipping DB)]
```

## 3. Example: e-commerce

microservices.io uses a fictitious e-commerce app that takes orders, verifies inventory and available credit, and ships them. It has a `StoreFrontUI` plus backend services for checking credit, maintaining inventory and shipping orders.

![E-commerce microservice architecture](https://microservices.io/i/Microservice_Architecture.png)

*Image: microservices.io.*

## 4. The forces (dark energy and dark matter)

The pattern page describes ten forces that shape how you group subdomains into services. They are the heart of deciding "how micro?".

| **Dark energy** — pushes toward *more, smaller* services | **Dark matter** — pulls toward *fewer, bigger* services |
|---|---|
| **Simple components** — few subdomains are easier to understand | **Simple interactions** — local operations are easier to troubleshoot than distributed ones |
| **Team autonomy** — develop, test, deploy independently | **Efficient interactions** — avoid many network round trips and large transfers |
| **Fast deployment pipeline** — small components build and test fast | **Prefer ACID over BASE** — one transaction beats eventually consistent sagas |
| **Support multiple tech stacks** — and evolve them independently | **Minimise runtime coupling** — better availability and latency |
| **Segregate by characteristics** — scale, availability, security needs | **Minimise design-time coupling** — avoid lock-step changes |

![Dark energy and dark matter forces](https://microservices.io/i/posts/dark-energy-dark-matter/Dark_Energy_Dark_Matter_overview.png)

*Image: microservices.io — the overview of the forces.*

Chris Richardson's **Assemblage** process uses these forces to decide between a monolith and a microservice architecture, and to define a good service architecture. The goal is to avoid the potential drawbacks: complex or inefficient interactions, complex eventually consistent transactions, and tight runtime coupling.

## 5. Benefits and drawbacks

**Benefits** (from microservices.io)
- **Simple services** — few subdomains each, easier to understand and maintain.
- **Team autonomy** — develop, test, deploy independently.
- **Fast deployment pipeline** — small services test and deploy quickly.
- **Multiple technology stacks** — different services, different stacks, upgraded independently.
- **Segregate by characteristics** — scale, availability and security tuned per service.

**Potential drawbacks**
- Distributed operations can be complex and hard to troubleshoot.
- Some distributed operations may be inefficient.
- Eventually consistent (non-ACID) transactions, because loose coupling requires a **database per service**.
- Tight runtime coupling reduces availability.
- Risk of tight design-time coupling → time-consuming lockstep changes.

## 6. Monolith vs microservices

| | Monolith | Microservices |
|---|---|---|
| Deployable unit | One | Many, independent |
| Data | One shared DB, ACID transactions | Database per service, eventual consistency |
| Team scaling | Teams collide in one codebase | Team-per-service autonomy |
| Tech stack | One | Per service |
| Failure blast radius | Whole app | Isolated (if designed well) |
| Operational complexity | Low | High (networking, observability, deployment) |
| Latency | In-process calls | Network calls |
| Best for | Small teams, early products | Large orgs, fast-changing, independently scaling domains |

Per microservices.io, monolithic architecture is the *alternative*, and the outcome of Assemblage can be either — microservices are not automatically the right answer.

```mermaid
flowchart LR
    M[Monolith<br/>one deployable] -- grows, teams collide --> D{Is the pain real?}
    D -- no --> M
    D -- yes --> S[Split along subdomain / bounded-context boundaries]
    S --> MS[Microservices]
```

## 7. Communication

| Style | Examples | Use for | Coupling |
|---|---|---|---|
| **Remote Procedure Invocation** (synchronous) | REST, gRPC | Queries, request/response | Higher runtime coupling |
| **Messaging** (asynchronous) | Kafka, RabbitMQ, SQS | Events, commands, sagas | Lower runtime coupling |

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant O as Order Service
    participant MQ as Broker
    participant I as Inventory Service
    C->>GW: POST /orders
    GW->>O: create order (sync)
    O->>O: save order (PENDING)
    O-->>MQ: publish OrderCreated (async)
    GW-->>C: 202 Accepted
    MQ-->>I: OrderCreated
    I->>I: reserve stock
    I-->>MQ: StockReserved
    MQ-->>O: StockReserved → mark CONFIRMED
```

Related patterns for finding instances: **Client-side discovery** and **Server-side discovery**.

## 8. Distributed data: database per service

Loose coupling requires each service to own its data and expose it only via its API. No other service reads its tables. The price: you lose cross-service ACID transactions and joins, which is why microservices.io says distributed operations must be built from **local transactions** coordinated by the patterns below.

## 9. Service collaboration patterns

Four patterns implement distributed operations:

![Service collaboration patterns](https://microservices.io/i/patterns/data/service-collaboration-patterns.png)

*Image: microservices.io.*

| Pattern | What it does |
|---|---|
| **[Saga](../Saga/README.md)** | Implements a distributed *command* as a series of local transactions |
| **Command-side replica** | Replicates read-only data into the service that handles a command |
| **API composition** | Implements a distributed *query* as a series of local queries |
| **CQRS** | Implements a distributed *query* with a read model built from events |

Saga, command-side replica and CQRS use asynchronous messaging; services typically use the **Transactional Outbox** pattern to atomically update their database *and* send a message.

## 10. Supporting patterns

microservices.io groups many patterns around the core pattern:

![Patterns related to microservices](https://microservices.io/i/PatternsRelatedToMicroservices.jpg)

*Image: microservices.io.*

| Concern | Patterns |
|---|---|
| Reliability | [Circuit Breaker](../circuit%20breaker/README.md) |
| Security | Access Token (see [OAuth](../OAuth/README.md), [mTLS](../mTLS/README.md)) |
| Observability | Log aggregation, application metrics, audit logging, [distributed tracing](../OpenTelemetry/README.md), exception tracking, health check API, log deployments and changes |
| Entry point | API Gateway |
| Cross-cutting | Microservice chassis, externalised configuration |
| Deployment | Single service per host, multiple services per host |
| Testing | Service component test, service integration contract test |
| UI | Server-side page fragment composition, client-side UI composition |
| Network concerns at scale | [Service Mesh](../Service%20Mesh/README.md) |

## 11. Known uses

From microservices.io: most large-scale sites — **Netflix, Amazon, eBay** — evolved from monoliths to microservices / service-oriented architecture.

- **Netflix**: up to 30% of internet traffic; over a billion calls/day to its streaming API from 800+ device types; each API call fans out to an average of six backend calls.
- **Amazon**: moved from a two-tier architecture to hundreds of backend services; a page can call 100–150 services.
- **eBay**: independent applications per functional area (buying, selling); X-, Y-, Z-axis scaling at the database tier.

*(Figures as stated on the page, which itself dates from the early 2010s.)*

## 12. When NOT to use microservices

- Small team / early-stage product where you are still discovering the domain.
- No automated deployment pipeline, monitoring or on-call maturity.
- Strong transactional requirements across the whole domain (dark matter "prefer ACID").
- You cannot find stable subdomain boundaries — you'll get a *distributed monolith*.

A **modular monolith** is often the better first step.

## 13. Pitfalls

| Pitfall | Fix |
|---|---|
| Distributed monolith (services changed in lock-step) | Re-draw boundaries around subdomains; minimise design-time coupling |
| Shared database between services | Database per service |
| Chatty synchronous call chains | Combine services, use async events or API composition |
| No distributed tracing/logging | Adopt [OpenTelemetry](../OpenTelemetry/README.md) from day one |
| Cascading failures | Timeouts, retries, [circuit breakers](../circuit%20breaker/README.md), bulkheads |
| Distributed transactions with 2PC | Use [sagas](../Saga/README.md) |
| Too many tiny services | Use the forces to find the right granularity |
| Per-service security reinvented | Central IdP, [mTLS](../mTLS/README.md), [service mesh](../Service%20Mesh/README.md) |

## 14. Interview Q&A

**Q: What defines a microservice?**
Independently deployable, loosely coupled, owned by one team, encapsulating one or a few subdomains and owning its data.

**Q: How big should a service be?**
Driven by the forces: team autonomy and simplicity push smaller; efficient interactions, simple transactions and low coupling push bigger. Not by lines of code.

**Q: How do you handle a transaction across services?**
Saga: a sequence of local transactions with compensating actions; plus Transactional Outbox for reliable messaging.

**Q: How does a client get data from several services?**
API Gateway + API composition, or a CQRS read model.

**Q: Why database per service?**
To keep services loosely coupled and independently deployable; shared tables are hidden coupling.

**Q: What are the downsides?**
Operational and distributed-systems complexity: eventual consistency, network failures, debugging, versioning, testing.

**Q: Monolith first?**
Often yes — start modular, extract services when team/scale/deployment pain justifies it.

## 15. Key takeaways
- **Independently deployable + loosely coupled + team-owned**.
- Granularity is decided by the **forces**, not by fashion.
- **Database per service** → use **Saga / CQRS / API composition** for distributed operations.
- You need **observability, resilience and security** investments: tracing, circuit breakers, mTLS/mesh.
- Microservices solve *organisational scaling* problems; they add *distributed-systems* problems.

---

## Sources
- microservices.io, *Pattern: Microservice Architecture* — <https://microservices.io/patterns/microservices.html> (source of all seven images and of the forces, benefits/drawbacks, patterns and known-uses material)

> **Note on provenance:** The problem/solution statements, ten forces, benefits and drawbacks, four service-collaboration patterns, related-pattern list and the Netflix/Amazon/eBay facts come from the fetched microservices.io page. All seven image URLs returned HTTP 200 when checked. The monolith comparison table, communication sequence diagram, "when not to use", pitfalls and interview Q&A are general knowledge / author synthesis.
