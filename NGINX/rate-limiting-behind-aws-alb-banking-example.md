# NGINX Rate Limiting Behind AWS ALB – Real-Life Banking Application Example

<img src="./imgs/NGINX Rate Limiting Behind AWS ALB.png" />

Let's understand this through a real-world banking application, using the architecture you have been learning:

**Angular + NGINX + Node.js + PostgreSQL + AWS Application Load Balancer (ALB).**

The most important concept to understand is:

> **NGINX needs to distinguish between the IP address of the infrastructure forwarding a request and the IP address of the actual person making the request.**

These are two completely different things.

---

## 1. First, Understand the Real-Life Scenario

Imagine a bank has an online banking application. Customers can:
- Log in to their banking account.
- View their account balance.
- View transaction history.
- Transfer money.
- Download account statements.

The bank has **10,000 customers** using the application simultaneously.

One customer starts refreshing the transaction-history page repeatedly, generating hundreds of API requests per second.

The bank wants to protect its backend database and API servers using NGINX rate limiting:
> **Rule:** One customer can make a maximum of **10 API requests per second**.

**The Problem:** The application runs behind an **AWS Application Load Balancer (ALB)**.

---

## 2. Understand the Request Journey

```mermaid
flowchart TD
    subgraph Customers ["👥 Bank Customers (Public Internet)"]
        CustA["Customer A<br/>IP: 103.10.10.1"]
        CustB["Customer B<br/>IP: 103.10.10.2"]
        CustC["Customer C<br/>IP: 103.10.10.3"]
    end

    subgraph AWS ["☁️ AWS Cloud Infrastructure"]
        ALB["<b>AWS Application Load Balancer (ALB)</b><br/>• Receives Public HTTPS Requests<br/>• Target-side Connection Private IP: 10.0.1.50"]
        
        subgraph AppTier ["Private Subnet / ECS / EC2"]
            NGINX["<b>NGINX Reverse Proxy</b><br/>• Rate Limiting Enabled<br/>• Sees immediate TCP peer IP"]
            NodeAPI["<b>Node.js Banking API (:3000)</b><br/>• GET /api/accounts<br/>• GET /api/transactions"]
            Postgres[("<b>PostgreSQL (:5432)</b><br/>• Customer & Transaction Data")]
        end
    end

    CustA -->|"HTTPS Request"| ALB
    CustB -->|"HTTPS Request"| ALB
    CustC -->|"HTTPS Request"| ALB
    ALB -->|"Internal TCP Connection (Source: 10.0.1.50)"| NGINX
    NGINX -->|"/api/*"| NodeAPI
    NodeAPI -->|"SQL Queries"| Postgres
```

### What Happens Step-by-Step:
1. Customer A sends a request from `103.10.10.1`.
2. Customer B sends a request from `103.10.10.2`.
3. Customer C sends a request from `103.10.10.3`.
4. AWS ALB receives these requests on its public listener.
5. ALB establishes new TCP connections and forwards them to NGINX.

> ⚠️ **Important:** NGINX receives a network connection directly from the **ALB's private IP**, not directly from each customer's browser.

---

## 3. What Exactly Does NGINX See?

Let's look at one request:
- Customer A opens: `GET /api/accounts`
- Original request comes from: `Customer A IP = 103.10.10.1`

When ALB forwards the request to NGINX, the network connection packet header looks like this:
```text
Source IP:      10.0.1.50 (ALB Private IP)
Destination IP: 10.0.2.15 (NGINX Private IP)
```

Why does NGINX see `10.0.1.50`? Because that is the source IP of the **immediate TCP network connection**.

NGINX has two different pieces of information available:

| Information | Value | Source |
| :--- | :--- | :--- |
| **Actual customer's IP** | `103.10.10.1` | Embedded inside HTTP Header `X-Forwarded-For` |
| **Immediate connection's source IP** | `10.0.1.50` | TCP Socket Peer Address (`$remote_addr` default) |

By default, the NGINX variable `$remote_addr` returns the **immediate connection's source IP**.

Therefore, out-of-the-box:
```nginx
$remote_addr = 10.0.1.50
```

This is the root of the problem.

---

## 4. Why Does This Create a 429 Error for Everyone?

