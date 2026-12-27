# **AWS Cloud Architecture — Index**

This directory contains deep-dives, manual walkthroughs, and production best practices for AWS cloud infrastructure.

Each guide breaks down a core AWS service, architecture pattern, or deployment blueprint with real-world banking application examples.

- AWS VPC - provides an regional isolated network for your application. Every VPC lives inside a single AWS Region and can't directly span multiple Regions on its own.
- Public subnets - contain internet-facing infrastructure, such as the Application Load Balancer.
- Private subnets - contain your EC2 application servers.
- VPC peering - a networking connection between two Virtual Private Clouds (VPCs) that lets resources communicate privately using IPv4 or IPv6 addresses—without going over the public internet, adding a gateway, or deploying extra hardware.
- AWS Transit Gateway - connects VPC(virtual private cloud) and on-premises networks through a central hub. A managed, Regional cloud router that acts as a central hub to connect thousands of Amazon VPCs, AWS accounts, and on-premises networks in one place.
- Auto Scaling Group (ASG) - automatically adds or removes EC2 instances.
- Target Group - keeps track of the EC2 instances receiving traffic.
- Health Checks - identify unhealthy instances.
- NAT gateway - gives private-subnet resources outbound-only internet access so external networks can't initiate connections to them.
- Internet Gateway - gives public-subnet resources two-way (inbound and outbound) internet access
- Amazon S3 (Simple Storage Service) - a cloud object storage service from AWS.It is regional for data storage, with global-feeling characteristics
- CloudFront - a global AWS service, not a regional one. It caches and delivers static and dynamic content (like images, video, APIs, and web pages) through worldwide edge locations to cut latency and boost reliability.
- CloudFront Edge Location - Location from which CDN content is served to users
- Amazon CloudWatch – monitors CPU utilization and triggers alarms.
- AWS Auto Scaling – applies scaling policies.
- EC2 Launch Template – defines how new EC2 instances are launched.
- EC2 Auto Scaling Group (ASG) – manages instance capacity.
- Application Load Balancer (ALB) – distributes traffic across instances.
- AWS Region - Geographical area, e.g. Mumbai, Frankfurt, Virginia (Region → Availability Zones → Data centers (physical buildings/racks))
- Availability Zone (AZ) - Isolated data-centre location within an AWS Region
- Fault tolerance - If one zone hits a power issue, hardware failure, or local outage, workloads in other zones keep running.
- Minimum, Desired and Maximum Capacity – controls scaling limits.
- Scale-out and Scale-in – adds and removes EC2 instances automatically.


---

## **AWS Architecture Guides**

| #  | Topic                    | Focus & Best Practices                                              | Guide |
| -- | ------------------------ | ------------------------------------------------------------------- | ----- |
| 01 | **AWS VPC Networking**   | Subnets, Route Tables, IGW, NAT Gateways, and Security Groups       | [aws-vpc-networking-guide.md](./aws-vpc-networking-guide.md) |

---

## **Key Architecture Patterns**

### **Public vs. Private Subnets**
To protect data integrity, keep high-risk components (like databases and API servers) inside private subnets with no direct route to an Internet Gateway. Use an Application Load Balancer in a public subnet for secure entry.

### **Granular Firewalls**
Enforce Security Group limits by referencing the Security Group IDs of source resources (e.g., NGINX EC2 Security Group) instead of permitting broad CIDR ingress (like `0.0.0.0/0`).

---

## **Banking Application: Complete AWS Architecture, Step by Step**

This walkthrough builds the complete architecture step by step. It covers how traffic flows, how AWS distributes requests, and how Auto Scaling works behind the scenes.

**Example application**

- Angular frontend
- Node.js backend
- PostgreSQL database
- AWS EC2 for application servers
- AWS Auto Scaling for automatic capacity management

### **1. Complete AWS architecture (Mermaid diagram)**

