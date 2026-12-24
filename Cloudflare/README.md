# Cloudflare vs AWS

**Cloudflare is a completely separate company from AWS.** They are two independent cloud technology providers.

- **AWS** provides the infrastructure where you host your banking application.
- **Cloudflare** provides an additional security, performance and networking layer that can sit in front of your AWS infrastructure.

The key question: if AWS already provides CDN, WAF, DDoS protection, DNS and load balancing, why would we need Cloudflare?

## 1. Is Cloudflare separate from AWS?

Yes.

| Company | Role |
| ------- | ---- |
| **Cloudflare** | Independent company providing a global network, security, CDN and edge services. |
| **Amazon Web Services** | Cloud infrastructure, compute, databases, networking and managed services. |

They can work together. You do not need to choose one exclusively.

## 2. Real-life banking application architecture

Suppose the banking application is hosted entirely on AWS, with the public domain `banking.example.com`. You can deploy it in two ways.

### Option A: AWS only

```mermaid
flowchart TD
    A[Banking customers<br/>Browser / Mobile App] --> B[Route 53<br/>DNS]
    B --> C[CloudFront + AWS WAF<br/>CDN + Web security]
    C --> D[AWS ALB<br/>Load balancing]
    D --> E[AWS VPC - Private Subnets<br/>NGINX → Angular / Node.js]
    E --> F[(Amazon RDS PostgreSQL)]
```

You can build a complete production architecture without Cloudflare.

### Option B: Cloudflare + AWS

```mermaid
flowchart TD
    A[Banking customers<br/>Browser / Mobile App] --> B[Cloudflare<br/>DNS + CDN + WAF + DDoS protection + Edge security]
    B --> C[AWS CloudFront optional + AWS WAF<br/>Additional AWS edge services if required]
    C --> D[AWS ALB<br/>Load balancing]
    D --> E[AWS VPC - Private Subnets<br/>NGINX → Angular / Node.js]
    E --> F[(Amazon RDS PostgreSQL)]
```

> **Note:** CloudFront and AWS WAF are optional in Option B. You would normally avoid duplicating services unless there is a specific reason.

## 3. What can Cloudflare do that AWS cannot?

AWS can provide equivalents for most Cloudflare capabilities. However, AWS cannot provide Cloudflare's exact network, products, operating model and commercial offering.

| Capability                  | Cloudflare                 | AWS equivalent                                                        |
| --------------------------- | -------------------------- | --------------------------------------------------------------------- |
| DNS                         | Cloudflare DNS             | Route 53                                                              |
| CDN                         | Cloudflare CDN             | CloudFront                                                            |
| WAF                         | Cloudflare WAF             | AWS WAF                                                               |
| DDoS                        | Cloudflare DDoS protection | AWS Shield                                                            |
| Global traffic routing      | Cloudflare Load Balancing  | Route 53 / Global Accelerator                                         |
| Edge computing              | Cloudflare Workers         | CloudFront Functions / Lambda@Edge                                    |
| Zero Trust access           | Cloudflare Access          | AWS Verified Access                                                   |
| Secure private connectivity | Cloudflare Tunnel          | AWS Client VPN / Systems Manager / other private connectivity options |
| Multi-cloud networking      | Cloudflare network         | AWS networking plus third-party integrations                          |

### What makes Cloudflare different?

1. **Independent global network**
   Cloudflare operates its own globally distributed network. It can protect and accelerate traffic before it reaches AWS, Azure, Google Cloud or even your own data centre.

2. **Multi-cloud flexibility**
   Suppose your banking application has:
   - A primary application on AWS.
   - A backup application on Azure.
   - Another application hosted in your own data centre.

   Cloudflare can act as a common edge layer in front of these different environments, so you aren't restricted to AWS infrastructure.

3. **Cloudflare Tunnel**
   You can expose an application securely without directly exposing your origin server to the public internet. For example, you could connect an internal application running on your local Docker Desktop through Cloudflare Tunnel. AWS has alternative connectivity and access solutions, but the experience and architecture are different.

4. **Integrated security and networking**
   Cloudflare offers DNS, CDN, WAF, DDoS protection, Zero Trust and other services through one integrated platform. AWS provides comparable building blocks, but you often configure and integrate several AWS services.

## 4. Which should you choose for the banking application?

For an Angular + Node.js + PostgreSQL banking architecture:

| Requirement         | Recommendation        |
| ------------------- | --------------------- |
| Application hosting | AWS                   |
| Database            | Amazon RDS PostgreSQL |
| Load balancing      | AWS ALB               |
| Application routing | NGINX (if needed)     |
| CDN                 | CloudFront            |
| WAF                 | AWS WAF               |
| DDoS protection     | AWS Shield            |
| DNS                 | Route 53              |

