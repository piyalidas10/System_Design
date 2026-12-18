# Is NGINX Used in Production Even if We Have AWS ALB?

**Yes. NGINX is used in production even when AWS ALB is available.** However, NGINX and AWS Application Load Balancer (ALB) serve overlapping but different purposes.

Using ALB does not mean you must remove NGINX. It depends on your application architecture and what responsibilities you want each component to handle.

## Learning steps covered

**NGINX load balancer track**

- Configure NGINX upstream servers and `proxy_pass`
- Understand round-robin load balancing and frontend availability
- Point your domain to the NGINX load balancer using Route 53
- Obtain a Let's Encrypt certificate with Certbot
- Configure HTTPS and redirect HTTP traffic to HTTPS
- Troubleshoot NGINX configuration errors using `nginx -t`
- Stop a frontend instance and test application access

**AWS ALB track**

- Create an AWS ALB, register EC2 targets, and check target health
- Attach an existing ACM certificate to an HTTPS listener
- Route your domain to the ALB using Route 53 alias records

Both tracks achieve the same goal (load balancing + HTTPS + DNS) using different tools.

## 1. NGINX vs AWS ALB in production

| Capability                  | NGINX                    | AWS ALB                           |
| --------------------------- | ------------------------ | --------------------------------- |
| Load balancing              | Yes                      | Yes                               |
| Reverse proxy               | Yes                      | Yes                               |
| SSL/TLS termination         | Yes                      | Yes (ACM)                         |
| HTTP to HTTPS redirect      | Yes                      | Yes                               |
| Health checks               | Yes                      | Yes                               |
| URL/path-based routing      | Yes                      | Yes                               |
| Static file serving         | Yes                      | No                                |
| SPA fallback (`index.html`) | Yes                      | No                                |
| Custom headers              | Yes                      | Yes, with some limitations        |
| Rate limiting               | Yes                      | Via AWS WAF                       |
| Caching                     | Yes (with configuration) | Limited; typically use CloudFront |
| AWS-managed service         | No                       | Yes                               |

## 2. Three common production architectures

### Architecture A: AWS ALB only (without NGINX)

Common for AWS-native deployments.

```
Users / Internet
      |
Route 53 --> AWS ALB
              (HTTPS listener, ACM certificate, path-based routing)
      |
      ├── EC2 / ECS 1  (Angular + Node.js)
      └── EC2 / ECS 2  (Angular + Node.js)
```

- ALB distributes traffic across healthy targets.
- ACM manages HTTPS certificates.
- Route 53 points your domain to ALB.
- NGINX is not required.

### Architecture B: AWS ALB + NGINX

Both are used together.

```
Users / Internet
      |
Route 53 --> AWS ALB
              (HTTPS termination using ACM)
      |
NGINX Reverse Proxy
 (custom routing, proxy rules, static files)
      |
      ├── Frontend: Angular
      └── Backend: Node.js API
```

Why use both?

- ALB handles external traffic distribution and AWS integration.
- NGINX handles application-level reverse proxy rules.
- NGINX can serve Angular static files and implement SPA fallback.
- NGINX can provide custom rate limiting and caching.

Only introduce NGINX if its additional functionality is needed.

### Architecture C: NGINX only (without ALB)

Common in VM-based deployments.

```
Users / Internet
      |
NGINX on EC2
 (SSL, reverse proxy, load balancing)
      |
      ├── EC2 1  (Frontend)
      └── EC2 2  (Frontend)
```

Here, NGINX performs load balancing itself using `upstream` servers and `proxy_pass`.

But you must manage NGINX availability, scaling, certificate renewal and failover yourself.

## 3. Applying this to the Angular + Node.js + Ollama project

For the Enterprise Text-to-SQL application, distinguish the local and production setups:

| Component       | Local Docker Compose         | AWS production                           |
| --------------- | ---------------------------- | ---------------------------------------- |
| Angular         | Container                    | S3 + CloudFront or ECS                   |
| Node.js         | Container                    | ECS / EC2                                |
| PostgreSQL      | Container                    | RDS PostgreSQL                           |
| Ollama          | Container                    | EC2 GPU/CPU instance, depending on model |
| NGINX           | Reverse proxy                | Optional                                 |
| Load balancer   | NGINX (if needed)            | AWS ALB                                  |
| SSL certificate | Local/self-signed or Certbot | ACM                                      |
| DNS             | localhost                    | Route 53                                 |

**Recommendation** for a typical AWS production architecture:

- Route 53 → ALB
- ALB → Angular hosting / Node.js backend targets
- ACM → HTTPS
- RDS → PostgreSQL
- Private compute → Ollama

Add NGINX only if you need its application-level capabilities.

## 4. Certbot vs ACM

The learning steps demonstrate two different approaches to SSL management.

| NGINX deployment                          | ALB deployment                                                    |
| ----------------------------------------- | ----------------------------------------------------------------- |
| Certbot obtains Let's Encrypt certificate | ACM provides certificate                                          |
| NGINX loads certificate and private key   | ALB uses ACM certificate                                          |
| You manage renewal                        | ACM-managed public certificates renew automatically when eligible |
| Configure HTTP → HTTPS in NGINX           | Configure redirect on ALB HTTP listener                           |

## Final takeaway

NGINX is not obsolete because AWS ALB exists.

- **ALB:** AWS-managed entry point and traffic distributor.
- **NGINX:** Configurable application-level reverse proxy and web server.

You can use either one independently or both together. Base the decision on responsibilities, not simply on whether you are deploying to AWS.

See also: [Do You Need NGINX in Production if You Have AWS ALB?](./do-you-need-nginx-with-aws-alb.md)
