# NGINX vs AWS ALB vs Google Cloud Load Balancer

NGINX and AWS ALB are not the same thing, even though both can distribute incoming traffic. The explanation in the video is broadly correct, but there are a few technical nuances worth understanding for interviews.

## 1. NGINX vs AWS ALB vs Google Cloud Load Balancer

| Feature            | NGINX Open Source     | AWS ALB                 | Google Cloud Load Balancer                                        |
| ------------------ | --------------------- | ----------------------- | ----------------------------------------------------------------- |
| Type               | Self-managed software | Managed AWS service     | Managed Google Cloud service                                      |
| Infrastructure     | You manage it         | AWS manages it          | Google manages it                                                 |
| Scope              | Depends on deployment | Regional                | Global for supported external configurations                      |
| Load balancing     | Yes                   | Yes                     | Yes                                                               |
| Path-based routing | Yes                   | Yes                     | Yes                                                               |
| Host-based routing | Yes                   | Yes                     | Yes                                                               |
| Health checks      | Passive by default    | Active health checks    | Active health checks                                              |
| SSL termination    | Yes                   | Yes (ACM)               | Yes (Google-managed certificates or other supported certificates) |
| Configuration      | `nginx.conf`          | AWS listeners and rules | URL maps and forwarding rules                                     |

## 2. Understanding the four differences

### Difference 1: Who manages the infrastructure?

- **NGINX:** You install, configure, maintain and monitor NGINX on EC2, VMs or containers.
- **AWS ALB:** AWS manages the underlying load-balancing infrastructure. You configure listeners, rules and target groups.
- **Google Cloud Load Balancer:** Google manages the infrastructure and you configure forwarding rules, URL maps and backends.

### Difference 2: Regional vs Global

This is an important distinction.

- AWS ALB operates within a particular AWS Region and can distribute traffic across multiple Availability Zones.
- Google Cloud offers global external Application Load Balancers that can route users to backends across multiple regions.

```
AWS ALB (one Region)
      |
      ├── EC2 in AZ-a
      └── EC2 in AZ-b

Google global external Application LB (one global anycast IP)
      |
      ├── Backends in us-central1
      ├── Backends in europe-west1
      └── Backends in asia-south1
```

### Difference 3: Routing configuration

The concepts are similar, but the configuration mechanisms differ.

| NGINX         | AWS ALB                | Google Cloud     |
| ------------- | ---------------------- | ---------------- |
| `upstream`    | Target Groups          | Backend Services |
| `proxy_pass`  | Forward action         | URL Maps         |
| `location`    | Listener rules         | Path matchers    |
| `server_name` | Host-header conditions | Host rules       |

NGINX example:

```nginx
upstream backend_servers {
    server 10.0.1.10:3000;
    server 10.0.1.11:3000;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://backend_servers;
    }
}
```

AWS ALB equivalent concept:

```
Listener: HTTPS : 443

Rule 1:
  Path = /api/*
  Action = Forward
  Target Group = backend-tg

Rule 2:
  Path = /*
  Action = Forward
  Target Group = frontend-tg
```

### Difference 4: Health checks

This is where the video needs a little clarification.

- NGINX Open Source uses passive health checking by default.
- NGINX Plus supports active health checks.
- AWS ALB performs active health checks against registered targets.
- Google Cloud Load Balancing supports active health checks for supported backend configurations.

For NGINX Open Source, passive checking can be configured using:

```nginx
upstream backend_servers {
    server 10.0.1.10:3000 max_fails=3 fail_timeout=30s;
    server 10.0.1.11:3000 max_fails=3 fail_timeout=30s;
}
```

It observes failures during actual requests rather than independently polling a health endpoint.

## 3. When should you use which one?

| Scenario                                                     | Recommended choice                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------------------- |
| Self-managed application on VMs                              | NGINX                                                                     |
| AWS application distributed across AZs                       | AWS ALB                                                                   |
| Globally distributed application on GCP                      | Google Cloud Load Balancer                                                |
| AWS application requiring custom reverse-proxy functionality | ALB + NGINX                                                               |
| Docker Compose local development                             | NGINX (optional)                                                          |
| Kubernetes application on AWS                                | ALB via AWS Load Balancer Controller, or another suitable ingress/gateway |

## 4. Applying this to the Enterprise Text-to-SQL application

```
Users
  |
Route 53 + AWS ALB
  (DNS, HTTPS, ACM, load balancing)
  |
  ├── Frontend target: Angular
  └── Backend target:  Node.js
          |
   Private services: PostgreSQL + Ollama
```

This is an illustrative architecture. NGINX is optional and can be introduced inside the frontend or backend hosting layer when needed.

## 5. Interview-ready answer

**"Would you use NGINX or AWS ALB in production?"**

> They are not exactly equivalent, although both support load balancing and reverse proxy capabilities.
>
> NGINX is self-managed software that provides reverse proxying, load balancing, static content serving and custom routing. AWS ALB is a fully managed Layer 7 load balancer that provides application routing, active health checks, high availability across Availability Zones and integration with AWS services.
>
> For an AWS-hosted enterprise application, I would generally prefer ALB for external traffic distribution and use NGINX only when additional application-level proxying, static content serving or custom configuration is required.

**Remember:** NGINX is not automatically required just because you have multiple frontend or backend instances. ALB can distribute traffic directly to those instances.

## 6. Test your understanding

**Question 1.** You deploy an application on AWS EC2 across two Availability Zones. Who should manage external traffic distribution?

- NGINX only
- **AWS ALB** (correct)
- Certbot

ALB is managed by AWS and distributes traffic across healthy registered targets in multiple Availability Zones.

**Question 2.** You need Angular SPA fallback and custom static-file serving. Which component can provide this?

- **NGINX** (correct)
- Route 53
- ACM

NGINX can serve Angular files and return `index.html` for client-side routes.

**Question 3.** Does NGINX Open Source perform active health checks by default?

- Yes
- **No, passive by default** (correct)

NGINX Open Source uses passive health checks by default; NGINX Plus supports active health checks.

**Score: 3/3**
