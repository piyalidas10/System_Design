# **Production Security Layers — Enterprise Applications**

Yes! **Your understanding is correct.** These are some of the most important security layers used in real-world production applications, especially banking, healthcare, e-commerce, and enterprise applications.

However, as a fresher, I want you to understand one important thing:

**These technologies do not perform the same job. Each one protects a different layer of the application.**

Let's understand them step by step using your Enterprise AI Data Assistant / Banking application as a real-world example.

---

# **1. First, understand the complete production architecture**

Imagine you are building a banking application.

A bank customer or help-desk executive opens the application using a browser.

The application has:
- Angular frontend
- Node.js backend
- PostgreSQL database
- Ollama LLM service

In production, we don't expose every service directly to the internet.

Here is a simplified production architecture:

![DMZ and MZ — Security Concepts](./imgs/security_concepts.jpg)

*[DMZ and MZ — The Security Concepts You’re Already Using in the Cloud (Without Knowing It) | by Vansh Uppal | Medium](https://medium.com/%40vansh7uppal/dmz-and-mz-the-security-concepts-youre-already-using-in-the-cloud-without-knowing-it-fe0042668c63?utm_source=chatgpt.com)*

The request travels through multiple security layers before reaching your application and database.

---

# **2. Understand each security layer**

## **Layer 1: WAF (Web Application Firewall)**

![How Hackers Walk Right Through WAFs](https://images.openai.com/static-rsc-4/L6AY_IiNBufXhBheG4ovCrV-g-ellA0tkqyKOdT7W0TWz940Aut2XJRLWVPPj_idjOQiaHgGXCE90ZOcROXdYmHgnynQbN4a8NIqQDb6UlnooVo03sC9KOobkYmJEnN2c5Yzh12uebR65WhAooTMix5MSbRt-RkfW2WM-TH3A5E?purpose=inline)

*[How Hackers Walk Right Through WAFs | by Redfox Security | Medium](https://medium.com/@redfox_security)*

**Purpose: Protect your application from malicious HTTP/HTTPS requests.**

WAF stands for Web Application Firewall.

Imagine somebody tries to access your banking application.

A malicious user might send:
- SQL injection attacks.
- Cross-site scripting (XSS).
- Malicious HTTP requests.
- Automated bot traffic.

WAF examines incoming web requests and blocks requests matching its security rules.

**Real-world example:**
```
User Browser
     |
     v
    WAF
     |
     |-- Normal request --> Allow
     |
     |-- Malicious request --> Block
```

Examples:
- AWS WAF
- Azure Web Application Firewall

Think of WAF as a security guard checking visitors before they enter a building.

> **Important:** WAF is not a replacement for backend input validation or authorization.

---

## **Layer 2: NGINX as Reverse Proxy**

![NGINX as Reverse Proxy](./imgs/NGINX%20as%20Reverse%20Proxy.png)

*[Forward vs Reverse Proxy: Frank Edomaruse | Medium](https://medium.com/%40frankedomaruse)*

**Purpose: Receive incoming requests and route them to the correct application service.**

Suppose your banking application has:

| Service          | Internal port |
| ---------------- | ------------- |
| Angular frontend | 4200          |
| Node.js backend  | 3000          |
| PostgreSQL       | 5432          |
| Ollama           | 11434         |

You don't want users to access all these ports directly.

Instead, expose NGINX as the entry point.

```
Browser
   |
   v
NGINX (Port 80/443)
   |
   |--- /       --> Angular (4200)
   |
   |--- /api/   --> Node.js (3000)
```

For example:
```
https://bank.example.com/
https://bank.example.com/api/accounts
```

Both requests enter through NGINX. NGINX forwards them to the appropriate internal service.

**Real-world analogy:** NGINX is the receptionist who directs visitors to the correct department.

> **Important:** NGINX is a reverse proxy, not automatically a complete security solution. It can also provide TLS termination, rate limiting and other protections when configured.

---

## **Layer 3: Docker Private Network**

![Docker Private Network](./imgs/Docker%20Private%20Network.png)

*[5.3. Container Network Model · Orchestration de conteneurs](https://images.openai.com)*

**Purpose: Allow containers to communicate internally without exposing every service to the host or internet.**

You already use Docker Compose in your Text-to-SQL project.

Consider this setup:
```yaml
services:
  nginx:
    ports:
      - "80:80"
    networks:
      - app-network

  frontend:
    networks:
      - app-network

  backend:
    networks:
      - app-network

  postgres:
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

All four containers communicate through the Docker network.

For example:
```
NGINX
  |
  +----> frontend:4200
  |
  +----> backend:3000
                |
                +----> postgres:5432
```

Notice something important:
- NGINX exposes port 80 to the host.
- Frontend, backend and PostgreSQL communicate internally.
- PostgreSQL doesn't need a publicly exposed port.

For example, avoid this in production:
```yaml
postgres:
  ports:
    - "5432:5432"
```

Instead, allow the backend to communicate with PostgreSQL using the Docker service name:
```env
DB_HOST=postgres
DB_PORT=5432
```

**Real-world analogy:** Think of Docker's private network as an internal office communication network. Employees can communicate with each other without making every department accessible to outsiders.

> **One important distinction:** Docker private networks provide container-level network isolation. They are not a replacement for AWS/Azure network security.

---

## **Layer 4: Firewall / Security Groups**

![The New Reality of Modern Infrastructure](https://images.openai.com/static-rsc-4/CI5Mu3e_7vT-jKr6G-tlPl7vYAcAaj_6x4zuWmSC6AekWgMtnR7p1X3F3nkbl619L0ZPlDkg6-Bh-YZKK3vkHzbsaoUNQltmGloMnqLHqAazvD9x1t9rUxXOQMhObTt8HLmc1F7jA9sgclmxzSl5zzzRZ-ru40wGEHEloheaybg?purpose=inline)

**Purpose: Control which network connections are allowed or blocked.**

Imagine your application is deployed on AWS.

You have these servers:

| Server     | Port |
| ---------- | ---- |
| NGINX      | 443  |
| Node.js    | 3000 |
| PostgreSQL | 5432 |

Should everybody be allowed to access all three ports?

Absolutely not. You configure AWS Security Groups to control traffic.

Example:

| Security Group | Allow incoming traffic from |
| -------------- | --------------------------- |
| NGINX SG       | Internet on HTTPS 443       |
| Backend SG     | NGINX SG on 3000            |
| Database SG    | Backend SG on 5432          |

Visualize it:
```
Internet
   |
   | HTTPS 443
   v
NGINX Security Group
   |
   | Port 3000
   v
Backend Security Group
   |
   | Port 5432
   v
Database Security Group
```

For example, a user on the internet cannot directly connect to PostgreSQL because the database Security Group does not allow that connection.

**Real-world analogy:** Security Groups are like access permissions at different doors inside an office. A person allowed into the reception area is not automatically allowed into the server room.

> **Other important distinctions:**
> - AWS Security Groups: stateful virtual firewalls attached to resources/network interfaces.
> - Azure Network Security Groups (NSGs): stateful network traffic filtering rules.
> - Network ACLs (NACLs) in AWS: stateless subnet-level filtering.

---

## **Layer 5: AWS/Azure Private Subnet**

![AWS or Azure Private Subnet](./imgs/AWS%20or%20Azure%20Private%20Subnet.jpg)

*[AWS Networking Basics | by Arsalan Anwer | Medium](https://medium.com/%40arsalananwer)*

**Purpose: Keep backend services and databases away from direct public internet access.**

This is a very important production concept.

In AWS, you create a VPC (Virtual Private Cloud). Inside the VPC, you create subnets. There are generally two important subnet categories:

### **A. Public Subnet**
Resources that need to be reachable from the internet, such as an internet-facing load balancer or public reverse proxy.

### **B. Private Subnet**
Resources that should not accept direct internet connections, such as:
- Backend application servers.
- PostgreSQL databases.
- Internal services.
- LLM services.

Example:

```
                  Internet
                      |
                      | HTTPS (Port 443)
                      v
             ┌─────────────────┐
             │  PUBLIC SUBNET  │
             │   Load Balancer │ (AWS ALB / NGINX Proxy)
             └────────┬────────┘
                      |
                      | Internal Traffic
                      v
             ┌─────────────────┐
             │ PRIVATE SUBNET  │
             │                 │
             │ ┌─────────────┐ │
             │ │   Node.js   │ │ (Backend with Private IP)
             │ └──────┬──────┘ │
             │        |        │
             │        v        │
             │ ┌─────────────┐ │
             │ │ PostgreSQL  │ │ (Database - Private IP only)
             │ └─────────────┘ │
             │                 │
             │ ┌─────────────┐ │
             │ │ Ollama LLM  │ │ (LLM Service - Private IP only)
             │ └─────────────┘ │
             └─────────────────┘
```

Why do we need private subnets?

Suppose somebody knows your PostgreSQL server's IP address. If your database is correctly deployed in a private subnet, has no public IP, and has appropriate routing and security rules, that person cannot connect directly from the public internet.

> **Important:** A private subnet is not simply a subnet with a private IP. Its route table must also be configured so that it has no direct internet route through an Internet Gateway. A private subnet can still have outbound internet access through a NAT Gateway, if required.

---

## **Layer 6: Private IP**

**Purpose: Enable internal communication without exposing resources through public IP addresses.**

Let's understand the difference.

| Public IP                       | Private IP                              |
| ------------------------------- | --------------------------------------- |
| Internet-routable               | Not directly internet-routable          |
| Can be used for public access   | Used for internal network communication |
| Used by public-facing endpoints | Used by internal services               |

Example:
```
NGINX:
Public IP:  13.x.x.x
Private IP: 10.0.1.10

Backend:
Public IP:  None
Private IP: 10.0.2.10

PostgreSQL:
Public IP:  None
Private IP: 10.0.3.10
```

Communication:
```
Internet ---> 13.x.x.x (NGINX) ---> 10.0.2.10 (Backend) ---> 10.0.3.10 (PostgreSQL)
```

The backend communicates with PostgreSQL using its private IP or private DNS name. The database does not need a public IP.

**Real-world analogy:** Your house has a postal address that outsiders can use to find it, but individual rooms have internal locations. People outside don't need direct access to every room.

---

## **Layer 7: Authentication and Authorization**

This is an application-level security layer. These two concepts are different.

### **A. Authentication — Who are you?**

Example: A help-desk executive opens your banking application and enters:
```
Username: employee101
Password: ********
```
The backend verifies the credentials. If valid, it establishes an authenticated session or issues an access token.

> **Authentication answers:** "Are you really the person you claim to be?"

### **B. Authorization — What are you allowed to do?**

Suppose the bank has three user roles:

| Role      | Permissions                              |
| --------- | ---------------------------------------- |
| Admin     | Manage users and system settings         |
| Help Desk | View customer accounts and transactions  |
| Customer  | View their own accounts and transactions |

Now suppose a help-desk executive tries to delete a customer's account. The backend checks their permissions:

```
User logged in ---> Authentication successful ---> Check user role (Help Desk) ---> Delete account permission? (No) ---> HTTP 403 Forbidden
```

Even if the user manually modifies the Angular frontend, the Node.js backend must enforce authorization.

For your Text-to-SQL application, this means:
- Help Desk users can only perform permitted read operations.
- Users cannot execute UPDATE, DELETE or DROP queries.
- Access to customer records must follow the user's assigned permissions and data-access scope.

JWT, RBAC and backend authorization checks are relevant here.

---

## **Layer 8: Database Restricted Users**

![Testing with Go and PostgreSQL: ephemeral DBs](https://images.openai.com/static-rsc-4/020dIPNvTO35mCwnGysHl1CUVe1zwuUkwAL_tmxIJ9dYdNivpz_64P9oMx1aTwegA3sWkwBBw2-WVTb70KPLaJczWI4_JHku4_fwNWSwLRG5biF8KvTaYWx2CGYHSv6nVRKRO45LO01enVXfFi4J9lauFUPN1IlBr7pp3HyB8ww?purpose=inline)

*[Testing with Go and PostgreSQL | Michael Stapelberg](https://stapelberg.ch)*

**Purpose: Restrict what the backend can do inside the database.**

This is one of the most important security practices in banking applications.

Imagine your PostgreSQL database contains:
```
banking_demo
    |
    |--- customers
    |--- accounts
    |--- transactions
    |--- query_audit
```

You should never connect your application using the PostgreSQL superuser. Instead, create a dedicated application user:

```sql
CREATE ROLE textsql_reader LOGIN PASSWORD 'use-a-strong-secret';
```

Give it only the required read permissions:
```sql
GRANT CONNECT ON DATABASE text_to_sql_demo TO textsql_reader;
GRANT USAGE ON SCHEMA banking_demo TO textsql_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA banking_demo TO textsql_reader;
```

Now the application can read the permitted tables, but it cannot update or delete records simply because it doesn't have those privileges.

**Real-world analogy:** A bank employee may be allowed to view account information but not modify account balances. The database itself enforces that restriction.

> **Important:** Database permissions are an additional security layer, not a substitute for application-level authorization.

---

# **3. How all these security layers work together**

Now let's combine everything into one production banking architecture.

![AWS Three-Tier Web App - Core Distribution Access](./imgs/AWS%20Three-Tier%20Web%20App%20-%20Core%20Distribution%20Access.png)

*[AWS Three-Tier Web App Architecture | Diagrams.so](https://diagrams.so/d/aws-three-tier-web-app-core-distribution-access-9bH9nw?utm_source=chatgpt.com)*

Imagine a help-desk executive accessing your banking application. Here is the complete request journey:

1. **User / Browser**
   The help-desk executive opens the banking application.
2. **WAF**
   Checks HTTP requests for common web attacks and blocks malicious traffic.
3. **NGINX / Load Balancer**
   Receives requests and routes them to the correct service.
4. **Firewall / Security Groups**
   Controls which services and ports can communicate.
5. **Private Subnet + Private IP**
   Backend and database communicate internally without direct public internet exposure.
6. **Authentication + Authorization**
   Backend verifies the user's identity and permissions.
7. **Database Restricted User**
   PostgreSQL permits only the operations granted to the application user.
8. **Response**
   The backend returns authorized customer account and transaction information to Angular.

---

# **4. Important: Which technology protects which layer?**

This is what I want you to remember for interviews.

| Technology             | What does it protect?                                |
| ---------------------- | ---------------------------------------------------- |
| WAF                    | Web application against malicious HTTP requests      |
| NGINX                  | Application entry point and request routing          |
| Docker Private Network | Communication between containers                     |
| Firewall               | Network traffic                                      |
| AWS Security Groups    | Access to resources and ports                        |
| Private Subnet         | Network isolation from direct public internet access |
| Private IP             | Internal network communication                       |
| Authentication         | User identity                                        |
| Authorization / RBAC   | User permissions                                     |
| DB Restricted User     | Database operations and privileges                   |

---

# **5. How does this relate to your Docker Compose project?**

You are currently building your Enterprise AI Data Assistant using Angular, Node.js, PostgreSQL and Ollama.

You can understand the transition from your local project to cloud production like this:

| Your local Docker project    | Real-world AWS deployment                         |
| ---------------------------- | ------------------------------------------------- |
| NGINX container              | NGINX or managed load balancer                    |
| Docker bridge network        | Docker network / VPC networking                   |
| Docker internal service name | Private DNS / internal service discovery          |
| Docker port mapping          | Load balancer listeners and network rules         |
| Node.js container            | Backend service in private subnet                 |
| PostgreSQL container         | Managed RDS PostgreSQL or private database server |
| Application JWT/RBAC         | Enterprise identity and authorization             |
| PostgreSQL restricted user   | Least-privilege database role                     |

You don't necessarily need every technology in every deployment. For example, an AWS Application Load Balancer can route traffic without NGINX, and a managed database doesn't need to run inside your Docker Compose environment.

---

# **6. What else should you learn for production-level security?**

Your list is a very good foundation. I would add these concepts:

| Concept             | Why is it important?                   |
| ------------------- | -------------------------------------- |
| HTTPS / TLS         | Encrypt communication                  |
| Secrets Manager     | Securely store passwords and API keys  |
| IAM                 | Control access to AWS resources        |
| Rate Limiting       | Prevent excessive requests             |
| Audit Logging       | Track who accessed what                |
| MFA                 | Add another authentication factor      |
| Database Encryption | Protect stored data                    |
| Backup & Recovery   | Recover from failures                  |
| Monitoring & Alerts | Detect suspicious activity and outages |

For AWS, explore:
- AWS WAF
- Amazon VPC
- Amazon EC2
- AWS Security Groups
- Amazon RDS
- AWS Secrets Manager
- AWS IAM

For Azure, the equivalent concepts include Azure WAF, Virtual Network (VNet), NSG, Private Endpoint, Azure Database services and Key Vault.

---

# **7. Test your understanding**

Since you're learning this from a fresher's perspective, try these interview-style questions.

### **Production security quiz**

**1. A hacker sends a malicious SQL injection request through a browser. Which security layer can help detect and block it?**
- [ ] Docker Network
- [x] WAF
- [ ] Private IP
- [ ] Database Backup

> **Correct:** WAF can detect and block requests matching SQL injection rules. Backend validation and parameterized SQL are also necessary.

**2. Your PostgreSQL database should not be accessible directly from the internet. Which approach is appropriate?**
- [x] Deploy it in a private subnet and restrict network access
- [ ] Give it a public IP
- [ ] Expose port 5432 to everyone
- [ ] Put the password in Angular

> **Correct:** A private subnet, no public IP, and restrictive security rules help prevent direct internet access.

**3. A help-desk executive can log in but cannot delete a customer account. Which concept controls this?**
- [ ] Authentication only
- [ ] NGINX
- [x] Authorization
- [ ] Private IP

> **Correct:** Authentication establishes identity. Authorization determines which actions that identity can perform.

**4. Your Node.js backend should read customer records but must not modify them. What should you configure?**
- [ ] PostgreSQL superuser
- [x] Restricted database user with SELECT permissions
- [ ] Public database access
- [ ] Docker port mapping

> **Correct:** Least-privilege database permissions restrict the application's capabilities even if its SQL-generation logic has a flaw.

---

### **4 / 4 correct**

**My recommendation:** Before learning Kubernetes or advanced AWS services, become comfortable with these eight security layers and understand how a request travels through them. Then implement the same security principles in your existing Text-to-SQL project. That will give you a strong foundation for enterprise application architecture.
