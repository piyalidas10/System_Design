# Canary Deployment – Load Balancer / Infrastructure Routing

How **AWS Application Load Balancer (ALB) implements Canary deployment** for an enterprise banking application (Angular + Node.js + PostgreSQL).

<img src="./imgs/Canary Deployment Routing Infographic.png" />

The central idea:

**Deploy two versions of your application simultaneously, and configure the load balancer to send a controlled percentage of production traffic to each version.**

You do not need to change the customer's URL or ask customers to select an application version. The load balancer handles traffic distribution.

## 1. First, Understand the Architecture

Suppose your banking application currently runs Version 1.0. You want to release Version 2.0 with an improved money-transfer API. You deploy two separate application versions:

- Version 1.0 – existing stable application.
- Version 2.0 – new application (Canary).

### AWS Canary deployment architecture

```mermaid
flowchart TD
    A[Banking customers<br/>https://banking.example.com] --> B[AWS Application Load Balancer<br/>Weighted routing]
    B -->|95%| C[Target Group A<br/>Node.js v1.0 - Baseline]
    B -->|5%| D[Target Group B<br/>Node.js v2.0 - Canary]
    C --> E[(PostgreSQL)]
    D --> E
```

Both versions can connect to a compatible PostgreSQL database through private networking.

| Target group   | Application version | Traffic |
| -------------- | ------------------- | ------- |
| Target Group A | Node.js v1.0        | 95%     |
| Target Group B | Node.js v2.0        | 5%      |

A target group is a collection of registered targets, such as EC2 instances, IP addresses or ECS tasks.

> **Important:** ALB does not deploy your application. Your CI/CD pipeline deploys the new application instances, and ALB distributes traffic to them.

## 2. Step-by-Step: How Does ALB Distribute Traffic?

Suppose 1,000 customers are accessing `https://banking.example.com/api/transfer`.

**Step 1 – Customer sends a request**

```
Browser
   |
   | HTTPS request
   v
banking.example.com/api/transfer
```

**Step 2 – Request reaches AWS ALB**

The ALB has an HTTPS listener on port 443. The listener has a rule that forwards requests to two target groups.

```
                    AWS ALB
                       |
                HTTPS Listener :443
                       |
               Weighted Forward Rule
                  /          \
               95%            5%
                /              \
       Target Group A      Target Group B
          v1.0                 v2.0
```

**Step 3 – ALB forwards requests**

For illustration, assume 1,000 requests arrive during a period.

| Destination           | Weight | Approximate requests |
| --------------------- | ------ | -------------------- |
| Target Group A (v1.0) | 95     | 950                  |
| Target Group B (v2.0) | 5      | 50                   |
| Total                 | 100    | 1,000                |

The weights are relative values. ALB uses them to distribute requests; the actual distribution over a short period may not be exactly 950 and 50.

**Step 4 – Application processes requests**

- Version 1.0 processes requests sent to Target Group A.
- Version 2.0 processes requests sent to Target Group B.
- Both versions can communicate with PostgreSQL.

**Step 5 – Monitoring**

CloudWatch monitors both versions separately. If Version 2.0 starts producing transaction failures, you stop the rollout and restore traffic to Version 1.0.

## 3. What Exactly Is a Target Group?

A Target Group is a logical collection of application destinations that ALB can forward requests to.

| Target group                         | Role     | Targets                                              |
| ------------------------------------ | -------- | ---------------------------------------------------- |
| Target Group A – Banking API v1.0    | Baseline | Node.js v1 · EC2 / ECS task · 10.0.1.10 and 10.0.2.10 |
| Target Group B – Banking API v2.0    | Canary   | Node.js v2 · ECS task · 10.0.1.20 and 10.0.2.20       |

*Illustrative private IPs. Both target groups can span multiple Availability Zones.*

Notice:

- Target Group A contains old application instances.
- Target Group B contains new application instances.
- Each target group has its own health checks.
- ALB forwards requests to healthy registered targets within the selected target group.

