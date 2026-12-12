# **AWS VPC Networking Guide – Manual Creation & Real-World Best Practices**

This article explains how to create an AWS VPC manually. Let's break it down step by step, using a real-world banking application as an example.

We will also correct a few technical inaccuracies in the article so that you understand how VPC networking actually works in AWS.

---

# **1. What is an AWS VPC?**

**VPC (Virtual Private Cloud)** is your own logically isolated private network inside AWS.

Think of it like building your own office building.

- **VPC** = Your entire office campus.
- **Subnets** = Different departments inside the campus.
- **Route Tables** = Road directions between departments and outside destinations.
- **Internet Gateway** = Main gateway connecting your campus to the internet.
- **Security Groups** = Security guards controlling which traffic can enter or leave individual resources.

![Understanding AWS Security Groups](./imgs/AWS%20Security%20Groups.jpg)

*[Understanding AWS Security Groups: A Beginner’s Guide | by Nuwanthi Rajapaksha | Medium](https://medium.com/%40nuwanthidileka/understanding-aws-security-groups-a-beginners-guide-5fc31a28abfa?utm_source=chatgpt.com)*

For example, imagine a banking application:

| AWS Resource   | Purpose                              |
| -------------- | ------------------------------------ |
| EC2 (Frontend) | Hosts web application                |
| EC2 (Backend)  | Banking API                          |
| RDS PostgreSQL | Stores customer and transaction data |

We don't want our database accessible directly from the internet. Therefore, we divide our VPC into public and private subnets.

---

# **2. Understand the VPC architecture**

![Mastering AWS EC2 Networking](./imgs/AWS%20EC2%20Networking.jpg)

*[Mastering AWS EC2 Networking | by Ismail Kovvuru | Medium](https://medium.com/%40ismailkovvuru/mastering-aws-ec2-networking-public-private-elastic-ips-explained-with-real-scenarios-9b4ae8d7a49c?utm_source=chatgpt.com)*

A typical architecture:

```
                 INTERNET
                    |
                    |
             Internet Gateway
                    |
        +-----------------------+
        |       AWS VPC         |
        |     10.12.0.0/16      |
        |                       |
        |  +-----------------+  |
        |  |  Public Subnet  |  |
        |  | 10.12.13.0/24   |  |
        |  |                 |  |
        |  |  EC2 / NGINX    |  |
        |  +-----------------+  |
        |                       |
        |  +-----------------+  |
        |  | Private Subnet  |  |
        |  | 10.12.14.0/24   |  |
        |  |                 |  |
        |  | Backend API     |  |
        |  |                 |  |
        |  | PostgreSQL RDS  |  |
        |  +-----------------+  |
        |                       |
        +-----------------------+
```

Let's understand each component.

---

# **3. VPC CIDR – Understanding IP addresses**

When creating a VPC, AWS asks you to specify an IPv4 CIDR block.

Example:
```
10.12.0.0/16
```

What does `/16` mean? An IPv4 address contains 32 bits.

```
IPv4 = 32 bits

10       . 12       . 0        . 0
00001010 . 00001100 . 00000000 . 00000000

|--------- Network ---------|--- Host ---|
          16 bits              16 bits
```

`/16` means the first 16 bits identify the network. Therefore, this VPC can contain IP addresses within:
```
10.12.0.0 – 10.12.255.255
```

> **Important:** AWS reserves five IP addresses in every IPv4 subnet (network address, VPC router, DNS, future AWS use, and broadcast address), so not all addresses are available for your resources.

---

# **4. Subnets – Dividing your VPC**

A subnet divides your VPC into smaller IP address ranges. Let's create two subnets.

**VPC CIDR:** `10.12.0.0/16`

### **A. Public Subnet**
*Internet-facing*
* **CIDR:** `10.12.13.0/24`
* **Hosts:** NGINX, Public-facing Load Balancer, NAT Gateway

### **B. Private Subnet**
*Internal*
* **CIDR:** `10.12.14.0/24`
* **Hosts:** Backend API, Application services, RDS PostgreSQL

Why `/24`?
```
10.12.13.0/24

Network portion = 24 bits
Host portion    = 8 bits

Total addresses = 256
Usable AWS IPv4 addresses = 251
```

> **Important:** A subnet is not automatically public or private. Its route table determines whether it has a route to an Internet Gateway.

---

# **5. Route Table – How does AWS know where to send traffic?**

This is one of the most important VPC concepts. Think of a route table as a GPS navigation system. Whenever network traffic needs to reach a destination, the route table determines the next hop.

For our example, we create two route tables.

### **A. Public Route Table**

| Destination  | Target           |
| ------------ | ---------------- |
| 10.12.0.0/16 | local            |
| 0.0.0.0/0    | Internet Gateway |

**Explanation:**
- `10.12.0.0/16` means traffic within the VPC stays inside the VPC (local).
- `0.0.0.0/0` means all other IPv4 destinations route out via the Internet Gateway.

### **B. Private Route Table**

| Destination               | Target                           |
| ------------------------- | -------------------------------- |
| 10.12.0.0/16              | local                            |
| No default internet route | No direct internet gateway route |

For private resources that need outbound-only internet access (e.g., for updates or downloading packages), you can add a NAT Gateway.

Example:
```
Private EC2 ---> Private Route Table ---> NAT Gateway ---> Internet Gateway ---> Internet
```

A NAT Gateway allows private subnet resources to initiate outbound internet connections without allowing unsolicited inbound internet connections.

---

# **6. Internet Gateway (IGW)**

![AWS Networking Fundamentals](./imgs/Internet%20Gateway%20(IGW).jpg)

*[packetswitch.co.uk](https://www.packetswitch.co.uk/aws-networking-fundamentals-for-beginners/?utm_source=chatgpt.com)*

An Internet Gateway connects your VPC to the internet. However, simply attaching an Internet Gateway to your VPC does NOT make all resources publicly accessible.

For IPv4 internet connectivity, you generally need:
1. Internet Gateway attached to VPC.
2. Public subnet route table containing `0.0.0.0/0 → IGW`.
3. Resource with a public IPv4 address or Elastic IP.
4. Security Group and Network ACL rules allowing the traffic.

---

# **7. Security Groups – Who can access your resources?**

Security Groups work like virtual firewalls. They control inbound and outbound traffic for resources such as EC2 instances and RDS databases.

For our banking application:

| Resource    | Port | Allowed Source         |
| ----------- | ---- | ---------------------- |
| NGINX       | 443  | Internet               |
| Backend API | 3000 | NGINX Security Group   |
| PostgreSQL  | 5432 | Backend Security Group |
| SSH         | 22   | Administrator's IP     |

The most important concept is that we should **reference another resource's Security Group** instead of allowing broad access from every IP address.

![5 Easy AWS Projects for Beginners](./imgs/Security%20Groups.jpg)

*[5 Easy AWS Projects for Beginners: Project 2 — Launch a Web Server on EC2 | by Aung Kyaw Soe | Medium](https://medium.com/%40aungkyawsoe.mm90/5-easy-aws-projects-for-beginners-project-2-launch-a-web-server-on-ec2-cbbe257587b0?utm_source=chatgpt.com)*

For example:
```
Internet (HTTPS :443) ---> NGINX EC2 ---> Backend EC2 (HTTP :3000) ---> RDS Database (PostgreSQL :5432)
```

The database should accept connections only from the backend's Security Group.

> **Correction to the article:** Security Groups are associated with network interfaces/resources, not directly with an entire VPC.

---

# **8. Practical AWS Console Implementation**

Here is the correct order to create the infrastructure:

1. **Create VPC**
   * Go to AWS Console → VPC → Your VPCs → Create VPC.
   * CIDR block: `10.12.0.0/16`
2. **Create Public Subnet**
   * CIDR block: `10.12.13.0/24`
   * Select Availability Zone: `ap-south-1a`.
3. **Create Private Subnet**
   * CIDR block: `10.12.14.0/24`
   * Select Availability Zone: `ap-south-1b`.
4. **Create Internet Gateway**
   * Go to Internet Gateways → Create IGW → Attach it to your newly created VPC.
5. **Create Public Route Table**
   * Create route table.
   * Add route: `0.0.0.0/0 → Internet Gateway` (the IGW ID).
   * Associate this route table with the **public subnet**.
6. **Create Private Route Table**
   * Create route table.
   * Associate this route table with the **private subnet**.
   * Add NAT Gateway routing *only* if private resources need outbound internet access.
7. **Create Security Groups**
   * Configure inbound and outbound rules for NGINX, the Node.js backend, and RDS PostgreSQL.
8. **Deploy AWS Resources**
   * Deploy your EC2 instances and RDS database into the appropriate subnets.

---

# **9. Important Corrections to the Original Article**

| Article Explanation                              | Correct Technical Understanding                                                              |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Subnets automatically get IP addresses           | You assign a CIDR range; AWS assigns private IPs to resources.                              |
| Internet Gateway enables VPC internet access     | IGW attachment alone isn't sufficient; routing and public IP addressing are also required.  |
| Route table checks permissions                   | Route tables determine the next hop, not access permissions.                                |
| Private subnet cannot access internet            | It can access outbound internet through a NAT Gateway.                                      |
| Availability Zones are physical server locations | They are isolated locations within an AWS Region, each containing one or more data centers. |
| Security Groups control VPC access               | They control traffic to and from associated network interfaces.                             |

---

# **10. How this applies to your banking application**

Your Enterprise AI Data Assistant / Text-to-SQL project can use the same networking principles when deployed on AWS.

![Deploy a Dynamic Website on AWS with CloudFormation](./imgs/Deploy%20a%20Dynamic%20Website%20on%20AWS%20with%20CloudFormation.jpg)

*[Deploy a Dynamic Website on AWS with CloudFormation | by Eugene Miguel | Medium](https://medium.com/%40e-miguel/deploy-a-dynamic-website-on-aws-with-cloudformation-235e1e6a84a7?utm_source=chatgpt.com)*

A possible production-style architecture:

| Component                 | AWS Placement                     |
| ------------------------- | --------------------------------- |
| Application Load Balancer | Public subnets                    |
| NGINX / Frontend          | Private subnets                   |
| Node.js API               | Private subnets                   |
| PostgreSQL RDS            | Isolated private database subnets |
| NAT Gateway               | Public subnet                     |
| Internet Gateway          | Attached to VPC                   |

For high availability, deploy resources across at least two Availability Zones.

---

## **Test your understanding**

### **AWS VPC mini assessment**

**1. Which component determines where network traffic should go?**
- [ ] Security Group
- [x] Route Table
- [ ] Internet Gateway

> **Correct:** Route tables determine the next hop for network traffic.

**2. Can a private subnet access the internet?**
- [ ] Never
- [x] Yes, through NAT Gateway
- [ ] Only through Security Groups

> **Correct:** A NAT Gateway allows resources in private subnets to initiate outbound internet connections.

**3. What makes a subnet public?**
- [ ] Its name contains Public
- [x] It has a route to an Internet Gateway
- [ ] It uses /24 CIDR

> **Correct:** A route to an Internet Gateway makes it public from a routing perspective. Public IPv4 addressing and security rules are also needed for internet reachability.

---

### **Score: 3/3**

**My recommendation:** Learn VPC first, then understand Subnets → Route Tables → Internet Gateway → NAT Gateway → Security Groups → Network ACLs. These concepts form the foundation of AWS networking and will help you understand production banking application architecture.
