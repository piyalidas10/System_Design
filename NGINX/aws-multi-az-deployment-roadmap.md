# Enterprise Multi-AZ Application on AWS: Practical Roadmap

Build an enterprise-style Multi-AZ application on AWS from scratch, as a practical project rather than a theoretical architecture.

**Technologies**

- Angular
- Node.js + Express
- PostgreSQL
- Docker
- NGINX
- AWS ECS + ECR
- AWS ALB
- Amazon RDS
- Route 53 + ACM

## Deployment journey

| Phase | Title                             | What you do                                                              |
| ----- | --------------------------------- | ------------------------------------------------------------------------ |
| 1     | Create AWS networking (VPC)       | Two AZs, six subnets, Internet Gateway, route tables and NAT (start here) |
| 2     | Configure security                | Security Groups, IAM roles and network access                            |
| 3     | Containerize the application      | Angular + NGINX Docker image and Node.js Docker image                    |
| 4     | Push images to Amazon ECR         | Build and push Docker images                                             |
| 5     | Deploy using ECS                  | ECS Cluster, Task Definitions and Services across two AZs                |
| 6     | Configure Application Load Balancer | Target Groups, Listeners, Health Checks and Routing Rules              |
| 7     | Deploy PostgreSQL                 | RDS PostgreSQL Multi-AZ, database connectivity and failover              |
| 8     | Configure domain and HTTPS        | Route 53, ACM and HTTPS                                                  |
| 9     | Monitoring and failure testing    | CloudWatch, ECS Auto Scaling and Availability Zone failure simulation    |

---

# Phase 1: Create AWS VPC

## Step 1. Understand the network architecture

Create one VPC containing six subnets across two Availability Zones.

| Availability Zone A  | Availability Zone B  |
| -------------------- | -------------------- |
| Public Subnet A      | Public Subnet B      |
| Private App Subnet A | Private App Subnet B |
| Private DB Subnet A  | Private DB Subnet B  |

```
                        enterprise-vpc (10.0.0.0/16)
        ┌───────────────────────────┬───────────────────────────┐
        │      Availability Zone A  │      Availability Zone B  │
        ├───────────────────────────┼───────────────────────────┤
        │ Public-A   10.0.1.0/24    │ Public-B   10.0.2.0/24    │  ALB, NAT
        │ App-A      10.0.11.0/24   │ App-B      10.0.12.0/24   │  ECS containers
        │ DB-A       10.0.21.0/24   │ DB-B       10.0.22.0/24   │  RDS PostgreSQL
        └───────────────────────────┴───────────────────────────┘
```

Why six subnets?

| Subnet            | Purpose               |
| ----------------- | --------------------- |
| Public A + B      | ALB and NAT gateways  |
| Private App A + B | ECS Docker containers |
| Private DB A + B  | RDS PostgreSQL        |

> **Remember:** Public and private subnets are defined by their routing, not simply by their names.

## Step 2. Define the VPC configuration

| Property         | Value               |
| ---------------- | ------------------- |
| VPC name         | enterprise-vpc      |
| IPv4 CIDR        | 10.0.0.0/16         |
| Region           | ap-south-1 (Mumbai) |
| AZs              | 2                   |
| Subnets          | 6                   |
| Internet Gateway | 1                   |
| NAT Gateway      | 2 (production HA)   |

Subnet IP allocation:

| Subnet   | CIDR         |
| -------- | ------------ |
| Public-A | 10.0.1.0/24  |
| Public-B | 10.0.2.0/24  |
| App-A    | 10.0.11.0/24 |
| App-B    | 10.0.12.0/24 |
| DB-A     | 10.0.21.0/24 |
| DB-B     | 10.0.22.0/24 |

## Step 3. Understand the route tables

Create four route-table configurations:

| Route table      | Associated subnets | Default route                  |
| ---------------- | ------------------ | ------------------------------ |
| Public RT        | Public A + B       | `0.0.0.0/0 → Internet Gateway` |
| Private App RT-A | App A              | `0.0.0.0/0 → NAT Gateway A`    |
| Private App RT-B | App B              | `0.0.0.0/0 → NAT Gateway B`    |
| Private DB RT    | DB A + B           | No internet default route      |

AWS allows multiple route tables inside one VPC. Each subnet is associated with one route table at a time.

## Step 4. Create the VPC using the AWS Console

1. Log in to the [AWS VPC Console](https://console.aws.amazon.com/vpc/).
2. Select region **Asia Pacific (Mumbai) – ap-south-1**.
3. Select **Your VPCs → Create VPC**.
4. Choose **VPC and more**.
5. Enter the following configuration:

   | Setting         | Value          |
   | --------------- | -------------- |
   | Name            | enterprise-vpc |
   | IPv4 CIDR       | 10.0.0.0/16    |
   | Number of AZs   | 2              |
   | Public subnets  | 2              |
   | Private subnets | 4              |
   | NAT gateways    | 1 per AZ       |
   | VPC endpoints   | None initially |

6. Review the generated subnet CIDRs and create the VPC.

The wizard can create the VPC, subnets, Internet Gateway, NAT gateways and route tables for you.

> **Cost warning:** Two NAT Gateways incur hourly and data-processing charges. For a learning environment, you can use one NAT Gateway initially, but this introduces a single-AZ dependency for outbound connectivity. Delete resources when finished to avoid ongoing charges.

## Step 5. Verify your VPC

Check these AWS Console sections:

- Your VPCs
- Subnets
- Internet Gateways
- NAT Gateways
- Route Tables

**VPC verification checklist**

- [ ] VPC `enterprise-vpc` created
- [ ] Two public subnets created
- [ ] Two private application subnets created
- [ ] Two private database subnets created
- [ ] Internet Gateway attached
- [ ] Route tables associated correctly

---

# What we will build in Phase 2

Before deploying Docker containers, establish security boundaries.

**Security Group architecture**

| Security Group             | Inbound rule                                         |
| -------------------------- | ---------------------------------------------------- |
| ALB Security Group         | HTTPS 443 from Internet                              |
| Application Security Group | Application traffic only from the ALB security group |
| Database Security Group    | PostgreSQL 5432 only from the backend security group |

```
Internet --443--> [ALB SG] --app port--> [App SG] --5432--> [DB SG]
```

## Architectural decision for this project

Use NGINX inside the Angular Docker image to serve Angular static files and handle SPA fallback. The ALB routes `/api/*` directly to Node.js containers and all other paths to the Angular/NGINX containers. This avoids unnecessary proxy layers.

```
Users --> Route 53 --> ALB (HTTPS, ACM)
                        |
                        ├── /api/*  --> Node.js containers (ECS)  --> RDS PostgreSQL
                        └── /*      --> Angular + NGINX containers (ECS)
```

Once the VPC is ready, proceed to security groups and IAM, then Docker images and ECS deployment.

## Your first task

Create `enterprise-vpc` with the six subnets. Afterwards, share a screenshot of the VPC resource configuration to verify it before moving to Phase 2.
