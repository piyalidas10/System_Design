# NGINX Rate Limiting Behind Cloudflare + AWS ALB – Real-Life Banking Application Example

<img src="./imgs/NGINX Rate Limiting Behind Cloudflare and AWS ALB.png" />

Let's take the same banking application, but now introduce **Cloudflare before AWS Application Load Balancer (ALB)**.

This is a standard multi-layer enterprise production architecture:

```text
Customer Browser ──► Cloudflare (Edge WAF/CDN) ──► AWS ALB ──► NGINX ──► Node.js API ──► PostgreSQL
```

The critical architectural difference from a single-proxy setup is that we now have **two proxy layers before NGINX**:

1. **Cloudflare** acts as the internet-facing edge proxy (DDoS, CDN, WAF).
2. **AWS ALB** receives traffic from Cloudflare and forwards it to NGINX within the private VPC.

This introduces a new challenge: **NGINX must identify the original customer IP across multiple proxy hops in the forwarding chain.**

---

## 1. Real-Life Banking Application Scenario

Imagine a bank hosts its online banking application at `https://banking.example.com`.

Customers use the application to:
- Log in to their banking accounts.
- Check account balances.
- View transaction history.
- Transfer money.
- Download account statements.

### Production Tech Stack:

| Technology | Architectural Purpose |
| :--- | :--- |
| **Cloudflare** | Edge CDN, WAF, DDoS mitigation, Bot management |
| **AWS ALB** | Distributes traffic across Multi-AZ targets |
| **NGINX** | Reverse proxy, path routing, IP-based rate limiting, Gzip |
| **Node.js** | Banking REST APIs, JWT/CSRF, business logic |
| **PostgreSQL** | Relational banking database & transaction logs |

> **Rate Limiting Rule:** Each banking customer is allowed an average of **10 API requests per second** per IP address.

If one customer refreshes their transaction history page aggressively, NGINX must throttle *only* that abusive customer without degrading the experience for legitimate users.

---

## 2. Understand the Complete Request Journey

```mermaid
flowchart TD
    subgraph Customers ["👥 Bank Customers (Public Internet)"]
        CustA["Customer A<br/>IP: 103.10.10.1"]
        CustB["Customer B<br/>IP: 103.10.10.2"]
        CustC["Customer C<br/>IP: 103.10.10.3"]
    end

    subgraph EdgeTier ["🛡️ Edge Security & CDN"]
        CF["<b>Cloudflare Proxy Network</b><br/>• Edge WAF & DDoS Protection<br/>• Outgoing Proxy IP: 172.16.1.20"]
    end

    subgraph AWSCloud ["☁️ AWS Cloud Infrastructure (VPC)"]
        ALB["<b>AWS Application Load Balancer (ALB)</b><br/>• Receives Cloudflare Traffic<br/>• Target-side Connection IP: 10.0.1.50"]
        
        subgraph PrivateSubnet ["Private Application Subnet"]
            NGINX["<b>NGINX Reverse Proxy</b><br/>• Multi-hop Real IP Resolution<br/>• IP Rate Limiting (:80 / :443)"]
            NodeAPI["<b>Node.js Banking API (:3000)</b><br/>• GET /api/accounts<br/>• GET /api/transactions"]
            Postgres[("<b>PostgreSQL (:5432)</b><br/>• Banking Database")]
        end
    end

    CustA -->|"HTTPS :443"| CF
    CustB -->|"HTTPS :443"| CF
    CustC -->|"HTTPS :443"| CF
    CF -->|"Origin Request (Append Mode)"| ALB
    ALB -->|"Internal TCP Connection (Source: 10.0.1.50)"| NGINX
    NGINX -->|"/api/*"| NodeAPI
    NodeAPI -->|"SQL Queries"| Postgres
```

---

## 3. What Happens When Customer A Sends a Request?

Customer A (`103.10.10.1`) opens their account dashboard:
```http
GET /api/accounts HTTP/1.1
Host: banking.example.com
```