Suppose your NGINX configuration has standard rate limiting:

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
```

This configuration directive:
- Creates a rate-limiting memory zone named `api_limit`.
- Allocates `10 MB` of shared memory (~160,000 IP states).
- Enforces an average rate of **10 requests/second** per unique key.
- Uses `$binary_remote_addr` as the key.

Now imagine normal traffic from three different customers:

| Customer | Actual Requests/sec | IP Seen by NGINX (`$remote_addr`) | Rate-Limit Key Used |
| :--- | :--- | :--- | :--- |
| **Customer A** | 10 req/s | `10.0.1.50` | `10.0.1.50` |
| **Customer B** | 5 req/s | `10.0.1.50` | `10.0.1.50` |
| **Customer C** | 8 req/s | `10.0.1.50` | `10.0.1.50` |

NGINX does not know that these are three separate customers. It sees **23 requests/second arriving from a single IP (`10.0.1.50`)**:

```text
10.0.1.50 → 10 requests (Allowed)
10.0.1.50 → 11 requests (Queued / Burst)
10.0.1.50 → 12 requests (REJECTED: 429 Too Many Requests!)
10.0.1.50 → 13 requests (REJECTED: 429 Too Many Requests!)
```

```text
┌────────────────────────────────────────────────────────┐
│             NGINX Rate-Limit Shared Bucket             │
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

> **The Key Lesson:** The rate limiter is working mathematically as configured. The problem is that it has been given the **wrong client identity** (the load balancer's IP instead of the end user's IP).

---

## 5. What is `X-Forwarded-For`? How Does It Solve the Problem?

Think of AWS ALB as a receptionist in a bank:
1. A customer enters the bank and speaks to the receptionist.
2. The receptionist forwards the customer's request slip to an employee.
3. The employee sees the receptionist delivering the slip, not the customer standing at the entrance.
4. So the receptionist attaches a note to the slip:
   > *"This request originally came from Customer A, whose IP address is 103.10.10.1."*

That note is the **`X-Forwarded-For`** HTTP header.

### Real HTTP Header Example

When Customer A sends a request:
```http
GET /api/accounts HTTP/1.1
Host: banking.example.com
X-Forwarded-For: 103.10.10.1
```

When Customer B sends a request:
```http
GET /api/accounts HTTP/1.1
Host: banking.example.com
X-Forwarded-For: 103.10.10.2
```

Now NGINX receives:

| Customer | Network TCP Source IP | `X-Forwarded-For` Header |
| :--- | :--- | :--- |
| **Customer A** | `10.0.1.50` | `103.10.10.1` |
| **Customer B** | `10.0.1.50` | `103.10.10.2` |
| **Customer C** | `10.0.1.50` | `103.10.10.3` |

> 📌 **Key Rule:** `X-Forwarded-For` does not change the physical TCP network source IP. It carries application-level metadata about the request's origin.

---

## 6. What Does `ngx_http_realip_module` Actually Do?

NGINX provides the built-in module **`ngx_http_realip_module`**.

Its purpose:
> *"When a request arrives from a trusted proxy, inspect the forwarded IP header and automatically replace `$remote_addr` with the true client IP."*

```nginx
# 1. Trust only the ALB's subnet CIDR
set_real_ip_from 10.0.1.0/24;

# 2. Tell NGINX which header holds the real client IP
real_ip_header X-Forwarded-For;

# 3. Enable recursive search across proxy chains
real_ip_recursive on;
```

### Deep Dive into Each Directive:

#### A. `set_real_ip_from <CIDR>`
Tells NGINX to trust IP addresses arriving from this specified network (e.g., AWS ALB subnet `10.0.1.0/24`).
- **Why trust only specific CIDRs?** If you trusted `0.0.0.0/0`, any malicious attacker could send a fake `X-Forwarded-For: 8.8.8.8` header directly to bypass rate limits or spoof identities.

#### B. `real_ip_header X-Forwarded-For;`
Tells NGINX to inspect the `X-Forwarded-For` header for the client's original IP address.

#### C. `real_ip_recursive on;`
Crucial when multiple proxy layers exist (e.g., Cloudflare CDN → AWS ALB → NGINX):

```text
Customer (103.10.10.1)
        │
        ▼
Cloudflare (172.16.1.20)
        │
        ▼
AWS ALB (10.0.1.50)
        │
        ▼
NGINX
```

Header received:
```http
X-Forwarded-For: 103.10.10.1, 172.16.1.20
```

With `real_ip_recursive on`, NGINX examines the IP chain from **right to left**, skips all trusted proxy addresses (ALB and Cloudflare), and selects the **first untrusted public IP** (`103.10.10.1`).