```mermaid
flowchart TB
    Users["Customers / Internet Users"]
    R53["Amazon Route 53<br/>Custom DNS"]
    WAF["AWS WAF<br/>Filters malicious requests"]
    IGW["Internet Gateway"]

    subgraph VPC["AWS VPC - 10.0.0.0/16"]
        subgraph AZA["Availability Zone A"]
            subgraph PubA["Public Subnet A - 10.0.1.0/24"]
                ALBA["Application Load Balancer<br/>Node in AZ-A"]
                NATA["NAT Gateway A"]
            end
            subgraph PrivA["Private Subnet A - 10.0.11.0/24"]
                EC2A["EC2 Instance A<br/>Node.js Backend"]
            end
        end

        subgraph AZB["Availability Zone B"]
            subgraph PubB["Public Subnet B - 10.0.2.0/24"]
                ALBB["Application Load Balancer<br/>Node in AZ-B"]
                NATB["NAT Gateway B"]
            end
            subgraph PrivB["Private Subnet B - 10.0.12.0/24"]
                EC2B["EC2 Instance B<br/>Node.js Backend"]
            end
        end

        TG["ALB Target Group<br/>Registered EC2 Instances<br/>HTTP Health Checks"]
        ASG["EC2 Auto Scaling Group<br/>Min: 2 | Desired: 2 | Max: 6"]
        LT["EC2 Launch Template<br/>AMI, Instance Type, Security Groups"]

        subgraph DB["Private Database Subnets"]
            RDSP["Amazon RDS PostgreSQL<br/>Primary - AZ-A"]
            RDSS["Amazon RDS PostgreSQL<br/>Standby - AZ-B"]
        end
    end

    CW["Amazon CloudWatch<br/>CPU, Network, Metrics and Alarms"]
    POL["Auto Scaling Policy<br/>Scale Out / Scale In"]

    Users --> R53 --> WAF --> IGW
    IGW --> ALBA
    IGW --> ALBB
    ALBA --> TG
    ALBB --> TG
    TG --> EC2A
    TG --> EC2B
    LT --> ASG
    ASG --> EC2A
    ASG --> EC2B
    EC2A --> RDSP
    EC2B --> RDSP
    RDSP <-->|Synchronous replication| RDSS
    EC2A -->|Outbound internet via NAT| NATA
    EC2B -->|Outbound internet via NAT| NATB
    EC2A -.-> CW
    EC2B -.-> CW
    CW --> POL --> ASG
```

> Conceptual architecture. The ALB is one logical load balancer with nodes across Availability Zones, not two independently managed load balancers.

### **2. Understand each AWS component**

#### **A. VPC – Virtual Private Cloud**

Think of a VPC as your own isolated network inside AWS.

For example: `10.0.0.0/16`

Within this network, you create:

- Public subnets
- Private subnets
- Route tables
- Internet Gateway
- NAT Gateways
- Security groups

Your application infrastructure lives inside this VPC.

**Important:** EC2 instances do not need public IP addresses. Production backend servers are commonly placed in private subnets.

#### **B. Availability Zones (AZs)**

An Availability Zone is an isolated location within an AWS Region, consisting of one or more data centers.

For example, **AWS Region – ap-south-1 (Mumbai)**:

| Availability Zone A | Availability Zone B |
| ------------------- | ------------------- |
| Public Subnet A     | Public Subnet B     |
| Private Subnet A    | Private Subnet B    |
| EC2 Instance A      | EC2 Instance B      |
| RDS Primary         | RDS Standby         |

These are two independent Availability Zones within one AWS Region.

Why do we need multiple AZs? Imagine AZ-A becomes unavailable:

- EC2 Instance A becomes unavailable.
- ALB stops routing traffic to unhealthy targets.
- EC2 Instance B continues handling requests.
- Auto Scaling can launch replacement capacity in a healthy AZ, subject to available capacity and configuration.

This is called **High Availability (HA)**.

#### **C. Public Subnet vs Private Subnet**

This is one of the most important AWS networking concepts.

| Public subnet                 | Private subnet                          |
| ----------------------------- | --------------------------------------- |
| Contains internet-facing ALB  | Contains backend EC2                    |
| Has route to Internet Gateway | No direct Internet Gateway route        |
| Can host NAT Gateway          | Can use NAT Gateway for outbound access |
| Public-facing infrastructure  | Internal application infrastructure     |

Example routing:

**Public subnet route table**

```plaintext
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         Internet Gateway
```

**Private subnet route table**

```plaintext
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         NAT Gateway
```

The private subnet's default route through NAT is optional. If your application does not need internet access, you can avoid it and use VPC endpoints for supported AWS services.

#### **D. Application Load Balancer (ALB)**

**AWS Application Load Balancer** works at Layer 7 (HTTP/HTTPS).

ALB receives incoming HTTP/HTTPS requests and distributes them across healthy EC2 instances.

