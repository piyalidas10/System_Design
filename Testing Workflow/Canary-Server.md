# Canary Server – Controlled Production Release

A **Canary Release** is a deployment strategy in which you release a new application version to a small percentage of real production users first, instead of deploying it to everyone.

The goal is to **identify problems in the new version before exposing all customers to it.**

## 1. Real-Life Banking Example

Suppose your bank currently runs:

- **Version 1.0:** Existing stable banking application.
- **Version 2.0:** New application with an improved money-transfer feature.

You want to deploy Version 2.0 to production. Instead of immediately sending all customers to Version 2.0, you divide the traffic.

| Version     | Traffic | Servers                  |
| ----------- | ------- | ------------------------ |
| Version 1.0 | 95%     | Existing stable servers  |
| Version 2.0 | 5%      | Canary servers           |

*Illustrative traffic split: 100% of production traffic is distributed between both versions.*

For example:

- 10,000 banking customers access the application.
- 9,500 customers use Version 1.0.
- 500 customers use Version 2.0.

The 500 customers are your initial canary audience.

## 2. Understand the Request Journey

```mermaid
flowchart TD
    A[Banking customers<br/>10,000 incoming requests - illustrative] --> B[AWS Application Load Balancer<br/>Traffic routing / weighted target groups]
    B -->|95% traffic| C[Production Target Group<br/>Version 1.0<br/>Existing application instances]
    B -->|5% traffic| D[Canary Target Group<br/>Version 2.0<br/>New application instances]
```

Both versions can use the same compatible production database.

The important point: **Both application versions run simultaneously in production.** Only a small portion of traffic reaches the new version.

## 3. What Should You Monitor?

Once Version 2.0 receives real production traffic, monitor these five areas.

| Monitoring area      | Banking example                          |
| -------------------- | ---------------------------------------- |
| Application errors   | HTTP 500, application crashes            |
| API response time    | Money transfer API takes 5 seconds       |
| CPU and memory       | New application consumes excessive RAM   |
| Transaction failures | Failed fund transfers                    |
| Business metrics     | Successful transfers, login success rate |

For example, suppose Version 1.0 processes transactions successfully, but Version 2.0 starts producing transaction failures. You should immediately stop increasing traffic to Version 2.0 and investigate.

## 4. Canary Release Decision

```mermaid
flowchart TD
    A[Monitor Version 2.0] --> B{Healthy?}
    B -->|Yes: errors within limits,<br/>latency acceptable,<br/>transactions succeed| C[Increase traffic]
    B -->|No: high error rate,<br/>slow APIs or<br/>transaction failures| D[Rollback]
```

### Example rollout strategy

| Stage   | Version 1.0 | Version 2.0 |
| ------- | ----------- | ----------- |
| Initial | 100%        | 0%          |
| Canary  | 95%         | 5%          |
| Stage 2 | 90%         | 10%         |
| Stage 3 | 75%         | 25%         |
| Stage 4 | 50%         | 50%         |
| Final   | 0%          | 100%        |

These percentages are illustrative. The rollout should advance only when monitoring and validation pass.

## 5. What Happens If the Canary Fails?

Suppose Version 2.0 causes a serious transaction issue. The deployment system or release operator:

1. Stops sending new traffic to Version 2.0.
2. Routes production traffic back to Version 1.0.
3. Investigates application logs and metrics.
4. Fixes the issue.
5. Runs the canary deployment again.

> **Important:** Rollback must also consider database changes. If Version 2.0 modified the database schema incompatibly, simply routing traffic back to Version 1.0 might not be sufficient. Use backward-compatible database migrations.

## 6. Common Ways to Implement Canary Deployment

There are three popular approaches.

**A. Load balancer / infrastructure routing**

Use AWS ALB weighted target groups to distribute requests between v1.0 and v2.0. Useful for AWS ECS and other supported target-group deployments.

Details: [Canary-ALB-Load-Balancer-Routing.md](Canary-ALB-Load-Balancer-Routing.md)

**B. Kubernetes / Ingress / Service Mesh**

Deploy two Kubernetes Deployments and use an appropriate traffic-management solution to split traffic.

Tools: Argo Rollouts, Istio, supported ingress controllers.

Details: [Canary-Kubernetes-Ingress-Service-Mesh.md](Canary-Kubernetes-Ingress-Service-Mesh.md)

**C. Feature flags**

Deploy the new code but enable the new feature only for selected users.

Tools: LaunchDarkly, Unleash, or custom feature-flag services.

Details: [Canary-Feature-Flags.md](Canary-Feature-Flags.md)

## 7. How Does This Fit into Your Release Pipeline?

```mermaid
flowchart LR
    DEV[DEV<br/>Developer implementation] --> ST[ST<br/>System Testing] --> AIT[AIT<br/>Application Integration Testing] --> SIT[SIT<br/>System Integration Testing] --> Canary[Canary Server<br/>Small % of real production traffic] --> Prod[PROD – Full Release<br/>100% production traffic]
```

**One important distinction:** Canary is already a production deployment. It is not another testing environment like SIT. Real production users and real production workloads can reach the new version.

## Interview-Ready Definition

A Canary Release is a controlled production deployment strategy where a new application version is initially exposed to a small percentage of production traffic. We monitor application health, infrastructure metrics, API performance and business KPIs. If everything works correctly, we gradually increase traffic until the new version reaches 100%. If problems occur, we roll back traffic to the stable version.

**Remember:** Canary Release = Deploy small → Monitor → Validate → Increase traffic or Roll back.