---

## 7. What Happens After Configuring Real IP?

| State | Variable | Value for Customer A | Value for Customer B | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Before Real IP** | `$remote_addr`<br/>`$binary_remote_addr` | `10.0.1.50`<br/>(ALB IP) | `10.0.1.50`<br/>(ALB IP) | ❌ All customers share 1 bucket (false 429s) |
| **After Real IP** | `$remote_addr`<br/>`$binary_remote_addr` | `103.10.10.1`<br/>(Client A) | `103.10.10.2`<br/>(Client B) | ✅ Each customer gets an independent bucket |

Once NGINX parses the trusted header, `$remote_addr` and `$binary_remote_addr` represent the **real client IP**:

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
```

Now Customer A refreshing 100 times/second gets throttled with HTTP 429, while Customer B and Customer C continue banking smoothly!

---

## 8. Complete Practical NGINX Configuration

Production configuration for `conf.d/default.conf`:

```nginx
# ==============================================================================
# /etc/nginx/conf.d/default.conf
# Note: limit_req_zone and set_real_ip_from are configured in http context
# ==============================================================================

# 1. Trust the ALB private subnet CIDRs (adjust to your AWS VPC subnets)
set_real_ip_from 10.0.1.0/24;
set_real_ip_from 10.0.2.0/24;

# 2. Extract original client IP from X-Forwarded-For header
real_ip_header X-Forwarded-For;

# 3. Recursively search proxy chains from right to left
real_ip_recursive on;

# 4. Create rate limiting zone keyed on the resolved real client IP
# 10m = 10 Megabytes of shared memory (~160,000 unique client IPs)
limit_req_zone $binary_remote_addr zone=banking_api_limit:10m rate=10r/s;