### Step 1: Customer → Cloudflare
1. Customer A connects directly to Cloudflare's Anycast edge.
2. Cloudflare receives the request and forwards it to your AWS origin.
3. Cloudflare injects headers identifying the original visitor:
   ```http
   X-Forwarded-For: 103.10.10.1
   CF-Connecting-IP: 103.10.10.1
   ```

### Step 2: Cloudflare → AWS ALB
1. Cloudflare connects to your public AWS ALB listener from its proxy IP (e.g. `172.16.1.20`).
2. By default, AWS ALB runs in **`append`** mode for `X-Forwarded-For`.
3. ALB appends the IP address of its connecting peer (Cloudflare) to the existing header:
   ```http
   X-Forwarded-For: 103.10.10.1, 172.16.1.20
   ```

| IP in Header | Meaning |
| :--- | :--- |
| `103.10.10.1` | Original banking customer IP |
| `172.16.1.20` | Cloudflare edge proxy IP |

### Step 3: AWS ALB → NGINX
1. AWS ALB opens an internal TCP socket to NGINX on `10.0.1.50`.
2. NGINX receives the request with:
   - **TCP Socket Source IP (`$remote_addr` default):** `10.0.1.50` (ALB private IP)
   - **Header Value:** `X-Forwarded-For: 103.10.10.1, 172.16.1.20`

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        NGINX Request Overview                          │
├──────────────────────────────┬─────────────────────────────────────────┤
│ TCP Socket Peer IP           │ 10.0.1.50 (AWS ALB)                     │
│ X-Forwarded-For Header       │ 103.10.10.1 (Client), 172.16.1.20 (CF) │
│ CF-Connecting-IP Header      │ 103.10.10.1 (Client)                    │
└──────────────────────────────┴─────────────────────────────────────────┘
```

> ⚠️ **The Challenge:** NGINX must look past both proxy hops (`10.0.1.50` and `172.16.1.20`) to extract the actual customer IP (`103.10.10.1`).

---

## 4. Why Can NGINX Rate Limiting Fail in This Architecture?

If NGINX is configured with naive rate limiting:

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
```

Without Real IP configuration, NGINX reads `$remote_addr` as the **immediate TCP connection peer** (`10.0.1.50` — the ALB):

```nginx
$remote_addr = 10.0.1.50
```

When multiple customers browse the banking portal simultaneously:

| Customer | Actual IP | `X-Forwarded-For` Header | TCP Source Seen by NGINX |
| :--- | :--- | :--- | :--- |
| **Customer A** | `103.10.10.1` | `103.10.10.1, 172.16.1.20` | `10.0.1.50` |
| **Customer B** | `103.10.10.2` | `103.10.10.2, 172.16.1.20` | `10.0.1.50` |
| **Customer C** | `103.10.10.3` | `103.10.10.3, 172.16.1.20` | `10.0.1.50` |

### What Happens at 10 Requests/sec Limit:
- Customer A sends 10 req/s.
- Customer B sends 5 req/s.
- Customer C sends 8 req/s.
- **Total traffic arriving from `10.0.1.50` = 23 req/s.**

```text
┌────────────────────────────────────────────────────────┐
│             NGINX Shared Rate-Limit Bucket             │
│                 Key: [ 10.0.1.50 ]                     │
├────────────────────────────────────────────────────────┤
│  Customer A (10 req) + Customer B (5 req) + C (8 req)  │
│  Total = 23 req/s  >>>  Exceeds 10 req/s limit!        │
└────────────────────────────────────────────────────────┘
                          │
                          ▼
        🛑 HTTP 429 Too Many Requests returned
           to innocent Customers B and C!
```

> **Root Cause:** All customers share a single rate-limiting bucket tied to the ALB's private IP (`10.0.1.50`), leading to widespread false `429 Too Many Requests` errors.

---

## 5. How Do We Fix This? Understand the Trusted Proxy Chain

To resolve the real client IP across multiple proxy hops, configure NGINX with three directives from `ngx_http_realip_module`:

1. **`set_real_ip_from`**: Define which network CIDRs NGINX is allowed to trust.
2. **`real_ip_header`**: Specify which header to read (`X-Forwarded-For` or `CF-Connecting-IP`).
3. **`real_ip_recursive on;`**: Enable right-to-left recursive traversal across the proxy chain.

---

## 6. How Does `real_ip_recursive on` Actually Work?

When `real_ip_recursive on` is enabled, NGINX traverses the IP list in `X-Forwarded-For` **from right to left**:

```text
Header Received: "103.10.10.1, 172.16.1.20"
Socket Peer:     10.0.1.50
```

```mermaid
flowchart TD
    Hop0["1. Socket Peer: 10.0.1.50<br/>Matched in set_real_ip_from (ALB Subnet) ➔ TRUSTED, continue left"]
    Hop1["2. Next IP: 172.16.1.20<br/>Matched in set_real_ip_from (Cloudflare Range) ➔ TRUSTED, continue left"]
    Hop2["3. Next IP: 103.10.10.1<br/>NOT in set_real_ip_from ➔ UNTRUSTED (Actual Client!)"]
    Resolved["✅ NGINX sets $remote_addr = 103.10.10.1"]

    Hop0 --> Hop1 --> Hop2 --> Resolved
```

### The Traversal Process:
1. **Hop 0 (`10.0.1.50`):** NGINX checks the physical connection source. Matches ALB trusted CIDR (`10.0.1.0/24`). NGINX inspects `X-Forwarded-For`.
2. **Hop 1 (`172.16.1.20`):** Rightmost IP in `X-Forwarded-For`. Matches Cloudflare trusted CIDR. NGINX skips it and moves left.
3. **Hop 2 (`103.10.10.1`):** Does not match any trusted proxy CIDR. **NGINX stops here and sets `$remote_addr = 103.10.10.1`**.

> 📌 **Why Recursive is Required:** Without `real_ip_recursive on`, NGINX would stop at the first rightmost IP (`172.16.1.20` — Cloudflare) instead of reaching the real customer (`103.10.10.1`), grouping all Cloudflare visitors into one rate-limit bucket!

---

## 7. Complete NGINX Configuration for Cloudflare + AWS ALB

Production configuration for `conf.d/default.conf`:

```nginx
# ==============================================================================
# /etc/nginx/conf.d/default.conf
# Note: Configured in the http context
# ==============================================================================

# ==============================================================================
# 1. TRUSTED PROXY CIDRs
# ==============================================================================

# A. Trust AWS ALB Private Subnets (Update with your VPC subnet CIDRs)
set_real_ip_from 10.0.1.0/24;
set_real_ip_from 10.0.2.0/24;

# B. Trust Official Cloudflare IPv4 Ranges
# Reference: https://www.cloudflare.com/ips/
set_real_ip_from 173.245.48.0/20;
set_real_ip_from 103.21.244.0/22;
set_real_ip_from 103.22.200.0/22;
set_real_ip_from 103.31.4.0/22;
set_real_ip_from 141.101.64.0/18;
set_real_ip_from 108.162.192.0/18;
set_real_ip_from 190.93.240.0/20;
set_real_ip_from 188.114.96.0/20;
set_real_ip_from 197.234.240.0/22;
set_real_ip_from 198.41.128.0/17;
set_real_ip_from 162.158.0.0/15;
set_real_ip_from 104.16.0.0/13;
set_real_ip_from 104.24.0.0/14;
set_real_ip_from 172.64.0.0/13;
set_real_ip_from 131.0.72.0/22;

# C. Trust Official Cloudflare IPv6 Ranges
set_real_ip_from 2400:cb00::/32;
set_real_ip_from 2606:4700::/32;
set_real_ip_from 2803:f800::/32;
set_real_ip_from 2405:b500::/32;
set_real_ip_from 2405:8100::/32;
set_real_ip_from 2a06:98c0::/29;
set_real_ip_from 2c0f:f248::/32;

# ==============================================================================
# 2. REAL IP RESOLUTION (X-Forwarded-For Multi-Hop)
# ==============================================================================

real_ip_header X-Forwarded-For;
real_ip_recursive on;

# ==============================================================================
# 3. RATE LIMITING ZONE (Using Resolved Client IP)
# ==============================================================================

# 10m = 10MB memory zone holds ~160,000 unique client IP states
limit_req_zone $binary_remote_addr zone=banking_api_limit:10m rate=10r/s;

# ==============================================================================
# 4. SERVER BLOCK
# ==============================================================================

server {
    listen 80;
    server_name banking.example.com;

    # Return standard HTTP 429 Too Many Requests instead of default 503
    limit_req_status 429;

    location /api/ {
        # Allow sudden bursts of up to 20 requests without delay
        limit_req zone=banking_api_limit burst=20 nodelay;

        proxy_pass http://backend:3000;

        # Forward headers with resolved client IP to Node.js
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 8. What is `CF-Connecting-IP`? Do We Need `X-Forwarded-For`?

Cloudflare injects a proprietary header called **`CF-Connecting-IP`** containing the visitor's public IP.

### Comparison of the Two Approaches:

| Approach | Configuration Directives | When to Use |
| :--- | :--- | :--- |
| **Option A: `X-Forwarded-For`** | `real_ip_header X-Forwarded-For;`<br/>`real_ip_recursive on;` | Standard for multi-proxy chains (Cloudflare → ALB → NGINX). Recommended for enterprise architectures. |
| **Option B: `CF-Connecting-IP`** | `real_ip_header CF-Connecting-IP;` | When Cloudflare is guaranteed to be the only edge and ALB ingress is strictly restricted to Cloudflare IPs. |

### Option B Configuration Example:
```nginx
# Trust ALB Subnet (only immediate peer needed if trusting CF-Connecting-IP)
set_real_ip_from 10.0.1.0/24;
set_real_ip_from 10.0.2.0/24;

