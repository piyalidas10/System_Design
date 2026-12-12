# **Production Deployment Architecture – Enterprise Applications**

Below is a production deployment diagram for your **Enterprise AI Data Assistant / Banking Application**, using AWS VPC, Public Subnet, Private Subnet, Docker Containers and Docker Private Network.

We use a text-based architecture diagram to represent the cloud and container topology clearly.

---

# **1. Complete production architecture**

```
                             [ INTERNET ]
                                  |
                                  | Bank Employees / Authorized Users
                                  v HTTPS (Port 443)
                      ┌───────────────────────┐
                      │    AWS WAF RULES      │ (Blocks Malicious Web Requests)
                      └───────────┬───────────┘
                                  |
                                  v
                      ┌───────────────────────┐
                      │    Application LB     │ (HTTPS Termination & Routing)
                      └───────────┬───────────┘
                                  | VPC Routing & Security Groups
                                  v
┌─────────────────────────────────────────────────────────────────────────────┐
│ AWS VPC (10.0.0.0/16)                                                       │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ PUBLIC SUBNET (10.0.1.0/24)                                           │  │
│  │                                                                       │  │
│  │   ┌────────────────────────────────┐                                  │  │
│  │   │ EC2 / NGINX REVERSE PROXY      │ (Private IP: 10.0.1.10)          │  │
│  │   └───────────────┬────────────────┘                                  │  │
│  └───────────────────┼───────────────────────────────────────────────────┘  │
│                      │ Private VPC Communication                           │
│                      v                                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ PRIVATE SUBNET (10.0.2.0/24)                                          │  │
│  │                                                                       │  │
│  │   ┌───────────────────────────────────────────────────────────────┐   │  │
│  │   │ Application Server (EC2 - 10.0.2.10)                          │   │  │
│  │   │                                                               │   │  │
│  │   │   ┌───────────────────────────────────────────────────────┐   │  │
│  │   │   │ Docker Private Network (app-network)                  │   │  │
│  │   │   │                                                       │   │  │
│  │   │   │  ┌──────────────────┐           ┌──────────────────┐  │   │  │
│  │   │   │  │ Angular Frontend │ <-------> │  Node.js Backend │  │   │  │
│  │   │   │  │ Container :4200  │           │  Container :3000 │  │   │  │
│  │   │   │  └──────────────────┘           └────────┬─────────┘  │   │  │
│  │   │   │                                          |            │   │  │
│  │   │   │                                          v            │   │  │
│  │   │   │                                 ┌──────────────────┐  │   │  │
│  │   │   │                                 │   Ollama / Phi-3 │  │   │  │
│  │   │   │                                 │  Container:11434 │  │   │  │
│  │   │   │                                 └──────────────────┘  │   │  │
│  │   │   └───────────────────────────────────────────────────────┘   │  │
│  │   └───────────────────────┬───────────────────────────────────────┘   │  │
│  └───────────────────────────┼───────────────────────────────────────────┘  │
│                              │ Database Access (Backend Only)               │
│                              v                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ PRIVATE SUBNET (10.0.3.0/24)                                          │  │
│  │                                                                       │  │
│  │   ┌────────────────────────────────┐                                  │  │
│  │   │ Database Server / Amazon RDS   │ (PostgreSQL Port 5432)           │  │
│  │   │ Private IP / DNS               │ (No Public Access)               │  │
│  │   └────────────────────────────────┘                                  │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### **Additional AWS services**
- **IAM** – Enforces granular permissions for AWS resources.
- **Secrets Manager** – Securely stores and rotates database credentials.
- **CloudWatch** – Centralizes application logs and performance monitoring.
- **NAT Gateway** – Provides controlled outbound-only internet access (e.g., for updates), if needed.

---

# **2. Understand the two different private networks**

This is the most important concept in this architecture. You have two distinct networking levels:

### **Level 1: AWS VPC networking**
*Cloud / Infrastructure level*

```
AWS VPC
  |
  +-- Public Subnet
  |     |
  |     +-- NGINX EC2
  |
  +-- Private Subnet
        |
        +-- Application EC2
        |
        +-- Database RDS