server {
    listen 80;
    server_name banking.example.com;

    # Return standard HTTP 429 Too Many Requests (default is 503)
    limit_req_status 429;

    location /api/ {
        # Allow burst of up to 20 requests without delay
        limit_req zone=banking_api_limit burst=20 nodelay;

        proxy_pass http://backend:3000;

        # Forward standard headers to Node.js backend
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Configuration Breakdown:
1. **`limit_req_zone` Placement:** Defined in the `http` context (files inside `conf.d/*.conf` are included inside `http { }` by default).
2. **`limit_req_status 429;`:** Explicitly overrides NGINX's historical default of `503 Service Unavailable` with the modern `429 Too Many Requests`.
3. **`burst=20 nodelay;`:** Handles sudden page load bursts (e.g., initial dashboard load firing multiple simultaneous API calls) without dropping requests or adding artificial latency.
4. **AWS Subnet CIDRs:** ALBs scale dynamically and change their private IP addresses. Always use the **VPC Subnet CIDR** (e.g. `10.0.1.0/24`) rather than hardcoding a single IP address.

Verify that your NGINX binary includes the module:
```bash
nginx -V 2>&1 | grep http_realip_module
```

---

## 9. Multi-Proxy Scenario: What if Cloudflare is Also Present?

In an enterprise banking deployment:

```mermaid
flowchart LR
    Browser["👤 Customer Browser<br/>103.10.10.1"] --> Cloudflare["🛡️ Cloudflare<br/>WAF & CDN<br/>IP: 172.16.1.20"]
    Cloudflare --> ALB["☁️ AWS ALB<br/>Private IP: 10.0.1.50"]
    ALB --> NGINX["⚙️ NGINX Real IP<br/>+ Rate Limiter"]
    NGINX --> NodeJS["🚀 Node.js Banking API"]
```

The header received at NGINX:
```http
X-Forwarded-For: 103.10.10.1, 172.16.1.20
```

### Multi-Proxy Solution:
Configure NGINX to trust **both** the AWS ALB subnet and Cloudflare's published IP ranges:

```nginx
# Trust AWS ALB Subnets
set_real_ip_from 10.0.1.0/24;
set_real_ip_from 10.0.2.0/24;

# Trust Cloudflare Proxy IP Ranges (Example subset)
set_real_ip_from 173.245.48.0/20;
set_real_ip_from 103.21.244.0/22;
set_real_ip_from 103.22.200.0/22;
set_real_ip_from 103.31.4.0/22;
set_real_ip_from 141.101.64.0/18;

real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

With `real_ip_recursive on`:
1. NGINX checks immediate peer (`10.0.1.50` -> Trusted ALB).
2. NGINX checks next IP right-to-left (`172.16.1.20` -> Trusted Cloudflare).
3. NGINX stops at `103.10.10.1` (Untrusted original client) and sets `$remote_addr = 103.10.10.1`.

---

## 10. Important Architecture Concept: IP Address is Not Always a Customer Identity

Consider this corporate banking scenario:
- **100 corporate employees** work in the same office building.
- All 100 employees share **one single public NAT gateway IP**: `49.36.100.10`.

Even with Real IP configured perfectly, NGINX sees `49.36.100.10` for all 100 employees.

### Multi-Layer Rate Limiting Strategy:

| Layer | Strategy | Identifier | What it Protects |
| :--- | :--- | :--- | :--- |
| **Edge (Cloudflare / AWS WAF)** | DDoS Rate Limiting | Geographic / IP / Threat Score | Network bandwidth & Edge infrastructure |
| **Gateway (NGINX)** | IP Rate Limiting | Resolved Real Client IP | Server CPU, RAM & reverse proxy sockets |
| **Application (Node.js)** | User & Token Rate Limiting | Authenticated `User ID` / `JWT` | Database queries, LLM inference & business logic |
| **Endpoint-Specific** | Strict Endpoint Limiting | User ID + Route | Sensitive routes (`/login`, `/transfer`, `/otp`) |

> 🛡️ **Rule of Thumb:** Use NGINX IP rate limiting for **infrastructure & DoS defense**, and Node.js user-level rate limiting (e.g. Redis token bucket) for **business & financial transaction security**.

---

## 11. Testing and Verifying Your Configuration

### Step 1: Validate Syntax and Reload NGINX
```bash
# Test configuration syntax
nginx -t

# Gracefully reload NGINX without dropping connections
nginx -s reload
```

### Step 2: Configure Debug Access Logging
In your `nginx.conf`:

```nginx
log_format rate_debug '$remote_addr - peer: $realip_remote_addr - "$request" status: $status';

access_log /var/log/nginx/access.log rate_debug;
```

### Step 3: Inspect Logs Under Real Traffic
```text
103.10.10.1 - peer: 10.0.1.50 - "GET /api/accounts" status: 200
103.10.10.2 - peer: 10.0.1.50 - "GET /api/accounts" status: 200
103.10.10.1 - peer: 10.0.1.50 - "GET /api/accounts" status: 429
```

- **`$remote_addr`** = `103.10.10.1` (Resolved Real Client IP — used for rate limit key).
- **`$realip_remote_addr`** = `10.0.1.50` (Immediate ALB TCP Peer).

---

## 12. Final Architecture Responsibility Matrix

| Component | Responsibility in Rate Limiting & Routing |
| :--- | :--- |
| **Cloudflare** | Edge CDN caching, WAF rules, volumetric DDoS mitigation |
| **AWS ALB** | Multi-AZ traffic distribution, TLS termination, `X-Forwarded-For` injection |
| **NGINX Real IP Module** | Resolves true client IP from trusted ALB/Cloudflare CIDRs |
| **NGINX Rate Limiter** | Enforces per-IP request frequency limits (`limit_req_zone`) |
| **Node.js API** | Enforces authenticated per-user rate limits (JWT/Redis), auth, RBAC |
| **PostgreSQL** | Stores relational banking transactions and account records |

---

## 13. Interview-Ready Summary

### Q: "Why can NGINX rate limiting fail behind an AWS Application Load Balancer, and how do you fix it?"

> **Answer:**
> "When NGINX runs behind an AWS ALB, the incoming TCP connection originates from the ALB's private IP (`10.0.x.x`) rather than the user's browser.
> 
> By default, NGINX uses `$remote_addr` (the TCP peer IP) as the rate limiting key in `limit_req_zone $binary_remote_addr`. As a result, all requests from thousands of users are grouped into a single shared rate-limit bucket for the ALB IP, causing false `429 Too Many Requests` rejections for innocent users.
> 
> To solve this:
> 1. Use the **`ngx_http_realip_module`**.
> 2. Define `set_real_ip_from <ALB_SUBNET_CIDR>` to trust only the private ALB network.
> 3. Set `real_ip_header X-Forwarded-For;` to read the originating client's IP.
> 4. Enable `real_ip_recursive on;` so proxy chains (e.g. Cloudflare + ALB) are traversed right-to-left to find the original client IP.
> 5. Set `limit_req_status 429;` to return HTTP 429 instead of the default 503."