real_ip_header CF-Connecting-IP;
```

> ⚠️ **Critical Security Warning for Option B:** If an attacker can reach your AWS ALB directly without going through Cloudflare (e.g., if ALB security groups do not restrict ingress to Cloudflare IPs), the attacker could send a fake `CF-Connecting-IP: 8.8.8.8` header to spoof any IP address. Always restrict ALB ingress to Cloudflare IP ranges in AWS Security Groups!

---

## 9. Before vs. After State Comparison

```text
┌────────────────────────────────────────────────────────────────────────┐
│                   BEFORE FIX (Shared ALB Bucket)                       │
├────────────────────────────────────────────────────────────────────────┤
│ Rate-Limit Key: 10.0.1.50                                              │
│ Customer A: 10 req/s | Customer B: 5 req/s | Customer C: 8 req/s       │
│ Total: 23 req/s >>> 🛑 Everyone blocked with HTTP 429                  │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│                   AFTER FIX (Independent Buckets)                      │
├────────────────────────────────────────────────────────────────────────┤
│ Bucket A: [ 103.10.10.1 ] ➔ 10 req/s (Allowed / Throttled on abuse)    │
│ Bucket B: [ 103.10.10.2 ] ➔ 5 req/s  (Allowed)                         │
│ Bucket C: [ 103.10.10.3 ] ➔ 8 req/s  (Allowed)                         │
│ Outcome:  ✅ Abuse isolated to offending client only                    │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Defense-in-Depth: Who Does Rate Limiting?

| Layer | Component | Rate-Limiting Scope | Primary Defense |
| :--- | :--- | :--- | :--- |
| **Edge Tier** | Cloudflare | Volumetric DDoS & Global WAF | Layer 7 floods, botnets, geographic blocks |
| **Load Balancer** | AWS ALB | Traffic Distribution | Distributes traffic across targets; not per-IP rate limiter |
| **Gateway Tier** | NGINX | Resolved Real Client IP | Server CPU/socket protection, API endpoint throttling |
| **Application Tier** | Node.js (Redis) | Authenticated User ID / JWT | Brute-force login, OTP verification, money transfer limits |
| **Persistence Tier** | PostgreSQL | Connection Pools | Max connection limits, query timeouts |

---

## 11. How to Verify Real IP Resolution in NGINX