You can introduce Cloudflare later if you need its global edge network, multi-cloud capabilities, Zero Trust services or integrated security platform.

> **Cost note:** Cloudflare's bandwidth pricing can be attractive, but it does not automatically eliminate AWS origin egress charges. Your AWS infrastructure may still incur data-transfer costs, depending on the architecture and traffic path.

## 5. The most important concept to remember

- **AWS = where your application lives.** Compute, databases, networking, storage and application infrastructure.
- **Cloudflare = an independent network and security layer in front of your application.** Traffic protection, acceleration, DNS, edge computing and Zero Trust.

**Suggestion:** Learn AWS architecture first, then learn how Cloudflare integrates with AWS. This helps you understand both AWS-native enterprise architecture and multi-cloud enterprise architecture.

---

# Cloudflare "Checking your browser..." screen

You've probably seen a screen like this when opening a website:

> **"Checking your browser before accessing..."**

This is commonly associated with **Cloudflare's security challenge mechanism**. Using the banking application example, here is what happens behind the scenes.

## 1. Why does Cloudflare show this screen?

Imagine someone visits `https://banking.example.com`.

Cloudflare sits between the visitor and your AWS-hosted application. Before allowing the request through, it may check whether the incoming traffic looks legitimate. It looks for suspicious signals such as:

- Automated bot behaviour.
- Suspicious IP reputation.
- Unusual request patterns.
- Potential malicious traffic.
- Browser and request characteristics.

If Cloudflare needs additional verification, it displays a browser challenge.

## 2. What happens behind the scenes?

```mermaid
flowchart TD
    A[Customer's browser<br/>Requests banking.example.com] --> B[Cloudflare Edge<br/>Checks security rules and traffic signals]
    B -->|Legitimate| C[Request allowed]
    B -->|Needs verification| D[Browser challenge]
    D -->|Passed| C
    C --> E[AWS Application Load Balancer<br/>Receives allowed traffic]
    E --> F[AWS VPC<br/>NGINX → Angular / Node.js → PostgreSQL]
```

## 3. Does Cloudflare always show this page?

No. There are different possible outcomes:

| Situation                   | Cloudflare action   |
| --------------------------- | ------------------- |
| Normal visitor              | Allow request       |
| Suspicious visitor          | Browser challenge   |
| Verified legitimate visitor | Allow request       |
| Clearly malicious request   | Block request       |
| Rate limit exceeded         | Rate-limit response |

Cloudflare can also perform security checks silently without showing a challenge page.

## 4. Is this the same as AWS WAF?

Not exactly, but there is a similar concept.

- Cloudflare uses products such as **Managed Challenge**, JavaScript Detections and Bot Management.
- AWS WAF provides CAPTCHA, Challenge actions, managed rule groups and other protections.

Both can help distinguish legitimate traffic from potentially automated or malicious traffic.

> **Important:** A browser challenge is not authentication. Passing it does not mean the customer is logged into their banking account.

---

# Layered security: Cloudflare + AWS WAF + NGINX

Suppose your request passes through:

`Customer → Cloudflare → AWS ALB → NGINX → Node.js`

Now imagine a malicious bot sends 10,000 requests. Where would you prefer to block it?

1. At Cloudflare, before traffic reaches AWS.
2. At AWS WAF, before traffic reaches your application.
3. At NGINX, before traffic reaches Node.js.

**The enterprise answer is often to use multiple layers of protection**, because each layer protects a different part of your infrastructure.

The best answer is **all three layers: Cloudflare + AWS WAF + NGINX**. Each layer has a different responsibility.

## 1. Banking application architecture

Suppose your application is `https://banking.example.com`. A customer (for example, IP `49.36.120.10`) accesses it through the following architecture:

```mermaid
flowchart TD
    A[Customer / Browser<br/>IP: 49.36.120.10] --> B[1. Cloudflare<br/>First security layer<br/>Global DDoS protection, bot detection, edge rate limiting]
    B --> C[2. AWS WAF<br/>Second security layer<br/>Managed rules, SQL injection detection, IP rules, rate-based rules]
    C --> D[3. AWS Application Load Balancer<br/>Distributes traffic across healthy application targets]
    D --> E[4. NGINX<br/>Third security layer<br/>Application-level rate limiting, request size limits, routing]
    E --> F[5. Node.js Banking API<br/>Authentication, authorization, business rules]
    F --> G[(PostgreSQL<br/>Customer accounts and transactions)]
```

## 2. Real-life example: a malicious bot attacks the banking application

A malicious bot sends thousands of requests to `https://banking.example.com/api/login`, trying to guess customer passwords with automated requests (a brute-force attack). Here is how the three security layers respond.

### Layer 1: Cloudflare - stop malicious traffic at the edge

