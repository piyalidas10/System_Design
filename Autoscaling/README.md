# Auto Scaling — how cloud infrastructure automatically increases or decreases the number of servers depending on application traffic

Imagine your app suddenly gets 10 times the traffic. A single server can't handle that much load, and the app crashes. Should you keep lots of servers running all the time? No, that wastes money. This is where autoscaling comes in.

The cloud continuously monitors CPU usage, compares it against rules, and increases or decreases the number of servers as needed. Here is how it works, step by step:

1. **Set the rule.** For example: if CPU goes above 70%, add two servers.
2. **Traffic spikes.** CPU climbs to 90%, which is above the 70% threshold.
3. **Scale out.** The rule triggers and two new servers start up.
4. **Load is shared.** The load balancer distributes traffic across all the servers, and CPU drops back to 45%.
5. **Traffic drops at night.** CPU falls to 20%.
6. **Scale in.** The extra servers are automatically removed.
7. **Stay within limits.** You set minimum and maximum server counts, so the bill stays under control. You get as many servers as the traffic needs, and you pay only for those.

<img src="./imgs/Autoscaling_ Servers That Adapt.png" />

---

# AWS Auto Scaling

**AWS Auto Scaling** — how cloud infrastructure automatically increases or decreases the number of servers depending on application traffic.

## AWS Auto Scaling components:
- Amazon CloudWatch – monitors CPU utilization and triggers alarms.
- AWS Auto Scaling – applies scaling policies.
- EC2 Launch Template – defines how new EC2 instances are launched.
- EC2 Auto Scaling Group (ASG) – manages instance capacity.
- Application Load Balancer (ALB) – distributes traffic across instances.
- Availability Zones – supports high availability.
- Minimum, Desired and Maximum Capacity – controls scaling limits.
- Scale-out and Scale-in – adds and removes EC2 instances automatically.
One important production detail: The complete AWS architecture should also show the VPC, public/private subnets, target groups, health checks and multiple Availability Zones.

<img src="./imgs/AWS Auto Scaling Workflow Infographic.png" />

Let's understand it using an Angular + Node.js banking application architecture.

## 1. What problem does Auto Scaling solve?

Imagine your banking application initially runs on just one Node.js server.

**Normal traffic**

- 100 users
- Node.js Server 1
- CPU 35%

One server handles normal application traffic.

Suddenly, traffic increases from 100 to 1,000 users. The single server becomes overloaded.

**Traffic spike**

- 1,000 users
- Node.js Server 1
- CPU 90%
- Overloaded!

You could keep 5 servers running all the time, but that would waste money when traffic is low.

**Solution: Auto Scaling.**

## 2. How AWS Auto Scaling works

AWS provides a service called Amazon EC2 Auto Scaling. It automatically adjusts the number of EC2 instances based on policies and metrics.

The process:

1. CloudWatch monitors server metrics such as CPU utilization.
2. Auto Scaling evaluates your scaling policies.
3. If CPU exceeds your configured threshold, AWS launches additional EC2 instances.
4. The Application Load Balancer distributes incoming traffic across healthy registered instances.
5. When demand decreases, Auto Scaling terminates unnecessary instances.

## 3. Scale Out vs Scale In

These are two important interview concepts.

### A. Scale Out (Adding servers)

Suppose your rule is: `If average CPU > 70%, add 2 EC2 instances.`

**Before scaling**

- CPU 90%
- EC2 1
- Add 2 servers

**After scaling**

- CPU 45% (illustrative)
- EC2 1
- EC2 2
- EC2 3

This is called **Scale Out (Horizontal Scaling)**. You add more servers.

### B. Scale In (Removing servers)

At night, traffic decreases. Suppose CPU utilization drops to 20%. AWS can automatically remove unnecessary instances.

**Before scaling in**

- CPU 20%
- EC2 1
- EC2 2
- EC2 3
- Remove 2 servers

**After scaling in**

- EC2 1

This is called **Scale In**. You remove unnecessary servers to reduce costs.

## 4. What are Minimum, Desired and Maximum capacity?

When configuring an AWS Auto Scaling Group (ASG), you define three important values. Suppose you configure:

| Setting          | Value | Meaning                        |
| ---------------- | ----- | ------------------------------ |
| Minimum capacity | 2     | Never go below 2 instances     |
| Desired capacity | 2     | Initially maintain 2 instances |
| Maximum capacity | 6     | Never exceed 6 instances       |

The Auto Scaling Group can maintain between 2 and 6 instances.

## 5. Complete AWS architecture

The request flow:

<img src="./imgs/AWS Banking Auto Scaling Architecture.png" />

1. **Route 53:** Resolves your custom domain, such as `banking.example.com`.
2. **AWS WAF:** Filters malicious web traffic.
3. **Application Load Balancer:** Distributes incoming requests.
4. **EC2 Auto Scaling Group:** Maintains and automatically adjusts the number of EC2 instances.
5. **Node.js:** Runs your banking backend.
6. **RDS PostgreSQL:** Stores customer, account and transaction data.
7. **CloudWatch:** Monitors metrics and sends alarms that can trigger scaling policies.

An important distinction:

- ALB distributes traffic.
- Auto Scaling adds or removes EC2 instances.
- CloudWatch monitors metrics and triggers alarms.

## 6. Test your understanding

**1. Your application CPU increases to 90%. Auto Scaling adds two EC2 instances. What is this called?**

- Scale In
- **Scale Out** (correct) — Scale Out means increasing the number of running instances.
- Vertical Scaling

**2. Traffic decreases at night, and AWS removes unnecessary EC2 instances. What is this called?**

- Scale Out
- **Scale In** (correct) — Scale In means reducing the number of running instances.
- Load Balancing

**3. Which AWS service distributes incoming requests across healthy EC2 instances?**

- Route 53
- CloudWatch
- **Application Load Balancer** (correct) — ALB distributes incoming application traffic across registered healthy targets.

**Interview takeaway:** AWS Auto Scaling automatically adjusts EC2 capacity based on demand, while the Application Load Balancer distributes traffic across the available healthy instances. This improves availability, performance and cost efficiency.
