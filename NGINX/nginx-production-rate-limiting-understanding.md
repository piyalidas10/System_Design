# NGINX Production Understanding

<img src="./imgs/NGINX Production Understanding - Rate Limiting.svg" />

<img src="./imgs/NGINX Rate Limiting Explained.png" />

## 1. 100 banking customers access your app through Cloudflare

All 100 requests reach the same ALB, and NGINX receives those requests.

If you configure NGINX rate limiting using `$binary_remote_addr`, what happens if you haven't configured `ngx_http_realip_module`?

Will NGINX:

- A. Identify all 100 customers separately.
- B. Identify the ALB's private IP as the client for all 100 customers.
- C. Identify Cloudflare's edge IP separately for every customer.

### Correct: B

**NGINX identifies the ALB's private IP as the client IP for all 100 customers** if real IP restoration is not configured.

**Why?**

NGINX sees the TCP connection coming from the ALB, not directly from the customer.

| Customer   | Actual IP    | IP seen by NGINX |
| ---------- | ------------ | ---------------- |
| Customer 1 | 49.36.120.25 | 10.0.1.50        |
| Customer 2 | 49.36.120.26 | 10.0.1.50        |
| Customer 3 | 103.25.10.15 | 10.0.1.50        |
| Customer 4 | 117.20.30.40 | 10.0.1.50        |

All customers share the same rate-limit bucket.

**The solution:**

```nginx
set_real_ip_from 10.0.1.0/24;
real_ip_header CF-Connecting-IP;
```

Now `$binary_remote_addr` uses the restored visitor IP, provided the trusted-proxy and network restrictions are correctly configured.

---

## 2. Two NGINX instances

- NGINX-1 in Availability Zone A.
- NGINX-2 in Availability Zone B.

Your rate limit is 5 requests per minute per IP.

A customer sends 5 requests to NGINX-1 and another 5 to NGINX-2.

How many requests might the customer successfully make in that minute using standard NGINX rate limiting?

- A. 5
- B. 10
- C. 15

### Correct: B (10 requests)

This is the **Distributed Rate Limiting** problem.

**Why 10 instead of 5?**

Standard NGINX maintains rate-limit counters in its own shared memory.

| NGINX instance | Availability Zone | Requests allowed |
| -------------- | ----------------- | ---------------- |
| NGINX-1        | AZ-A              | 5                |
| NGINX-2        | AZ-B              | 5                |
| **Total**      |                   | **10**           |

The two instances don't automatically share their counters.

**How can we solve this?**

For a strict global limit of 5 requests per minute per customer, you could use:

- **Redis:** Centralized rate-limit counters shared across NGINX instances or application servers.
- **Node.js:** Enforce customer-specific limits using a shared Redis store.
- **AWS WAF / Cloudflare:** Apply distributed edge or regional rate-based protection, subject to their counting and aggregation semantics.

**Remember this distinction**

- NGINX shared memory = shared among workers of one NGINX instance.
- Redis = can share counters across multiple application instances.
- Node.js = enforces banking business rules.

---

## 3. Centralized rate limiting with Redis

If both NGINX instances connect to the same Redis server, what happens?

- A. Each NGINX maintains independent counters.
- B. Both NGINX instances can use the same centralized counter.
- C. Redis automatically distributes requests between NGINX instances.

### Correct: B

Both NGINX instances can use the **same centralized Redis counter**.

```mermaid
flowchart LR
    C[Customer] --> N1[NGINX-1 - AZ-A]
    C --> N2[NGINX-2 - AZ-B]
    N1 --> R[(Redis<br/>centralized counter)]
    N2 --> R
```

**Example** (limit: 5 requests per minute)

| Request | Instance | Redis counter |
| ------- | -------- | ------------- |
| 1       | NGINX-1  | 1             |
| 2       | NGINX-2  | 2             |
| 3       | NGINX-1  | 3             |
| 4       | NGINX-2  | 4             |
| 5       | NGINX-1  | 5             |
| 6       | NGINX-2  | Blocked       |

The customer gets only 5 successful requests across both instances.

**One technical detail:** Redis must perform the counter update and limit check atomically (for example, using a Lua script). Otherwise, simultaneous requests can exceed the limit.

---

## 4. Where does standard NGINX store rate-limit counters?

Standard NGINX stores `limit_req` counters in a **local shared memory zone** (`zone=name:size`) provided by `ngx_http_limit_req_module`.

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
```

This memory is shared by all NGINX worker processes on **one machine**, so lookups are very fast with virtually zero latency. It has specific architectural implications:

- **Single-node scope:** The memory is local to the server. Rate limits are not shared across multiple NGINX instances in a load-balanced or auto-scaling cluster.
- **Volatile state:** Counters are lost if NGINX is restarted or the server reboots (they persist across graceful configuration reloads).
- **Memory management:** NGINX uses a Least Recently Used (LRU) algorithm to evict old entries if the zone fills up. Each tracked key (such as an IP address) takes roughly 64 to 128 bytes.

### Banking architecture example

Two NGINX instances sit behind an AWS Application Load Balancer (ALB).

```mermaid
flowchart TB
    C[Bank customers] --> ALB[AWS ALB]
    ALB --> N1["NGINX - AZ A<br/>Local zone A<br/>IP 101 → 5 req<br/>IP 102 → 3 req"]
    ALB --> N2["NGINX - AZ B<br/>Local zone B<br/>IP 101 → 2 req<br/>IP 102 → 4 req"]
```

The two memory zones are independent, so the same customer has separate counters on each instance.

If the policy allows 10 requests per second per customer IP and the ALB spreads requests across both instances, the customer can exceed 10 requests per second across the cluster. This is the **distributed rate-limiting problem**.

### Options for distributed limits

| Approach                   | Counter location         | Distributed limits           |
| -------------------------- | ------------------------ | ---------------------------- |
| NGINX Open Source          | Local shared memory      | No                           |
| NGINX Plus with zone sync  | Synchronized zones       | Yes                          |
| NGINX + OpenResty + Redis  | External Redis           | Yes, with custom implementation |

**NGINX Plus:** Shared-zone synchronization (the `sync` parameter of `limit_req_zone`) is a **commercial** NGINX Plus feature. It is not available in open-source NGINX.

**Redis:** Both NGINX instances consult the same rate-limit state (through OpenResty/Lua or NJS), and the Node.js banking API sits behind them.

```mermaid
flowchart LR
    ALB[AWS ALB] --> N1[NGINX A]
    ALB --> N2[NGINX B]
    N1 --> R[(Centralized Redis<br/>shared counters)]
    N2 --> R
    N1 --> API[Node.js Banking API]
    N2 --> API
```

Redis adds network latency and availability considerations, but lets multiple instances coordinate one limit.

### Recommendation for the banking architecture

Don't introduce Redis just because there are two NGINX instances. Start from the requirement:

- **Cloudflare:** Block malicious traffic before it reaches AWS.
- **AWS WAF:** Apply centralized edge-level protection.
- **NGINX:** Apply local application-level rate limits.
- **Redis:** Add centralized application-level counters only if strict cross-instance limits are required.

A local NGINX limit still protects each individual instance, even though it cannot enforce one global limit across the cluster.