```
**Controls communication between AWS resources.**

---

### **Level 2: Docker Private Networking**
*Container level*

```
Application EC2
    |
    +-- Docker Network
          |
          +-- Angular
          +-- Node.js
          +-- Ollama
```
**Controls communication between Docker containers on the application server.**

---

### **VPC vs. Docker: The Office Analogy**

| Concept | Description | Analogy |
| ------- | ----------- | ------- |
| **AWS VPC** | Your entire cloud environment | Your entire office campus |
| **Subnet** | Subdivisions within the VPC (Public/Private) | Different buildings inside the campus |
| **Security Group** | Stateful firewall filters attached to resources | Security clearance at each building's door |
| **Docker Private Network** | Internal bridge network connecting containers | Internal network inside a specific building |
| **Container** | Independent sandboxed application runtimes | Individual departments inside that building |

They work together hand-in-hand, but they are not the same thing.

---

# **3. How does a request travel?**

Suppose a bank employee asks:
> *"Show me the top 10 Kolkata customers with account balances above ₹50,000."*

Here is the step-by-step request flow:

```
 1. Browser (User Inputs Query)
      |
 2. AWS WAF (Validates HTTP request and blocks malicious patterns)
      |
 3. Application Load Balancer (Terminates SSL, routes traffic into the VPC)
      |
 4. NGINX (Acts as public entry point/reverse proxy)
      |
 5. AWS VPC / Private Subnet (Traffic moves securely over private cloud IPs)
      |
 6. Docker Private Network (Internal container bridge network routes to backend)
      |
 7. Node.js Backend (Processes API call)
      |
 8. Authentication + Authorization (Validates JWT tokens & RBAC roles)
      |
 9. Ollama Generates SQL (AI model translates text prompt to safe SQL)
      |
10. SQL Validation / Policy Checks (Ensures query conforms to read-only constraints)
      |
11. PostgreSQL (Restricted DB User executes query via secure private VPC IP)
      |
12. Query Results (Retrieved and returned to backend)
      |
13. Angular Dashboard (Displays data formatted in a secure table)
```

The database never needs to be exposed to the internet.

---

# **4. Important production configuration**

Here is an example of the network access rules you would configure.

| Source            | Destination      | Port                   | Allowed?                       |
| ----------------- | ---------------- | ---------------------- | ------------------------------ |
| Internet          | ALB              | 443                    | **Yes**                        |
| Internet          | PostgreSQL       | 5432                   | **No**                         |
| ALB               | NGINX            | 80                     | **Yes**, if using NGINX behind ALB |
| NGINX             | Application EC2  | Application entry port | **Yes**                        |
| Backend container | PostgreSQL       | 5432                   | **Yes**                        |
| Internet          | Node.js directly | 3000                   | **No**                         |
| Internet          | Ollama directly  | 11434                  | **No**                         |

> **Note:** The exact rules depend on whether NGINX and the application run on separate servers or on the same server.

---

# **5. One important architectural improvement**

For your 16 GB RAM local learning project, I would not immediately deploy separate EC2 instances for Angular, Node.js and Ollama.

A sensible initial cloud learning deployment is:
1. **One public-facing Application Load Balancer** (ALB).
2. **One private EC2 application server** running Docker Compose (containing NGINX, Angular, Node.js, and Ollama).
3. **One private RDS PostgreSQL instance** (database).
4. **Docker private network** connecting the application containers inside the EC2.
5. **AWS WAF** in front of the ALB.

For a real banking production system, you would also consider high availability across multiple Availability Zones, private application subnets, autoscaling, managed secrets, monitoring, backups and disaster recovery.

> **One final distinction:** In the example above, the Docker network connects Angular, Node.js and Ollama on the application EC2. PostgreSQL is on a separate RDS service, so Node.js reaches it through the AWS VPC network, not through the Docker network.
>
> That distinction is essential to understanding real-world cloud architecture.