The target group determines *where* the request goes. The individual instances or tasks inside it process the request.

## 4. How Do You Configure This in AWS?

In the AWS Management Console:

1. Open EC2.
2. Select Load Balancers.
3. Select your Application Load Balancer.
4. Open Listeners and rules.
5. Select your HTTPS listener (443).
6. Edit the listener's forwarding action.
7. Add both target groups.
8. Configure their weights.

**Example: ALB weighted forwarding configuration** (illustrative)

**Listener: HTTPS :443 → Forward to multiple target groups**

| Target group          | Weight  |
| --------------------- | ------- |
| Target Group A – v1.0 | 95      |
| Target Group B – v2.0 | 5       |
| **Total weight**      | **100** |

ALB target-group weights range from 0 to 999. The relative weights determine the distribution.

AWS documentation: [Configure weighted target groups for ALB](https://www.repost.aws/knowledge-center/elb-make-weighted-target-groups-for-alb).

## 5. How Does Traffic Increase from 5% to 100%?

Initially, your ALB listener has:

```
Target Group A (v1.0) = 95
Target Group B (v2.0) = 5
```

After monitoring, suppose v2.0 is healthy. You update the weights:

| Stage   | v1.0 | v2.0 |
| ------- | ---- | ---- |
| Initial | 100% | 0%   |
| Canary  | 95%  | 5%   |
| Stage 2 | 75%  | 25%  |
| Stage 3 | 50%  | 50%  |
| Final   | 0%   | 100% |

You can change these weights manually or automate the deployment process.

## 6. Who Controls This Entire Process?

There are two approaches.

**Approach A – Manually manage ALB weights**

You:

- Deploy v2.0.
- Create its target group.
- Configure 95/5 weights.
- Monitor CloudWatch.
- Manually change weights or roll back.

Here, ALB handles traffic distribution, but you control the release progression.

**Approach B – AWS ECS managed Canary deployment**

If your application runs on Amazon ECS, you can use its managed canary deployment strategy:

1. ECS creates a new task set with v2.0.
2. ALB initially sends production traffic to v1.0.
3. ECS shifts the configured canary percentage to v2.0.
4. ECS waits during the canary evaluation period.
5. CloudWatch alarms and deployment validation determine whether to proceed or roll back.
6. If successful, ECS shifts the remaining traffic to v2.0.

AWS also supports linear traffic shifting and all-at-once deployments.

Official documentation: [Amazon ECS Canary Deployments](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/canary-deployment.html).

## 7. Three Important Things to Remember

**1. ALB does not automatically deploy your application.**

Your CI/CD pipeline or deployment service deploys v2.0. ALB only distributes traffic.

**2. Weighted routing is not automatic failover.**

If every target in the canary target group becomes unhealthy, ALB does not automatically redirect that group's weighted traffic to the baseline target group. You need deployment rollback or another explicit traffic-management mechanism.

**3. Both versions must be compatible with shared resources.**

For example, if both versions use the same PostgreSQL database, database schema changes should remain backward-compatible during the rollout.

## 8. Where Does This Fit into Your AWS Architecture?

```
Customers
    |
Cloudflare / AWS WAF
    |
AWS Application Load Balancer
    |
    |-- 95% --> Target Group A
    |              |
    |              |-- Node.js v1.0 (AZ-A)
    |              |-- Node.js v1.0 (AZ-B)
    |
    |-- 5% ---> Target Group B
                   |
                   |-- Node.js v2.0 (AZ-A)
                   |-- Node.js v2.0 (AZ-B)

Both versions
      |
Amazon RDS PostgreSQL
```

*Conceptual illustration: the ALB distributes application traffic, while the database remains a separate private service.*

**Suggested learning path:** Learn the manual weighted-target-group approach first. Once you understand target groups, listeners, weights and health checks, move to ECS managed Canary deployments. That will give you a strong understanding of how real enterprise applications perform controlled production releases.