### Step 1: Define Debug Log Format in `nginx.conf`
```nginx
log_format proxy_debug 'client=$remote_addr peer=$realip_remote_addr '
                       'cf_ip=$http_cf_connecting_ip '
                       'request="$request" status=$status';

access_log /var/log/nginx/access.log proxy_debug;
```

### Step 2: Validate and Reload
```bash
nginx -t && nginx -s reload
```

### Step 3: Inspect Logs Under Incoming Traffic
```text
client=103.10.10.1 peer=10.0.1.50 cf_ip=103.10.10.1 request="GET /api/accounts HTTP/1.1" status=200
client=103.10.10.2 peer=10.0.1.50 cf_ip=103.10.10.2 request="GET /api/accounts HTTP/1.1" status=200
client=103.10.10.1 peer=10.0.1.50 cf_ip=103.10.10.1 request="GET /api/accounts HTTP/1.1" status=429
```

- **`$remote_addr` (`client`)** = `103.10.10.1` (True client IP — used for rate limiting).
- **`$realip_remote_addr` (`peer`)** = `10.0.1.50` (Immediate ALB TCP peer).

---

## 12. Final Production Architecture Flow

1. **Customer Browser:** Sends HTTPS request to `banking.example.com` (`103.10.10.1`).
2. **Cloudflare:** Filters DDoS/WAF attacks, attaches `X-Forwarded-For: 103.10.10.1` and `CF-Connecting-IP: 103.10.10.1`.
3. **AWS ALB:** Receives request from Cloudflare (`172.16.1.20`), appends Cloudflare IP to `X-Forwarded-For`, and forwards to NGINX via internal VPC connection (`10.0.1.50`).
4. **NGINX Real IP Module:** Reads `set_real_ip_from` for both ALB and Cloudflare, applies `real_ip_recursive on`, and resolves client IP to `103.10.10.1`.
5. **NGINX Rate Limiter:** Enforces 10 req/s rate limit per `$binary_remote_addr` (`103.10.10.1`).
6. **Node.js API:** Processes validated banking requests, enforces user-level RBAC/limits.
7. **PostgreSQL:** Persists transactions securely.

---

## 13. Interview-Ready Explanation

### Q: "How do you configure NGINX rate limiting when Cloudflare is placed in front of an AWS Application Load Balancer?"

> **Answer:**
> "In a Cloudflare → AWS ALB → NGINX architecture, there are two intermediate proxy layers before NGINX. Cloudflare injects the original client IP into `X-Forwarded-For`, and AWS ALB appends Cloudflare's IP to that header.
>
> If NGINX rate limiting is enabled without Real IP configuration, it uses `$remote_addr` (the ALB's private IP `10.0.x.x`), grouping all users into a single rate-limit bucket and triggering false `429 Too Many Requests` errors.
>
> To fix this:
> 1. Use **`ngx_http_realip_module`**.
> 2. Add **`set_real_ip_from`** for both the **AWS ALB subnet CIDRs** and the official **Cloudflare IPv4/IPv6 CIDR ranges**.
> 3. Configure **`real_ip_header X-Forwarded-For;`**.
> 4. Enable **`real_ip_recursive on;`** so NGINX traverses the header right-to-left, skips all trusted proxies (ALB and Cloudflare), and extracts the true client IP.
> 5. Key **`limit_req_zone`** on **`$binary_remote_addr`** and set **`limit_req_status 429;`**."

---

## 14. Key Takeaways

| Concept | Core Architectural Role |
| :--- | :--- |
| **Cloudflare** | Edge defense, CDN caching, and volumetric DDoS protection. |
| **AWS ALB** | Private cloud ingress and Multi-AZ load balancing. |
| **NGINX Real IP (`real_ip_recursive on`)** | Traverses multi-hop proxy chains to identify the true originating client IP. |
| **NGINX Rate Limiting (`limit_req_zone`)** | Protects web/API servers from per-IP request flooding. |
| **Node.js / Redis Rate Limiting** | Protects business endpoints using authenticated user identities (JWT/User ID). |