```plaintext
Customer Request
       |
       v
Application Load Balancer
       |
       +-------------------+
       |                   |
       v                   v
    EC2-A                EC2-B
   Node.js              Node.js
```

ALB can distribute requests using its target group's routing configuration.

It also supports:

- HTTPS listeners
- SSL/TLS certificates through ACM
- Path-based routing
- Host-based routing
- Target health checks
- Multiple target groups

#### **E. Target Group**

A **Target Group** maintains the registered backend targets to which ALB forwards requests.

Think of the target group as a list of backend servers.

```plaintext
Target Group: banking-backend

Registered targets:
-------------------
EC2-A : 10.0.11.10
EC2-B : 10.0.12.10
EC2-C : 10.0.11.20

Health checks:
-------------------
Protocol: HTTP
Path: /health
Port: Traffic port
```

When your Auto Scaling Group launches another EC2 instance, it automatically registers that instance with the associated target group.

When an instance is terminated, it is deregistered.

#### **F. Health Checks**

Health checks ensure that ALB sends requests only to healthy backend instances.

```plaintext
EC2-A  -> Healthy
EC2-B  -> Unhealthy
EC2-C  -> Healthy
```

ALB will route traffic to EC2-A and EC2-C, not EC2-B.

Example health endpoint:

```javascript
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'UP'
  });
});
```

You should understand two related health-check mechanisms:

| Health check            | Responsibility                                    |
| ----------------------- | ------------------------------------------------- |
| ALB target health check | Determines whether a target receives traffic      |
| ASG EC2 health check    | Determines whether an instance should be replaced |

You can enable Elastic Load Balancing health checks for your ASG so that an instance marked unhealthy by the load balancer can be replaced automatically.

#### **G. EC2 Auto Scaling Group (ASG)**

**Amazon EC2 Auto Scaling** automatically maintains the desired number of EC2 instances.

Suppose you configure:

| Setting          | Value |
| ---------------- | ----- |
| Minimum capacity | 2     |
| Desired capacity | 2     |
| Maximum capacity | 6     |

This means:

- AWS must maintain at least 2 instances.
- Initially, AWS tries to maintain 2 instances.
- During high traffic, it can increase capacity up to 6.
- When traffic decreases, it can scale back down to 2.

The ASG uses a Launch Template to know how to create instances.

#### **H. Launch Template**

A Launch Template contains the configuration needed to launch EC2 instances.

```plaintext
Launch Template: banking-api-template

AMI: Amazon Linux
Instance Type: t3.medium
Security Group: banking-backend-sg
Key Pair: banking-key
IAM Instance Profile: banking-ec2-role
User Data: Install and start Node.js API
```

When ASG needs another instance, it uses this template. You don't manually create every EC2 server.

#### **I. Amazon CloudWatch**

**Amazon CloudWatch** monitors application and infrastructure metrics.

Example scaling rule:

```plaintext
Metric: Average CPU Utilization

IF CPU > 70%
THEN Scale Out

IF CPU < 30%
THEN Scale In
```

You can implement this with CloudWatch alarms and ASG scaling policies.

Other metrics include:

- CPU utilization
- Network traffic
- ALB request count per target
- Custom application metrics

For production, target tracking policies are often useful because AWS automatically adjusts capacity to maintain a chosen metric target.

### **3. Real-life example: what happens when traffic increases 10 times?**

Let's walk through the complete lifecycle.

```mermaid
flowchart TD
    A["Normal Traffic<br/>2 EC2 instances<br/>CPU: 35%"] --> B["Traffic increases 10x"]
    B --> C["CloudWatch monitors metrics"]
    C --> D{"Scaling policy<br/>threshold exceeded?"}
    D -->|No| C
    D -->|Yes| E["ASG launches 2 new EC2 instances<br/>using Launch Template"]
    E --> F["New instances pass health checks"]
    F --> G["Instances register with Target Group"]
    G --> H["ALB distributes traffic<br/>across healthy instances"]
    H --> I["4 EC2 instances<br/>CPU load reduced"]
    I --> J["Traffic decreases"]
    J --> K["Scale-in policy triggers"]
    K --> L["ASG deregisters and terminates<br/>unneeded EC2 instances"]
    L --> M["Back to 2 EC2 instances"]
```

The sequence:

1. Customers start sending more requests.
2. CloudWatch observes increased CPU utilization.
3. The scaling policy triggers.
4. ASG launches additional EC2 instances.
5. New instances start the Node.js application.
6. ALB health checks verify the new instances.
7. Healthy instances become available in the target group.
8. ALB starts routing requests to them.
9. When traffic decreases, ASG scales in and removes unnecessary instances.

