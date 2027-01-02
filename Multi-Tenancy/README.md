# Multi-Tenancy

> A **multitenant solution** is used by multiple customers, or **tenants**. Tenants are distinct from users: multiple users from one organisation, company or group form a single tenant. (Source: [Azure Architecture Center — Architect multitenant solutions](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview))

Examples from Microsoft's guide: **B2B SaaS** (accounting, work tracking), **B2C** services (music streaming, photo sharing, social networks) and **enterprise platforms** such as a shared Kubernetes cluster used by several business units.

## Table of Contents
1. [Defining a tenant](#1-defining-a-tenant)
2. [Choosing a tenancy model](#2-choosing-a-tenancy-model)
3. [Tenants vs deployments](#3-tenants-vs-deployments)
4. [Isolation is a spectrum](#4-isolation-is-a-spectrum)
5. [Common tenancy models](#5-common-tenancy-models)
6. [Hosting and management models](#6-hosting-and-management-models)
7. [Data isolation patterns](#7-data-isolation-patterns) — shared database, schema per tenant, separate database, comparison
   - [7A. Tenant isolation across the whole stack](#7a-tenant-isolation-across-the-whole-stack)
   - [7B. Data security in a multi-tenant architecture](#7b-data-security-in-a-multi-tenant-architecture)
8. [Tenant context and request routing](#8-tenant-context-and-request-routing)
9. [Noisy neighbours](#9-noisy-neighbours)
10. [Multi-tenancy in Kubernetes](#10-multi-tenancy-in-kubernetes)
11. [Security, observability and billing](#11-security-observability-and-billing)
12. [Pitfalls](#12-pitfalls)
13. [Interview Q&A](#13-interview-qa)
14. [Key takeaways](#14-key-takeaways)
15. [Sources](#sources)

---

## 1. Defining a tenant

Before designing anything, decide what a tenant is.

- **B2B** — usually one tenant per customer organisation. But a customer may have divisions or regions with different requirements (→ several tenants), or want separate dev and prod instances. A tenant typically has many users.
- **B2C** — more complicated. Each consumer might be a tenant, but families, friends or clubs may need to share and manage data together (e.g. a music service with individual and family plans).

The definition changes what you emphasise:
- Tenants are **individuals/families** → personal data handling and **data-sovereignty** laws in each jurisdiction.
- Tenants are **businesses** → regulatory compliance, **data isolation** and meeting an **SLO** such as uptime (see [SLO](../SLO/README.md)).

## 2. Choosing a tenancy model

Microsoft stresses that this is **a commercial decision, not only a technical one**. Questions to ask:

| Question | Why it matters |
|---|---|
| **Business objectives** | Minimise cost per tenant, or maximise tenant experience? |
| **Compliance** | Will customers accept shared infrastructure at all? |
| **Scale** | Can a single-tenant design reach your growth targets? |
| **Automation** | How big is your ops team; how much can you automate? |
| **SLAs** | Do customers expect contractual guarantees? |

Rule of thumb from the guide: if you expect **many customers**, deploy **shared infrastructure** — otherwise you maintain a large, growing fleet. If you expect **few customers** or have **high isolation requirements**, dedicated single-tenant infrastructure may be appropriate, even though it costs more.

## 3. Tenants vs deployments

A **deployment** (also called a **supertenant** or **stamp**) is a set of infrastructure. A tenant maps to a deployment:

- **One-to-many** (many tenants → one deployment, tenants can move between deployments): typical consumer services; assign tenants randomly, geographically, or by *bin packing* (fill one instance, then start the next).
- **One-to-one** (each tenant has its own deployment): e.g. software for legal firms with regulatory demands.

When tenants share a deployment, **your application code plus a tenant identifier in the database** keeps their data apart. With dedicated deployments, infrastructure does most of that work.

You must keep a **tenant → deployment mapping** so requests are routed to the right place:

![Tenant to deployment mapping](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/media/tenancy-models/map-logical-physical.png)

*Image: Microsoft Learn — Tenancy models. Tenants A and B map to deployment 1; C and D to deployment 2.*

```mermaid
flowchart LR
    TA[Tenant A] & TB[Tenant B] & TC[Tenant C] & TD[Tenant D] --> MAP[(Tenant mapping<br/>tenant_id → deployment_id)]
    MAP -- A, B --> D1[Deployment 1<br/>web + DB]
    MAP -- C, D --> D2[Deployment 2<br/>web + DB]
```

## 4. Isolation is a spectrum

Don't treat isolation as on/off — it's a continuum from *shared nothing* to *shared everything*, and different layers of the same system can sit at different points.

![Isolation continuum](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/media/tenancy-models/isolated-shared.png)

*Image: Microsoft Learn — from fully isolated (separate compute, DBs, networking, domain names) to fully shared (everything shared).*

Isolation affects:

| Aspect | Effect of sharing more |
|---|---|
| **Security** | Risk of returning tenant X's data to tenant Y; need strong identity covering both tenant and user |
| **Cost** | Lower |
| **Performance** | May degrade as tenants grow; unusual usage patterns hurt others |
| **Reliability** | One component fault can cause an outage for all tenants |
| **Responsiveness to tenant needs** | Less per-tenant customisation; dedicated infra can be tailored and priced higher |

Layers can differ — e.g. a shared multitenant web app and shared application tier with queues, but **isolated databases, tables or blob containers** per tenant.

## 5. Common tenancy models

### 5.1 Automated single-tenant deployments
A dedicated set of infrastructure per tenant, created by automation (IaC / ARM APIs), ideally with the **Deployment Stamps** pattern.

![Automated single-tenant deployments](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/media/tenancy-models/automated-single-tenant-deployments.png)

- ✅ Strong data isolation; no noisy neighbour; progressive rollouts reduce system-wide outage risk.
- ❌ Low cost efficiency (100 tenants ≈ 100× cost); maintenance/updates time-consuming; cross-fleet reporting is hard.

### 5.2 Fully multitenant deployments
All components shared by all tenants.

![Fully multitenant deployments](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/media/tenancy-models/fully-multitenant-deployments.png)

- ✅ Cheapest to run; one deployment to maintain; moving data between tenants may just mean changing tenant IDs.
- ❌ Must prevent cross-tenant leaks; heavy queries by a large tenant hit others; hard to attribute cost per tenant; a change affects everyone; you hit platform scale limits sooner and scaling costs can grow non-linearly.

### 5.3 Vertically partitioned deployments
Mix single-tenant and multitenant: most tenants on shared infrastructure, specific tenants (high performance or isolation) on dedicated; or multiple geographic deployments.

![Vertically partitioned deployments](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/media/tenancy-models/vertically-partitioned-deployments.png)

- ✅ Cost benefits of sharing plus premium dedicated tier (charge more for it); cheaper shared tier for trials.
- ❌ Codebase must support both; migration between deployments; must track which tenant lives where.

### 5.4 Horizontally partitioned deployments
Share some components, dedicate others — e.g. one shared app tier but **a database per tenant**.

![Horizontally partitioned deployments](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/media/tenancy-models/horizontally-partitioned-deployments.png)

- ✅ Mitigates noisy neighbours by isolating the component that carries most load.
- ❌ Still need automated provisioning/management of the per-tenant components.

### Summary

| Model | Isolation | Cost | Ops complexity | Typical fit |
|---|---|---|---|---|
| Automated single-tenant | Highest | Highest | Medium (needs strong automation) | Regulated, few large customers |
| Fully multitenant | Lowest | Lowest | Lowest infra / highest app-level care | Many small tenants, B2C |
| Vertically partitioned | Mixed | Medium | High (two code paths) | Tiered pricing, enterprise upsell |
| Horizontally partitioned | Per component | Medium | Medium | Heavy DB load per tenant |

## 6. Hosting and management models

Where resources run and who manages them is separate from isolation (Microsoft's table):

| Hosting model | Ownership | Operations | Typical reasons |
|---|---|---|---|
| Provider-hosted **shared** | Provider | Provider | Cost efficiency, rapid updates |
| Provider-hosted **dedicated** | Provider, per tenant | Provider | Stronger isolation, regions, higher SLAs |
| Provider-managed in **tenant subscription** | Tenant | Shared | Procurement, network, residency, governance |
| **Tenant-managed** | Tenant | Tenant | Disconnected / no-provider-access environments |
| **Hybrid / edge** | Both | Per component | Latency, offline, local processing |

Offering many models multiplies engineering, testing and support effort — keep **one codebase and common deployment artifacts**, don't fork per model. Design for **supportability**: tenant-accessible health/version reports, deployment validation and drift detection, correlation IDs across provider and tenant components, time-bound and auditable support access.

## 7. Data isolation patterns

*(Not from the fetched pages — a common summary used in SaaS design, often described as silo / bridge / pool.)*

| Pattern | How | Isolation | Cost | Notes |
|---|---|---|---|---|
| **Database per tenant** (silo) | Separate DB/instance | High | High | Easy per-tenant backup/restore, encryption keys, residency |
| **Schema per tenant** (bridge) | One DB, separate schemas | Medium | Medium | Migrations run per schema |
| **Shared tables + `tenant_id`** (pool) | One schema, `tenant_id` column | Lower (logic-enforced) | Lowest | Add **row-level security**; index `tenant_id` first |

```mermaid
flowchart TB
    subgraph Silo["Database per tenant"]
      A1[Tenant A] --> DBA[(DB A)]
      B1[Tenant B] --> DBB[(DB B)]
    end
    subgraph Pool["Shared table + tenant_id"]
      A2[Tenant A] & B2[Tenant B] --> T[(orders<br/>tenant_id | id | ...)]
    end
```

### Enforce tenant scoping in one place (tested example)

Let a repository inject `tenant_id` into every query so callers can't forget it, and so a guessed ID from another tenant returns nothing:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, tenant_id TEXT NOT NULL, item TEXT)")
db.executemany("INSERT INTO orders(tenant_id,item) VALUES (?,?)",
               [("acme", "laptop"), ("acme", "mouse"), ("globex", "desk")])

class TenantRepo:
    """Every query is forced through tenant_id - callers cannot forget it."""
    def __init__(self, conn, tenant_id): self.c, self.t = conn, tenant_id
    def list_orders(self):
        return [r[0] for r in self.c.execute("SELECT item FROM orders WHERE tenant_id=?", (self.t,))]
    def get_order(self, oid):
        r = self.c.execute("SELECT item FROM orders WHERE id=? AND tenant_id=?", (oid, self.t)).fetchone()
        return r[0] if r else None

acme, globex = TenantRepo(db, "acme"), TenantRepo(db, "globex")
assert acme.list_orders() == ["laptop", "mouse"]
assert globex.list_orders() == ["desk"]
assert acme.get_order(3) is None          # globex's row is invisible to acme (no IDOR)
assert globex.get_order(3) == "desk"
```

This was run and the assertions pass. In production, back it with database **row-level security** (e.g. PostgreSQL RLS) so a missed filter in application code still can't leak data.


### 7.1 Shared database (shared schema, `tenant_id` column)

All tenants live in the **same database and the same tables**; every row carries a `tenant_id`.

```mermaid
flowchart LR
    A[Tenant A] & B[Tenant B] & C[Tenant C] --> APP[Shared app tier]
    APP --> POOL[(One DB / one schema<br/>orders: tenant_id, id, ...)]
```

**Advantages**
- Lowest cost per tenant and highest density — thousands of small tenants on one database.
- One schema to migrate, one backup job, one set of connections to pool.
- Onboarding is just `INSERT` of a tenant row — no provisioning.
- Cross-tenant analytics and fleet-wide reporting are simple.

**Risks / disadvantages**
- Isolation is **logical only** — one missing `WHERE tenant_id = ?` is a data breach.
- **Noisy neighbour**: a heavy query or bulk import from one tenant slows everybody.
- **Per-tenant backup / restore / point-in-time recovery is hard** (you can't restore one tenant without touching others — you must restore elsewhere and copy rows).
- Hard to offer per-tenant encryption keys, residency or custom schema.
- Table and index growth is shared; one big tenant dominates statistics and bloat.

**Design rules**
1. Make `tenant_id` **`NOT NULL`** on every tenant-owned table and put it **first in composite primary keys and indexes** (`PRIMARY KEY (tenant_id, id)`), so queries are tenant-local.
2. Include `tenant_id` in **unique constraints** (`UNIQUE (tenant_id, email)`) — two tenants may legitimately have the same email or invoice number.
3. Include `tenant_id` in **foreign keys** so a row can never reference another tenant's parent (below).
4. Use **non-guessable IDs** (UUID/ULID) in addition to scoping — defence in depth against IDOR.
5. Plan to **shard/partition by `tenant_id`** (hash or range, or Citus-style distribution) when one node is no longer enough; large tenants can then be moved to their own shard.

#### Composite foreign keys stop cross-tenant references (tested example)

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("PRAGMA foreign_keys = ON")
db.execute("CREATE TABLE customers (tenant_id TEXT NOT NULL, id INTEGER NOT NULL, name TEXT, PRIMARY KEY (tenant_id, id))")
db.execute("""CREATE TABLE orders (tenant_id TEXT NOT NULL, id INTEGER NOT NULL, customer_id INTEGER NOT NULL, item TEXT,
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id, customer_id) REFERENCES customers (tenant_id, id))""")
db.execute("INSERT INTO customers VALUES ('acme',1,'Ann'),('globex',1,'Bob')")
db.execute("INSERT INTO orders VALUES ('acme',1,1,'laptop')")          # ok

db.execute("INSERT INTO customers VALUES ('acme',2,'Cy')")
try:    # globex order pointing at acme's customer 2 -> rejected by the database itself
    db.execute("INSERT INTO orders VALUES ('globex',5,2,'x')")
except sqlite3.IntegrityError as e:
    print("blocked:", e)                                                # FOREIGN KEY constraint failed
```

This was run and the cross-tenant insert is rejected. (SQLite is used only so the example runs anywhere; the same constraint design applies to PostgreSQL, MySQL and SQL Server.)

#### Row-level security as a database backstop (PostgreSQL)

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders FORCE  ROW LEVEL SECURITY;      -- apply even to the table owner

CREATE POLICY tenant_isolation ON orders
  USING      (tenant_id = current_setting('app.tenant_id')::text)   -- which rows are visible
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::text);  -- which rows may be written

-- The application connects as a NON-superuser role without BYPASSRLS, and per request:
BEGIN;
SET LOCAL app.tenant_id = 'acme';     -- SET LOCAL: cleared at COMMIT/ROLLBACK
SELECT * FROM orders;                 -- only acme's rows, even with no WHERE clause
COMMIT;
```

> SQL written by the author following the PostgreSQL documented behaviour; **not executed** here. Gotchas: superusers and roles with `BYPASSRLS` ignore policies; use `SET LOCAL` (not session-level `SET`) with **connection pools**, otherwise tenant context leaks to the next request that reuses the connection; index `tenant_id` or policy checks become slow.

### 7.2 Shared database, separate schema per tenant

One database server/instance, but each tenant gets its own **schema** (`tenant_acme.orders`, `tenant_globex.orders`).

- ✅ Better separation than a shared table (permissions can be granted per schema; a missing `WHERE` clause can't cross schemas), per-tenant customisation possible, easier tenant export/delete (`DROP SCHEMA`).
- ❌ **Migrations must run N times** (once per schema) and can partially fail; catalogue bloat and slow tooling beyond a few thousand schemas; still shares CPU, memory, I/O and connections — noisy neighbours remain; still one database-level backup and failure domain.
- Switch the schema per request with `SET search_path` (use `SET LOCAL` with pools) or fully-qualified names.

### 7.3 Separate database per tenant

Each tenant has **its own database** (or even its own server/instance for the highest tier).

```mermaid
flowchart LR
    A[Tenant A] & B[Tenant B] --> APP[Shared app tier]
    APP --> CAT[(Tenant catalogue<br/>tenant_id → connection string / key ref)]
    APP --> DBA[(DB A)]
    APP --> DBB[(DB B)]
```

**Advantages**
- **Strongest data isolation** — a code bug scoped to the wrong connection can't read another tenant's tables; no `tenant_id` columns needed.
- **Per-tenant backup, restore, PITR, encryption keys, region/residency, retention** and even version/upgrade timing.
- **No cross-tenant noisy neighbour** at the database level; size and tier each database independently (or use elastic pools to share capacity).
- Easy offboarding (drop the database) and easy to move a tenant to another server or region.
- Eases compliance conversations (HIPAA, PCI, GDPR, data-sovereignty): "your data is in its own database".

**Risks / disadvantages**
- **Higher cost** and lower density; idle tenants still consume resources (mitigate with serverless/auto-pause or elastic pools).
- **Operational fan-out**: provisioning, schema migrations, monitoring, patching and index tuning across hundreds/thousands of databases — needs strong automation, versioned migrations and per-tenant rollout/rollback.
- **Connection management**: the app needs a tenant catalogue (`tenant_id → server/db/credentials`), cached connection pools per tenant, and limits on total connections.
- **Cross-tenant reporting** needs ETL/data warehouse or federation.
- Practical limits on number of databases per server/pool.

**Tips**
- Keep the **catalogue** (tenant directory) in a small shared database; store only a *reference* to the secret (Key Vault / Secrets Manager), not the password.
- Use a **per-tenant database credential** so a leaked credential exposes one tenant only.
- Run migrations through a **fleet controller** with canary tenants first, tracking each tenant's schema version.
- Offer it as the **premium / regulated tier** and use the shared pool for everyone else (vertical partitioning, section 5.3).

### 7.4 Shared vs schema-per vs database-per — comparison

| Dimension | Shared DB + `tenant_id` | Schema per tenant | Database per tenant |
|---|---|---|---|
| **Isolation strength** | Logical (code + RLS) | Medium (schema permissions) | High (separate DB, creds, keys) |
| **Cost per tenant** | Lowest | Low–medium | Highest (reduce with elastic pools) |
| **Tenant density** | Very high (10⁴–10⁶) | Medium (10²–10³) | Lower (10¹–10³ per server/pool) |
| **Noisy neighbour** | High risk | High risk | Low (DB level) |
| **Per-tenant backup/restore** | Hard | Medium | Easy |
| **Per-tenant encryption key** | Column/row level only | Possible but awkward | Natural (TDE / CMK per DB) |
| **Data residency** | Whole DB in one region | Whole DB in one region | Per tenant |
| **Schema customisation** | Difficult | Possible | Possible |
| **Migrations** | One run | N runs | N runs (fleet automation) |
| **Onboarding speed** | Instant | Seconds | Seconds–minutes (provisioning) |
| **Cross-tenant analytics** | Easy | Moderate | Hard (ETL) |
| **Blast radius of a bug / bad query** | All tenants | All tenants | One tenant |
| **Best for** | Many small tenants, B2C, freemium | Mid-size B2B, moderate isolation | Regulated, large enterprise, premium tier |

### 7.5 Choosing and migrating

- Decide by **customer contract and compliance first**, then cost and scale. Start with the cheapest model that satisfies the strictest *typical* customer, and keep an **escape hatch** for the exceptions.
- A common real-world pattern is **hybrid**: pooled shared database for the long tail, dedicated database (or shard) for large or regulated tenants — selected through the tenant catalogue.
- Keep **logical tenant identity independent of physical placement** (the tenant → deployment/DB map from section 3) so a tenant can **move** from pool → dedicated without changing IDs or URLs. Moving out of a shared table means copying that tenant's rows (`WHERE tenant_id = ?`) to a new database, switching the catalogue entry, then deleting the source rows.
- Application code should depend on a **tenant-aware data-access layer** so the physical model (shared / schema / database) is a configuration detail.

## 7A. Tenant isolation across the whole stack

Database isolation alone is not enough — a tenant can leak through **any shared layer**.

| Layer | Isolation technique | Common leak to test for |
|---|---|---|
| **Identity / authN** | Tenant ID in a signed token claim; per-tenant IdP/federation; tenant-aware roles | Switching a `tenant_id` header/URL parameter |
| **Authorisation** | RBAC/ABAC checked against the tenant of the **resource**, not just the user's role | IDOR — valid user, other tenant's object ID |
| **API / gateway** | Per-tenant rate limits, quotas, API keys | One tenant exhausting shared throughput |
| **Application** | Tenant context object per request, passed explicitly (no globals/thread-locals shared across requests) | Context bleeding between async tasks/threads |
| **Database** | Section 7: RLS, scoped repository, schema/database separation, composite FKs | Missing filter, pooled connection reuse |
| **Cache** (Redis, CDN) | `tenant_id` in every key / separate keyspace or instance; `Vary` on tenant for CDN | Cache key `user:42` served to another tenant |
| **Search index** | Per-tenant index, or mandatory tenant filter (alias with filter) | Full-text query without tenant filter |
| **Object storage** | Per-tenant container/prefix with scoped credentials or pre-signed URLs | Predictable blob paths; over-broad SAS/IAM |
| **Queues / events** | Tenant ID in message envelope; per-tenant queues or partitions for fairness | Consumer processes a message under the wrong tenant context |
| **Background jobs / schedulers** | Job payload carries tenant; workers set context before work | Cron job iterating all tenants with shared state |
| **Logs / metrics / traces** | Tag with `tenant_id`; restrict who can query raw logs | PII of one tenant visible in shared dashboards |
| **Compute** | Quotas, bulkheads, dedicated nodes/pools for sensitive tenants | CPU/memory starvation; shared temp files |
| **Network** | NetworkPolicy, private endpoints, per-tenant VNet/VPC for top tier | Lateral movement between tenant workloads |

**Principles**
- **Defence in depth**: assume any single control (app filter, token check) will eventually fail and have a second, independent one (RLS, separate credentials).
- **Fail closed**: if tenant context is missing, the request errors — it never defaults to "all tenants".
- **Derive, don't accept**: tenant comes from the authenticated identity; the client may *select* among tenants it belongs to, never *assert* one.
- **Isolation tests in CI**: create two tenants, create data in each, and assert that every endpoint, export, search, cache and job for tenant A returns nothing from tenant B.

## 7B. Data security in a multi-tenant architecture

### Encryption
| Area | Practice |
|---|---|
| **In transit** | TLS 1.2+ everywhere, including internal hops; [mTLS](../mTLS/README.md) between services (see [Service Mesh](../Service%20Mesh/README.md)) |
| **At rest (platform)** | Disk / TDE / storage-service encryption — protects against stolen media, not against a buggy query |
| **Per-tenant keys** | Each tenant (or premium tenant) has its own **data-encryption key (DEK)**, wrapped by a **key-encryption key (KEK)** in a KMS/HSM — *envelope encryption*. Enables **BYOK / HYOK** and **crypto-shredding** |
| **Field-level** | Encrypt highly sensitive columns (SSN, card, health data) with the tenant's DEK; consider deterministic/blind-index only where search is required |
| **Backups & exports** | Encrypted with the same key hierarchy; keys are retained as long as backups are |

```mermaid
flowchart LR
    KMS[KMS / HSM<br/>per-tenant KEK] -- wraps/unwraps --> DEK[Tenant DEK]
    DEK -- encrypts --> DATA[(Tenant data / backups)]
    APP[App] -- request unwrap<br/>with tenant context --> KMS
```

**Crypto-shredding**: because each tenant's data is encrypted with its own key, deleting that key makes *all* copies (replicas, backups, logs) unreadable — a practical way to meet "right to erasure" and offboarding requirements in a shared store. Per-tenant keys also **limit blast radius**: compromise of one key exposes one tenant.

### Access control
- **Least privilege** database roles: the application role has only DML on tenant tables — no DDL, no `BYPASSRLS`, no superuser. Use a **separate migration role**.
- **Per-tenant credentials** in database-per-tenant designs; short-lived credentials/IAM tokens where possible; secrets in a vault, rotated.
- **Operator/support access**: no standing access to tenant data; **just-in-time, time-bound, audited** access with tenant consent ("break-glass"). Tie to [Zero Trust](../Zero%20Trust/README.md) principles.
- **Service-to-service**: workload identity and scoped tokens carrying the tenant, not a single all-powerful service account.

### Auditing and monitoring
- **Immutable audit log** with `tenant_id`, actor, action, resource, timestamp, source IP; tenants can view/export their own.
- Alert on anomalies: queries without tenant predicates, unusual cross-tenant access, bulk exports, failed isolation checks (see [OpenTelemetry](../OpenTelemetry/README.md)).
- Don't put sensitive tenant data in logs; mask or hash identifiers.

### Data lifecycle and privacy
- **Residency / sovereignty**: pin a tenant's data (primary, replicas, backups, search indexes, logs) to the required region — easiest with database-per-tenant or regional stamps (section 3).
- **Retention & deletion**: per-tenant retention policies; verified deletion on offboarding, including backups, caches, search, analytics copies; or crypto-shred.
- **Non-production data**: never copy raw tenant data to dev/test; use masked or synthetic data.
- **Data classification** (public / internal / confidential / regulated) decides which tenants or fields need stronger isolation or encryption.
- **Backup/restore isolation**: restoring a tenant must never overwrite or expose others — another reason regulated tenants get dedicated databases.

### Compliance mapping (examples)
| Requirement | Multi-tenant controls |
|---|---|
| **GDPR** (erasure, residency, access) | Tenant-scoped export/delete, region pinning, crypto-shredding, audit logs |
| **HIPAA** (PHI) | Dedicated DB or strong isolation, encryption with BAAs, access auditing |
| **PCI-DSS** (card data) | Tokenisation, network segmentation, separate cardholder environment |
| **SOC 2 / ISO 27001** | Documented isolation controls, change management, access reviews, evidence from isolation tests |

### Security checklist
- [ ] Tenant ID derived from the authenticated token; fail closed if absent
- [ ] `tenant_id NOT NULL`, in PKs, FKs, unique constraints and leading index columns
- [ ] RLS (or separate schema/database) as backstop; app role lacks `BYPASSRLS`
- [ ] Pooled connections reset tenant context (`SET LOCAL` / reset on release)
- [ ] Tenant in cache keys, search filters, blob paths, queue messages, job payloads
- [ ] Per-tenant encryption keys for high-value tenants; keys in KMS/HSM, rotated
- [ ] Least-privilege DB roles; JIT, audited operator access
- [ ] Per-tenant audit logs, rate limits and quotas
- [ ] Automated cross-tenant leakage and IDOR tests in CI
- [ ] Tested tenant backup/restore, export and deletion procedures



## 8. Tenant context and request routing

Every request must be tied to a tenant **before** touching data.

```mermaid
sequenceDiagram
    participant U as User
    participant GW as API Gateway
    participant IdP as Identity Provider
    participant S as Service
    participant DB as Data layer
    U->>IdP: Sign in
    IdP-->>U: Token (sub, tenant_id claim, roles)
    U->>GW: Request + token
    GW->>GW: Validate token, resolve tenant (claim / subdomain / header)
    GW->>S: Forward with tenant context (trusted)
    S->>DB: Query scoped by tenant_id (or per-tenant connection)
    DB-->>S: Only that tenant's rows
```

Ways to identify a tenant: **subdomain** (`acme.app.com`), **path**, **header**, or best — a **signed token claim** (`tenant_id`) from the IdP. Never trust a tenant ID supplied by the client without checking it against the authenticated identity. See [OAuth](../OAuth/README.md)/[OIDC](../OIDC/README.md) for the token side, and the overview's RBAC/ABAC section for per-tenant roles.

## 9. Noisy neighbours

When one tenant's load degrades others. Mitigations:

| Technique | Effect |
|---|---|
| Per-tenant **rate limits / quotas** | Caps abusive consumption (at gateway) |
| **Resource quotas** (CPU/mem/objects) | Fairness in shared compute (see K8s below) |
| **Queue partitioning / fair scheduling** | One tenant's backlog can't starve others |
| **Horizontal partitioning** of the hot component | Dedicated DB for heavy tenants |
| Move tenant to **dedicated deployment** (vertical partition) | Hard isolation for whales |
| **Autoscaling and bulkheads** | Contain resource exhaustion |

Test it: Microsoft recommends verifying that data isn't leaked between tenants and that noisy-neighbour outcomes are acceptable, using chaos/fault-injection tooling.

## 10. Multi-tenancy in Kubernetes

Kubernetes has no first-class tenant concept, but offers building blocks. Two broad use cases (Kubernetes docs):

- **Multiple teams** — an organisation shares a cluster; teams have `kubectl`/GitOps access; some trust between teams, but RBAC, quotas and network policies are essential.
- **Multiple customers** (SaaS) — customers don't touch the cluster; the vendor runs per-customer workloads; cost optimisation matters, and policies must strongly isolate workloads.

The docs call isolation a **spectrum** ("hard" vs "soft" multi-tenancy); in extreme cases give each tenant **a dedicated cluster**.

![Coexisting tenancy models in a cluster](https://kubernetes.io/images/docs/multi-tenancy.png)

*Image: kubernetes.io — a cluster showing coexisting tenancy models.*

### Control-plane isolation
| Mechanism | Purpose |
|---|---|
| **Namespaces** | Scope names and policies; RBAC Roles and NetworkPolicies are namespace-scoped. Common practice: one namespace per workload |
| **RBAC** | Least privilege — each tenant only its namespaces |
| **ResourceQuota / LimitRange** | Cap CPU, memory and object counts → fairness, limits noisy neighbours |

### Data-plane isolation
| Mechanism | Purpose |
|---|---|
| **NetworkPolicy** | By default all pods can talk to each other and traffic is unencrypted — start with *default deny* plus a DNS allow rule. Needs a CNI that enforces it |
| **Service mesh** | L7 policy on workload identity + [mTLS](../mTLS/README.md) — see [Service Mesh](../Service%20Mesh/README.md); more complex to run |
| **Storage isolation** | Dynamic provisioning, per-tenant StorageClass, reclaim policy `Delete` for shared classes |
| **Sandboxing** (VM / user-space kernel) | Containers share a kernel; sandbox for untrusted code |
| **Node isolation** | Taints/tolerations + node selectors dedicate nodes to a tenant |
| **DNS restrictions** | Prevent cross-namespace lookups (e.g. CoreDNS policy) |

```yaml
# Default-deny for a tenant namespace, then allow DNS and same-namespace traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: tenant-acme }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-dns-and-same-ns, namespace: tenant-acme }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
  - from: [{ podSelector: {} }]
  egress:
  - to: [{ podSelector: {} }]
  - to: [{ namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } } }]
    ports: [{ protocol: UDP, port: 53 }, { protocol: TCP, port: 53 }]
---
apiVersion: v1
kind: ResourceQuota
metadata: { name: tenant-quota, namespace: tenant-acme }
spec:
  hard: { requests.cpu: "4", requests.memory: 8Gi, limits.cpu: "8", limits.memory: 16Gi, pods: "50" }
```

> YAML written by the author following the documented API; **not applied** to a cluster here.

### Two ways to share a cluster
| | Namespace per tenant | Virtual control plane per tenant |
|---|---|---|
| Resource cost | Negligible | Higher (API server + controller manager + etcd per tenant) |
| Non-namespaced resources (CRDs, StorageClasses, webhooks) | Shared, can't isolate | **Isolated** |
| Cross-tenant sharing | Easy | Harder |
| Fit | Most teams/SaaS | Tenants need their own API server / full cluster admin |

Neither solves **data-plane** problems (node-level noisy neighbours, escapes) — combine with the data-plane techniques above. QoS tiers (free vs paid) can use pod priority/preemption, storage classes and network QoS.

## 11. Security, observability and billing

- **Security**: tenant-aware authorization at every layer; per-tenant encryption keys (BYOK) for high-value tenants; audit logs tagged with tenant; test for **IDOR** (guessing another tenant's IDs). See [Zero Trust](../Zero%20Trust/README.md).
- **Observability**: tag every log line, metric and trace with `tenant_id` (watch metric cardinality — put it on traces/logs, sample for metrics). See [OpenTelemetry](../OpenTelemetry/README.md). Track **per-tenant SLOs** for premium tiers ([SLO](../SLO/README.md)).
- **Billing / cost allocation**: meter usage per tenant (requests, storage, compute). Microsoft notes you must plan how to *track and associate cloud costs to tenants* if that matters.
- **Onboarding/offboarding**: automate provisioning; on offboarding remove access, identities, secrets and telemetry connections; support data export and deletion.

## 12. Pitfalls

| Pitfall | Fix |
|---|---|
| Forgetting `tenant_id` in one query → data leak | Central scoped repository + database RLS + tests |
| Trusting a client-supplied tenant ID | Derive from the authenticated token |
| Cache keys without tenant | Include `tenant_id` in cache keys |
| Shared background jobs / queues leaking context | Carry tenant context in every message |
| One big tenant degrades everyone | Quotas, partitioning, move to dedicated deployment |
| Shared-infra scale limits | Pool of resources, multiple subscriptions/clusters |
| Per-tenant forks of code | One codebase; configuration/feature flags |
| Hard-to-migrate tenants between deployments | Keep logical tenant identity independent of deployment |
| No per-tenant metrics | Tag telemetry with tenant |
| Namespaces alone treated as a hard security boundary | Add NetworkPolicy, quotas, sandboxing, node isolation |

## 13. Interview Q&A

**Q: What is multi-tenancy?**
One system serving multiple customers (tenants) while logically isolating their data and configuration.

**Q: Tenant vs user?**
A tenant is the customer unit (organisation/family); it contains many users.

**Q: Silo vs pool?**
Silo: dedicated resources per tenant — strongest isolation, highest cost. Pool: shared resources with logical separation — cheapest, needs rigorous scoping. Bridge mixes them.

**Q: How do you prevent cross-tenant data leaks?**
Tenant ID from the authenticated identity, central query scoping, row-level security, per-tenant encryption keys, tenant-isolation tests.

**Q: How do you handle a noisy neighbour?**
Rate limits and quotas, fair queues, partition the hot component, or move the tenant to a dedicated deployment.

**Q: Namespace per tenant vs cluster per tenant?**
Namespaces are cheap but share the control plane and kernel; clusters give stronger isolation at higher cost. Virtual control planes sit between.

**Q: What are deployment stamps?**
Self-contained replicas of the full stack; each hosts a set of tenants, enabling scale-out, regional placement and progressive rollout.

**Q: How do you offer a premium isolated tier?**
Vertical partitioning: shared pool for standard tenants, dedicated deployment for premium — priced accordingly.

## 14. Key takeaways
- **Define "tenant" first**; the model is a **commercial and technical** decision.
- Isolation is a **spectrum**, chosen per layer: security, cost, performance, reliability, customisation.
- Models: **single-tenant**, **fully shared**, **vertically** and **horizontally partitioned**; keep a **tenant→deployment map**.
- Enforce **tenant scoping centrally** and backstop it at the database.
- Plan for **noisy neighbours, per-tenant observability, billing and onboarding/offboarding**.
- In Kubernetes combine **namespaces + RBAC + quotas + NetworkPolicy** and add sandboxing/node isolation as trust drops.

---

## Sources
- Azure Architecture Center — *Architect multitenant solutions on Azure* — <https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview>
- Azure Architecture Center — *Tenancy models for a multitenant solution* — <https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models> (six images)
- Kubernetes documentation — *Multi-tenancy* — <https://kubernetes.io/docs/concepts/security/multi-tenancy/> (page body read from the kubernetes/website GitHub source because the rendered page returned only navigation; one image)

> **Note on provenance:** The tenant definition, model-selection questions, tenants-vs-deployments, isolation continuum, the four tenancy models with their benefits/risks, the hosting-model table and the Kubernetes use cases, isolation techniques and implementation comparison come from the three pages above. All seven image URLs returned HTTP 200 when checked. The silo/bridge/pool data patterns (sections 7–7B: shared/separate database, whole-stack isolation, data security, compliance mapping), request-routing sequence, noisy-neighbour table, pitfalls and Q&A are general knowledge / author synthesis. The Python repository and composite-foreign-key examples were run and pass; the PostgreSQL RLS SQL and the Kubernetes YAML were **not** executed/applied.
