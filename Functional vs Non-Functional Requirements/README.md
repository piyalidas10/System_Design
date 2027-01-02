# Functional vs Non-Functional Requirements

> *Functional requirements define **what** a system does. Non-functional requirements define **how well** it does it. Together they drive every other decision in a system design.*

---

## Table of Contents
1. [Functional Requirements](#1-functional-requirements)
2. [Gathering Functional Requirements](#2-gathering-functional-requirements)
3. [Non-Functional Requirements](#3-non-functional-requirements)
4. [Trade-offs Between Requirements](#4-trade-offs-between-requirements)
5. [Functional vs Non-Functional at a Glance](#5-functional-vs-non-functional-at-a-glance)
6. [Key Takeaways](#6-key-takeaways)

---

## 1. Functional Requirements

Functional requirements are the **features and capabilities users directly interact with**. They are the foundation of any system design.

"Build a chat application" is **not** a requirement. It is a vague idea. The real functional requirements look like this:

- Users can send text messages.
- Users can see when messages are delivered.
- Users can create group chats.
- Messages are searchable.

Each one has large design implications, and each needs to be probed further.

**Example: "Users can send messages"**

| Question | Architectural impact |
|---|---|
| Text only, or images, videos, files? | Video means storage, transcoding and streaming |
| Maximum message size? | Limits, chunking, upload path |
| Do messages expire? | TTL and cleanup jobs |
| Can messages be edited after sending? | Versioning, update propagation |

Text-only is simple. Video support changes the architecture significantly. So the architect's first job is to **clarify functional requirements thoroughly**.

---

## 2. Gathering Functional Requirements

### 2.1 Start with user stories

Ask: *who uses the system and what do they want to do?*

**E-commerce platform**

| User | Needs |
|---|---|
| Buyer | Search products, view details, add to cart, pay, track orders |
| Seller | List products, manage inventory, view sales reports, handle returns |
| Administrator | Manage users, monitor transactions, generate analytics, handle disputes |

This gives a concrete list of what the system must do, which is far better than "build an e-commerce site".

### 2.2 Define scope and boundaries (MVP)

A YouTube-like platform could have hundreds of features: upload, playback, comments, likes, playlists, subscriptions, live streaming, monetization. You cannot build everything at once, so split them into **must-haves** and **nice-to-haves**.

```mermaid
flowchart LR
    V1["v1 (MVP)<br/>Upload + Playback"] --> V2["Later<br/>Comments, likes, playlists"] --> V3["Much later<br/>Live streaming, monetization"]
```

This is the **Minimum Viable Product (MVP)**.

### 2.3 Make requirements measurable and testable

| Vague | Specific |
|---|---|
| Users can upload videos quickly | A 100 MB video uploads within 2 minutes on standard broadband |
| Search should be good | Search returns relevant results within 200 ms for 95% of queries |

Specificity drives architecture. Fast uploads might call for resumable uploads, multiple upload servers and CDN integration.

### 2.4 Find the hidden requirements

These are the ones people forget. They often cause **major redesigns** if caught late.

**Social media platform**
- Can users delete posts? What happens to the comments on a deleted post?
- Can profiles be private? Who can see what?
- If user A blocks user B, what does user B see?

**Ride-sharing app (Uber-like)**

Obvious: request rides, drivers accept, GPS tracking, payments. Less obvious:
- A driver cancels after accepting.
- Payment fails after the ride.
- GPS signal is lost mid-ride.
- Surge pricing.
- Scheduling rides for later.

Every one of these scenarios becomes a functional requirement. Experienced architects spend a lot of time in the requirements phase, asking questions and clarifying assumptions.

### 2.5 Constraints inside functional requirements

Some requirements are also constraints.

| Requirement | Design impact |
|---|---|
| Support 10 million active users | Distributed systems, load balancing, database sharding |
| Messages are end-to-end encrypted | Cannot store plaintext, so no server-side search |

### 2.6 Requirements evolve

Text posts become text with emoji, then images, then videos, then disappearing stories. Anticipate the evolution and make thoughtful decisions that do not lock you into a corner. This does **not** mean over-engineering.

---

## 3. Non-Functional Requirements

Non-functional requirements (NFRs) are **quality attributes**. A system can have every feature working, but if a page takes 30 seconds to load, nobody will use it.

**Instagram example**

| Functional requirement | Users can upload photos |
|---|---|
| Performance | Photo uploads in under 3 s on a decent connection |
| Scalability | Handles 500 million photo uploads per day |
| Reliability | Photos are never lost once uploaded |
| Availability | Service is up 99.9% of the time |

These attributes separate a prototype from a production system.

### 3.1 Performance

How fast the system responds, measured as response time or latency.

- Amazon found every **100 ms** of latency cost about **1%** of sales.
- Google found a **500 ms** delay in search results caused a **20%** traffic drop.

Typical targets:
- Web pages load in under 2 s.
- API calls respond in under 200 ms.
- Database queries complete in under 100 ms.

### 3.2 Scalability

The ability to handle increased load gracefully. A system that works for 100 users must also work for 1 million.

- **Vertical scaling**: add more power to existing machines.
- **Horizontal scaling**: add more machines.

*Example:* a Netflix-like service with 200 million total users (not all watching at once). During a popular release, traffic spikes to about 10x normal, and the system scales automatically.

### 3.3 Availability

How often the system is operational, expressed in "nines".

| Availability | Nines | Downtime per year |
|---|---|---|
| 99% | Two | ~3.65 days |
| 99.9% | Three | ~8.76 hours |
| 99.99% | Four | ~52 minutes |
| 99.999% | Five | ~5 minutes |

Each extra nine costs exponentially more. Going from three to four nines might double infrastructure cost, so decide what your business actually needs.

### 3.4 Reliability

The system performs **correctly even when things go wrong**. Servers crash, networks fail, databases have issues, and a reliable system keeps working.

*Example:* Amazon's shopping cart data is replicated across multiple servers and data centers. If one fails, another takes over seamlessly and the cart is never lost.

> Availability asks "is it up?". Reliability asks "does it behave correctly, including under failure?".

### 3.5 Security

The system must protect user data, not just work.

- **Authentication**: users are who they claim to be.
- **Authorization**: users can only access what they are allowed to.
- **Encryption**: data protected in transit and at rest.
- **Audit logging**: who did what, and when.

Poor security loses user trust and can cost billions in fines and legal fees (Facebook's data breaches are the cautionary example).

### 3.6 Maintainability

How easy it is to modify and update the system. Hard-to-maintain systems get more expensive over time.

- Code is well documented and easy to understand.
- New features can be added without breaking existing ones.
- Bugs are fixed quickly.
- Different teams can work on different parts independently.

### 3.7 Usability

The user experience. The system should be intuitive, error messages helpful rather than cryptic, and the interface should work across devices and screen sizes. Google Search is the gold standard: one text box, one button, with complex queries hidden behind it.

### 3.8 Operational requirements

- Monitoring, to know when things go wrong.
- Logging, to debug issues.
- Backup and recovery procedures.
- Deployment processes that minimize downtime.

### 3.9 Be specific and measurable

| Vague | Specific |
|---|---|
| The system should be fast | Respond within 200 ms for 99% of requests |
| The system should handle many users | Handle 100,000 concurrent users with under 1% error rate |

---

## 4. Trade-offs Between Requirements

NFRs often **conflict**. This is where the art of system design lies.

| If you want... | You may have to pay with... |
|---|---|
| Higher availability | More redundancy, so higher cost |
| Better performance | Relaxing some security checks |
| Perfect consistency | Lower availability (see the CAP theorem) |

Choose based on the business context:

| System | Prioritizes | Accepts |
|---|---|---|
| Banking | Security and consistency | A few extra seconds per transaction, because the money is safe |
| Social media feed | Performance and availability | Different users seeing slightly different feeds, as long as the app loads fast |

---

## 5. Functional vs Non-Functional at a Glance

| Aspect | Functional | Non-functional |
|---|---|---|
| Defines | **What** the system does | **How well** it does it |
| Focus | Features and capabilities | Quality attributes |
| Visible to users as | Things they can do | How the system feels and holds up |
| Examples | Upload a photo, send a message, pay | Latency, scalability, availability, security |
| Example statement | Users can create group chats | Message delivery p99 latency is under 200 ms |
| Risk if missed | Redesign of the system | A prototype that cannot run in production |

---

## 6. Key Takeaways

- Functional requirements define **what** the system does. They must be specific, measurable, cover all user types and include edge cases and failure scenarios.
- Prioritize into **must-haves vs nice-to-haves** and define the MVP.
- Hunt for **hidden requirements** such as delete, privacy, blocking, cancellations and payment failures.
- Non-functional requirements define **how well** it works: performance, scalability, availability, reliability, security, maintainability, usability and operations.
- NFRs **conflict**, so you must understand the trade-offs and choose for your specific situation.
- Always quantify: "200 ms for 99% of requests", not "fast".
- Next topic: back-of-the-envelope calculations, which are quick estimates of system requirements using simple math.