**Important:** Scaling is not instantaneous. EC2 startup, application initialization and health checks take time. Scaling policies and capacity planning should account for this delay.

### **4. Security Groups – who can communicate with whom?**

Security Groups act like virtual firewalls.

For our banking application:

| Security Group | Allow inbound traffic from     |
| -------------- | ------------------------------ |
| ALB-SG         | Internet on HTTPS 443          |
| EC2-SG         | ALB-SG on Node.js port 3000    |
| RDS-SG         | EC2-SG on PostgreSQL port 5432 |

The communication looks like this:

```plaintext
Internet
   |
   | HTTPS 443
   v
ALB Security Group
   |
   | HTTP 3000
   v
EC2 Security Group
   |
   | PostgreSQL 5432
   v
RDS Security Group
```

This is a secure design because customers cannot directly access your private EC2 instances or database.

### **5. What happens to PostgreSQL?**

In our example, we use Amazon RDS PostgreSQL with Multi-AZ deployment.

- Primary database runs in AZ-A.
- Standby database runs in AZ-B.
- AWS maintains replication between them.
- If the primary database becomes unavailable, RDS can perform automatic failover.

Note: A Multi-AZ standby is primarily for availability, not for distributing read queries. Read scaling requires a different approach, such as RDS Read Replicas.

### **6. Which AWS service does what?**

| AWS service               | Main responsibility                           |
| ------------------------- | --------------------------------------------- |
| Route 53                  | DNS resolution                                |
| AWS WAF                   | Web traffic protection                        |
| VPC                       | Isolated network                              |
| Internet Gateway          | Internet connectivity for public subnets      |
| NAT Gateway               | Outbound internet access from private subnets |
| Public Subnet             | Hosts internet-facing resources               |
| Private Subnet            | Hosts backend resources                       |
| Application Load Balancer | Distributes HTTP/HTTPS requests               |
| Target Group              | Manages registered backend targets            |
| Health Checks             | Detect unhealthy instances                    |
| EC2                       | Runs Node.js application                      |
| Launch Template           | Defines EC2 configuration                     |
| Auto Scaling Group        | Maintains EC2 capacity                        |
| CloudWatch                | Monitors metrics and alarms                   |
| RDS Multi-AZ              | Database availability                         |

### **7. Final architecture: remember this request flow**

**Incoming request**

1. **Route 53:** Resolves `banking.example.com`.
2. **AWS WAF:** Filters malicious web requests.
3. **Internet Gateway:** Provides internet connectivity to the VPC's public subnets.
4. **Application Load Balancer:** Receives HTTPS requests and selects a healthy target.
5. **Target Group:** Identifies registered, healthy EC2 targets.
6. **EC2 in private subnets:** Runs your Node.js backend.
7. **RDS PostgreSQL:** Stores customer and transaction data.

**Automatic scaling control loop**

`CloudWatch → Scaling Policy → Auto Scaling Group → EC2 instances`

Monitors load, adjusts capacity, and keeps the application running within configured limits.

### **8. Interview questions to check your understanding**

**1. Where should production Node.js EC2 instances normally run?**

- Public subnet
- **Private subnet** (correct) — Private subnets protect backend instances from direct internet access.
- Internet Gateway

**2. Who automatically launches new EC2 instances?**

- Route 53
- Application Load Balancer
- **Auto Scaling Group** (correct) — The Auto Scaling Group launches instances using its Launch Template.

**3. What does the Target Group maintain?**

- **Registered backend targets** (correct) — It tracks the targets to which ALB forwards requests.
- DNS records
- Database backups

**4. What happens when an ALB health check fails?**

- ALB sends more requests to it
- **ALB stops routing traffic to it** (correct) — ALB marks the target unhealthy. If ASG ELB health checks are enabled, ASG can replace the instance.
- Route 53 deletes the VPC

**5. What is the purpose of multiple Availability Zones?**

- Faster DNS resolution
- **High availability** (correct) — Multiple AZs help your application remain available if one AZ has a failure.
- Increasing database storage

**Recommended learning order:** First become comfortable with VPC → Subnets → Route Tables → Internet Gateway → NAT Gateway. Then learn ALB → Target Groups → Health Checks → EC2 Auto Scaling. These concepts fit together as one production architecture.