Imagine the attacker sends 10,000 requests from suspicious IP addresses. Cloudflare receives them before they reach AWS and checks:

- Is the IP reputation suspicious?
- Does the traffic look automated?
- Is the request pattern abnormal?
- Does it violate configured security or rate-limiting rules?

**Example:** suppose a configured Cloudflare rule limits a particular source to 100 requests per minute.

| Incoming requests            | Cloudflare action                      |
| ---------------------------- | -------------------------------------- |
| First 100                    | Allowed, subject to other rules        |
| Requests exceeding limit     | Rate-limited                           |
| Suspicious automated traffic | Challenge or block, depending on rules |

The exact outcome depends on the configured rules and challenge settings.

**Why is this useful?** Malicious traffic is stopped before consuming your AWS ALB, NGINX and Node.js resources. Think of Cloudflare as the security guard at the entrance of a large office building.

### Layer 2: AWS WAF - protect your AWS application

Suppose some malicious requests pass through Cloudflare. They now reach AWS WAF, which is associated with your AWS ALB, and it performs another security inspection.

For example, an attacker sends this request:

```
GET /api/customers?id=10
```

But the query contains a malicious SQL injection payload:

```
?id=10' OR '1'='1
```

AWS WAF can inspect the request using SQL injection detection rules. If the request matches a blocking rule, it is **blocked by AWS WAF** and does not reach your ALB target.

Other AWS WAF protections include:

- AWS Managed Rules.
- IP reputation rules.
- Rate-based rules.
- Known malicious request patterns.
- CAPTCHA and Challenge actions.

**Why do we need AWS WAF if Cloudflare already has WAF?** AWS WAF provides an additional security boundary close to your AWS infrastructure. It can also apply AWS-specific managed rules and policies independently of Cloudflare.

### Layer 3: NGINX - protect your application servers

Now imagine a request passes through Cloudflare and AWS WAF and reaches your NGINX container. NGINX can apply application-specific rate limits, with different limits for different endpoints:

| API endpoint     | Example limit      |
| ---------------- | ------------------ |
| `/api/login`     | 5 requests/minute  |
| `/api/otp/send`  | 3 requests/minute  |
| `/api/customers` | 30 requests/minute |
| `/api/balance`   | 20 requests/minute |

These are illustrative policies, not universal recommended production limits.

Why different limits? Sending an OTP is more sensitive than fetching a normal customer profile.

#### Example NGINX configuration

```nginx
http {
    limit_req_zone $binary_remote_addr
        zone=login_limit:10m
        rate=5r/m;

    server {
        listen 80;

        location /api/login {
            limit_req zone=login_limit
                burst=2 nodelay;

            proxy_pass http://node_backend;
        }
    }
}
```

What does this mean?

- `limit_req_zone`: Creates a rate-limiting zone.
- `$binary_remote_addr`: Identifies the client using its IP address.
- `rate=5r/m`: Allows an average of five requests per minute per IP.
- `burst=2`: Allows a small temporary burst of two additional requests.
- `nodelay`: Allows permitted burst requests immediately rather than delaying them.

NGINX rejects excess requests, normally with HTTP 503 by default (configurable using `limit_req_status`).

> **Important:** Behind Cloudflare and ALB, you must configure trusted real-client-IP handling correctly. Otherwise, NGINX may see a proxy IP instead of the original customer's IP, causing incorrect rate limiting. Never trust arbitrary client-supplied forwarding headers.

## 3. Following one attack through all three layers

```mermaid
flowchart TD
    A[Attacker sends automated requests<br/>10,000 login attempts] --> B[Cloudflare<br/>Blocks some<br/>Detects suspicious traffic and applies edge rate limits or challenges]
    B --> C[AWS WAF<br/>Blocks some<br/>Inspects requests that reach AWS and blocks those matching security rules]
    C --> D[NGINX<br/>Blocks excess<br/>Applies endpoint-specific request limits before forwarding to Node.js]
    D --> E[Node.js<br/>Receives permitted requests<br/>Performs authentication, account-level protections and business validation]
```

The numbers blocked at each layer are not predetermined. They depend on the rules, traffic patterns and whether the attacker changes IP addresses.

## 4. What happens if we don't use all three?

| Architecture         | What happens                                                                 |
| -------------------- | ---------------------------------------------------------------------------- |
| Cloudflare only      | Edge protection, but no independent AWS WAF or NGINX rate-limiting layer     |
| Cloudflare + AWS WAF | Two security inspection layers, but no NGINX endpoint-specific rate limiting |
| Cloudflare + NGINX   | No independent AWS WAF protection                                            |
| AWS WAF + NGINX      | AWS protection, but no Cloudflare edge network                               |
| All three            | Layered protection at edge, AWS perimeter and application proxy             |

