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
