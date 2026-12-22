# Canary Release – How It Works in a Real Enterprise Banking Application

There are four important parts to understand:

1. **Deploy two versions side by side** – baseline and canary.
2. **Decide who receives the new version** – traffic percentage, employee group, region or user segment.
3. **Compare canary metrics against baseline metrics** – identify regressions.
4. **Promote or roll back** – gradually release or stop the new version.

Let's connect these concepts to an AWS-based banking application architecture.

## 1. Two Versions Running Simultaneously

Suppose your banking application has two releases:

- Version 1.0 – stable production application.
- Version 2.0 – new release with an improved fund-transfer API.

Both versions run simultaneously in production.

| Role     | Version | Traffic | Description                    |
| -------- | ------- | ------- | ------------------------------ |
| Baseline | v1.0    | 95%     | Stable production deployment   |
| Canary   | v2.0    | 5%      | New production deployment      |

*Illustrative weighted traffic split, not a mandatory configuration.*

> **Important:** Canary does not necessarily mean a separate physical server. It can be a separate deployment, ECS service, Kubernetes Deployment, or target group containing multiple application instances.

## 2. How Do You Decide Who Gets the Canary?

There are several ways to select customers.

| Strategy           | Real-life banking example              |
| ------------------ | -------------------------------------- |
| Random sampling    | Randomly select 5% of requests         |
| Internal employees | Only bank employees initially use v2.0 |
| Geographic region  | Release to Kolkata customers first     |
| User segment       | Release to selected premium customers  |
| Weighted routing   | Send 5% of traffic to v2.0             |

### Two different concepts you should understand

**A. Traffic-based routing**

The load balancer distributes requests based on configured weights.

```
AWS ALB
  ├── 95% → Target Group v1.0
  └──  5% → Target Group v2.0
```

**B. User-based routing**

You select particular users or groups.

```
Bank employees       → v2.0
Kolkata pilot users  → v2.0
Other customers      → v1.0
```

A normal weighted ALB rule is not the same as a guaranteed user-cohort selection mechanism. For employee-only or region-specific targeting, you may need application-level routing, feature flags, or a suitable gateway.

### What about session stickiness?

Suppose a customer logs in and gets Version 2.0. You generally want their subsequent requests to continue reaching a compatible version, rather than unexpectedly switching between v1.0 and v2.0.

This can be implemented through appropriate load-balancer stickiness or consistent application-level routing. Remember that weighted routing and stickiness are separate configuration concerns.

## 3. Compare Metrics – Canary Analysis

This is arguably the most important part of Canary deployment.

You should not simply check whether Version 2.0 is running. You should compare its behaviour against Version 1.0 under comparable production conditions.

**Banking application – monitoring dashboard** (illustrative measurements during the same observation window)

| Metric                   | Baseline v1.0 | Canary v2.0 |
| ------------------------ | ------------- | ----------- |
| HTTP 5xx error rate      | 0.2%          | 2.5%        |
| API response time (p95)  | 250 ms        | 900 ms      |
| CPU utilization          | 45%           | 85%         |
| Memory utilization       | 55%           | 90%         |
| Transaction failure rate | 0.1%          | 3.0%        |

**Canary unhealthy → Decision: Stop the rollout and investigate.**

Version 1.0 is healthy, but Version 2.0 has a significantly higher error rate and transaction failure rate. This tells us that the new application version may have introduced a regression.

### What is p95 response time?

Suppose 100 API requests are processed.

- 95 requests complete within 250 milliseconds.
- The remaining 5 requests take longer.

The p95 response time is approximately 250 milliseconds. It helps identify slow requests that average response time might hide.

### How do you monitor these metrics in AWS?

| AWS service               | Responsibility                                                     |
| ------------------------- | ------------------------------------------------------------------ |
| CloudWatch                | CPU, memory (with appropriate metrics), latency, errors and alarms |
| CloudWatch Logs           | Application logs                                                   |
| AWS X-Ray / tracing tools | Trace requests across services                                     |
| CloudWatch dashboards     | Visualize baseline vs canary                                       |
| CloudWatch Alarms         | Trigger alerts when thresholds are breached                        |

For business metrics, such as successful fund transfers, you generally need application-level instrumentation and custom metrics.

## 4. Promote or Roll Back

After comparing both versions, you have two possible decisions.

**Scenario A – Canary is healthy: promote v2.0**

Gradually increase traffic (illustrative traffic distribution during progressive delivery):

| Stage   | Version 1.0 | Version 2.0 |
| ------- | ----------- | ----------- |
| Initial | 100%        | 0%          |
| Canary  | 95%         | 5%          |
| Stage 2 | 75%         | 25%         |
| Stage 3 | 50%         | 50%         |
| Final   | 0%          | 100%        |

Version 2.0 eventually receives 100% of production traffic.

**Scenario B – Canary is unhealthy: roll back v2.0**

```
Before rollback:
  v1.0 → 95%
  v2.0 →  5%

After rollback:
  v1.0 → 100%
  v2.0 →   0%
```

Stop routing new requests to Version 2.0 and investigate the problem.

You can automate this decision using deployment pipelines, CloudWatch alarms and deployment orchestration.

> **Important distinction:** changing traffic weights is not the same as reverting a deployment or reversing database changes. A rollback strategy must account for all three.

## 5. Common Ways to Implement Canary Deployment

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

## 6. How This Fits into Your Enterprise Release Pipeline

For an Angular + Node.js banking application deployed on AWS:

```mermaid
flowchart TD
    A[CI/CD Pipeline<br/>Build, test and package v2.0] --> B[Deploy v2.0<br/>Create new application instances]
    B --> C[AWS ALB – Canary routing<br/>95% → v1.0 / 5% → v2.0]
    C --> D[CloudWatch monitoring<br/>Errors, latency, CPU, memory and business KPIs]
    D -->|Healthy| E[Increase traffic<br/>100% v2.0]
    D -->|Unhealthy| F[Rollback traffic<br/>100% v1.0]
```

## 7. Important Differences to Remember

| Concept               | Meaning                                                                       |
| --------------------- | ----------------------------------------------------------------------------- |
| Blue-Green deployment | Maintain two environments and switch traffic between them                     |
| Canary deployment     | Gradually expose a new version to a small portion of production traffic       |
| Rolling deployment    | Gradually replace old application instances with new ones                     |
| Feature flag          | Enable or disable specific functionality without necessarily redeploying code |

**Suggested learning roadmap:** Understand AWS ALB weighted target groups first, then implement the same concept using Kubernetes and Argo Rollouts. This will help you understand both traditional enterprise deployment and cloud-native progressive delivery.

## Key Takeaway

**Canary deployment is not just deploying a new server. It is a controlled process of exposing, measuring, validating and progressively releasing a new application version to real production traffic.**
