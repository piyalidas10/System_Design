# NGINX: Self-Managed vs AWS-Managed Services

**NGINX is not an AWS-native managed service. It is third-party software that you can deploy on AWS infrastructure.**

If a cloud developer chooses to use NGINX, the team is responsible for managing it.

## 1. Who manages NGINX in production?

Suppose you deploy NGINX on AWS ECS or EC2.

| Responsibility                | Who manages it?                             |
| ----------------------------- | ------------------------------------------- |
| Install NGINX                 | Development / DevOps team                   |
| Create NGINX Docker image     | Development / DevOps team                   |
| Configure `nginx.conf`        | Development team                            |
| Configure reverse proxy rules | Development team                            |
| SSL certificate integration   | DevOps / Cloud team                         |
| Security patches              | DevOps / Platform team                      |
| NGINX version upgrades        | DevOps / Platform team                      |
| Scaling NGINX instances       | DevOps / Platform team                      |
| Monitoring and logging        | DevOps / Platform team                      |
| AWS infrastructure            | AWS manages underlying cloud infrastructure |

AWS manages the infrastructure, but **you manage the NGINX software and its configuration**.

## 2. NGINX vs AWS-managed services: Management responsibility

### Self-managed: NGINX on AWS ECS / EC2

Your team manages:

- NGINX installation and configuration.
- Container image and upgrades.
- Security patches.
- Capacity and scaling.

### AWS-managed: AWS Application Load Balancer (ALB)

AWS manages:

- Load balancer infrastructure.
- Underlying software maintenance.
- Infrastructure availability and scaling.

Your team manages:

- Listener rules.
- Target groups.
- Security groups.
- Routing configuration.

## 3. What happens in your Docker project?

Currently, the architecture is:

```
Docker Compose
    |
    ├── NGINX
    |     ├── Port 80
    |     ├── /       → Angular
    |     └── /api/   → Node.js
    |
    ├── Angular
    ├── Node.js
    ├── PostgreSQL
    └── Ollama
```

If you move this architecture to AWS ECS, you can deploy NGINX as another container.

Alternatively, you can remove NGINX and configure ALB to handle the routing.

## 4. Important cloud architecture concept

There are two types of services you will encounter when working with AWS:

| Type                  | Examples                         | Management                                        |
| --------------------- | -------------------------------- | ------------------------------------------------- |
| Self-managed software | NGINX, PostgreSQL, Redis, Ollama | Your team manages the software                    |
| AWS-managed services  | ALB, RDS, Bedrock, Cognito, S3   | AWS manages the underlying service infrastructure |

This is an important distinction when learning cloud architecture.

**Recommendation:** As you move towards Technology / AI Transformation Leadership, understand the difference between self-managed infrastructure and managed cloud services. It directly affects operational costs, maintenance responsibilities, scalability and team requirements.
