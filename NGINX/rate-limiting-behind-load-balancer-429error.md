# NGINX Rate Limiting Behind a Load Balancer (X-Forwarded-For and Real IP)

Have you ever enabled rate limiting (`limit_req_zone`) on NGINX behind an AWS Application Load Balancer or Cloudflare, only for the entire site to go down with `429 Too Many Requests`?

When your application runs behind a load balancer or Cloudflare, NGINX rate limiting can break unless NGINX is told how to find the real client IP.

Architecture used in this note: Angular + Node.js + NGINX + AWS ALB.

## What went wrong?

- By default, NGINX reads `$remote_addr` as the client IP.
- When traffic passes through an AWS ALB or WAF, `$remote_addr` becomes the private IP of the load balancer (e.g., `10.0.1.45`).
- Your rate limiter sees thousands of requests coming from **one IP** (your ALB) and blocks the load balancer entirely, dropping all legitimate traffic.

## 1. What is the problem?

```
Users / Browsers
  User A (103.10.10.1)
  User B (103.10.10.2)
  User C (103.10.10.3)
        |
AWS Application Load Balancer (ALB)   private IP: 10.0.1.50
        |
NGINX   (rate limiting enabled)
        |
Node.js Backend API
```

| User   | Actual IP   |
| ------ | ----------- |
| User A | 103.10.10.1 |
| User B | 103.10.10.2 |
| User C | 103.10.10.3 |

But NGINX sees every request coming from `10.0.1.50` (the ALB private IP), because the ALB forwards the requests to NGINX.

If NGINX uses the immediate connection's source IP for rate limiting, it treats all users as the same client.

## 2. How does this break rate limiting?

Suppose NGINX allows a maximum of 10 requests per second per IP. User A sends 10 requests and User B sends 2.

| Request | IP seen by NGINX | Request count |
| ------- | ---------------- | ------------- |
| User A  | 10.0.1.50        | 1-10          |
| User B  | 10.0.1.50        | 11-12         |

Requests 11-12 get **429 Too Many Requests**, so User B is blocked even though they sent only two requests.

NGINX is limiting the ALB's IP instead of individual users' IPs.

## 3. What is X-Forwarded-For?

`X-Forwarded-For` is an HTTP request header used by proxies and load balancers to communicate the originating client's IP address.

```
GET /api/accounts HTTP/1.1
Host: banking.example.com
X-Forwarded-For: 103.10.10.1
```

With this header, NGINX can identify the original client IP.

## 4. How to fix it in NGINX

NGINX provides the `ngx_http_realip_module`, which replaces the apparent client address with the address supplied by a trusted proxy.

Example (`http` context shown for clarity):

```nginx
http {

    # Trust only your ALB's private network
    set_real_ip_from 10.0.1.50;

    # Read original client IP
    real_ip_header X-Forwarded-For;

    # Rate limit based on the real client IP
    limit_req_zone $binary_remote_addr
                   zone=api_limit:10m
                   rate=10r/s;

    server {
        listen 80;

        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;

            proxy_pass http://backend:3000;
        }
    }
}
```

> If you put this in `conf.d/default.conf`, omit the outer `http { }` wrapper. Files in `conf.d` are already included inside the `http` block of `nginx.conf`.

| Directive             | Purpose                                                       |
| --------------------- | ------------------------------------------------------------- |
| `set_real_ip_from`    | Specifies trusted proxy IP addresses                          |
| `real_ip_header`      | Identifies the header containing the client IP                |
| `$binary_remote_addr` | Uses the resolved client IP as the rate-limit key             |
| `limit_req_zone`      | Defines the rate-limiting zone and request rate               |
| `limit_req`           | Applies the rate limit                                        |

> **Important:** Trust only your actual proxy infrastructure. Do not blindly trust `0.0.0.0/0` or arbitrary client-supplied forwarding headers. An ALB has multiple IPs (one per AZ/subnet, and they can change), so in practice use the trusted subnet CIDRs, for example the ALB's public subnets such as `10.0.1.0/24` and `10.0.2.0/24`. Also secure the backend so requests cannot bypass the ALB.

## 5. What happens after the fix?

| | User A | User B | User C |
| --- | --- | --- | --- |
| **Before** | blocked with 429 (all share ALB IP) | blocked with 429 | blocked with 429 |
| **After** | independent limit (103.10.10.1) | independent limit (103.10.10.2) | independent limit (103.10.10.3) |

## 6. How does this apply to an AWS production architecture?

| Component  | Responsibility                                     |
| ---------- | -------------------------------------------------- |
| Cloudflare | Edge protection, WAF, rate limiting                |
| AWS ALB    | Distributes traffic across application targets     |
| NGINX      | Reverse proxy, routing, additional rate limiting   |
| Node.js    | Application-level authorization and business logic |
| PostgreSQL | Data storage                                       |

- AWS ALB normally adds the `X-Forwarded-For` header. NGINX must be configured to trust the ALB before using that header for client identification.
- If Cloudflare is in front of the ALB, configure the trusted proxy chain carefully so the actual client IP is extracted rather than blindly trusting a spoofable header. When `X-Forwarded-For` contains a chain of IPs, `real_ip_recursive on;` makes NGINX skip trusted proxies and pick the last untrusted address.

## Interview takeaway

> When an application is behind a reverse proxy or load balancer, rate limiting based on the immediate connection IP can accidentally group all users together. Configure trusted proxy handling to identify the real client IP before applying per-client rate limits.

This is particularly important when deploying an Angular + Node.js banking application behind AWS ALB and NGINX.

See also: [`X-Real-IP.md`](./X-Real-IP.md)