IP-based rate limiting alone cannot prevent distributed brute-force attacks, because an attacker may use thousands of different IP addresses. Your Node.js backend should additionally implement:

- Account-based login attempt limits.
- Progressive delays.
- MFA / OTP verification.
- Credential-stuffing detection.
- Session and token security.

## 5. Recommendation for an enterprise banking architecture

Divide the responsibilities like this:

| Layer      | Primary responsibility                                    |
| ---------- | --------------------------------------------------------- |
| Cloudflare | Global edge security and bot mitigation                   |
| AWS WAF    | AWS perimeter security                                    |
| AWS ALB    | Distribute traffic to healthy targets                     |
| NGINX      | Reverse proxy, routing and endpoint rate limiting         |
| Node.js    | Authentication, authorization and business-level security |
| PostgreSQL | Database permissions and data protection                  |

**Real-life analogy:**

- Cloudflare = security guard outside the office campus.
- AWS WAF = security checkpoint at the building entrance.
- NGINX = security guard at the department entrance.
- Node.js = bank employee who verifies the customer's identity and permissions.

Each layer has a different job. None replaces the others completely.

## 6. One critical production consideration

If you put Cloudflare in front of AWS ALB, don't leave your ALB freely accessible to everyone if you intend Cloudflare to be your public entry point.

Restrict origin access appropriately, for example through Cloudflare IP allowlisting, authenticated origin connections such as Authenticated Origin Pulls, or another supported origin-authentication design. Otherwise, an attacker could bypass Cloudflare and directly target your AWS ALB.

**The biggest lesson:** Security should be layered, but it should also be correctly configured. Three poorly configured security layers do not automatically provide better protection than one properly configured layer.

---

# How widely are Cloudflare and AWS ALB + AWS WAF used?

There is no reliable public figure that says exactly how many applications use Cloudflare versus AWS Application Load Balancer (ALB) + AWS WAF.

However, both architectures are widely used in production, and they serve slightly different needs. They are **not mutually exclusive**: an enterprise application can use Cloudflare and AWS ALB + AWS WAF together.

## 1. How widely is Cloudflare used?

According to W3Techs (24 December 2026):

| Metric                 | Share | Meaning                                                                      |
| ---------------------- | ----- | ---------------------------------------------------------------------------- |
| All websites           | 31.3% | Use Cloudflare as a reverse proxy                                            |
| Known reverse proxies  | 87.1% | Use Cloudflare among websites with an identified reverse proxy               |

Source: [W3Techs Cloudflare usage statistics](https://w3techs.com/technologies/details/cn-cloudflare).

> These are website adoption estimates, not application counts.

## 2. How widely are AWS ALB + AWS WAF used?

AWS does not publish a reliable global count of applications using this exact combination. However, it is a common architecture for applications hosted on AWS, particularly enterprise applications.

| Service       | Purpose                                                          |
| ------------- | ---------------------------------------------------------------- |
| AWS ALB       | Distributes incoming HTTP/HTTPS traffic                          |
| AWS WAF       | Protects applications against web exploits and malicious requests |
| Both together | Traffic distribution + web application protection                |

See [AWS Application Load Balancer](https://aws.amazon.com/elasticloadbalancing/application-load-balancer/) and [AWS WAF](https://aws.amazon.com/waf/).

## 3. Three common production architectures

### Architecture A – Cloudflare

```mermaid
flowchart LR
    U[Users] --> CF[Cloudflare] --> A[Application]
```

Suitable for websites, SaaS applications and applications hosted on different cloud providers.

### Architecture B – AWS WAF + ALB

```mermaid
flowchart LR
    U[Users] --> W[AWS WAF] --> ALB[ALB] --> A[Application]
```

Suitable for applications hosted inside AWS.

### Architecture C – Cloudflare + AWS WAF + ALB (combined protection)

```mermaid
flowchart LR
    U[Users] --> CF[Cloudflare] --> W[AWS WAF] --> ALB[ALB] --> A[Application]
```

Suitable when an organization wants Cloudflare's global edge services and AWS-native application protection.

## 4. Which architecture should you learn for enterprise banking?

For an Angular + Node.js + PostgreSQL banking application, understand all of them:

| Requirement                      | Recommended architecture                          |
| -------------------------------- | ------------------------------------------------- |
| Simple AWS deployment            | AWS WAF + ALB                                     |
| Global CDN and edge protection   | Cloudflare + AWS ALB                              |
| Multiple security layers         | Cloudflare + AWS WAF + ALB                        |
| Internal banking APIs            | Private ALB + appropriate security controls       |

**Recommendation:** Learn AWS WAF + ALB first, because you're focusing on AWS enterprise architecture. Then learn how Cloudflare fits in front of AWS.

Cloudflare and AWS WAF are not necessarily competitors. They can complement each other.
