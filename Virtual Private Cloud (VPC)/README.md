# Virtual Private Cloud (VPC)

## **1. What is the equivalent of VPC in different clouds?**

| Cloud provider  | Virtual network             |
| --------------- | --------------------------- |
| AWS             | VPC (Virtual Private Cloud) |
| Microsoft Azure | VNet (Virtual Network)      |
| Google Cloud    | VPC Network                 |
| Oracle Cloud    | VCN (Virtual Cloud Network) |

Think of a VPC as your **private network inside a cloud provider's infrastructure**.

You control its networking configuration, IP address ranges, subnets, routing and security rules.

## **2. Where are servers deployed?**

In AWS, you can deploy EC2 instances in either public or private subnets.

[GCP Routing Basics Part 1](https://images.openai.com/static-rsc-4/bSjrTOnc1OzyAUlYICz75F2rPu5n7cVVJBitnoxiel365KrLrPk-e9lyuCR3OTh6oUturXcWgXZr47mA7DKM7xDzAomAmBcfc6g0X9LABY6UalkvYWduA75ZRDNkpphK-c0Z8B0udf1aS2wxsoX6ULroae5tfMshNEYP_uDRnNs?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/gcp-routing-basics-part-1-mohammad-alhyari-zu41f?utm_source=chatgpt.com)

| Component                                  | Typical location                                    |
| ------------------------------------------ | --------------------------------------------------- |
| Internet-facing load balancer              | Public subnet                                       |
| Angular frontend server (if hosted on EC2) | Public or private subnet, depending on architecture |
| Node.js backend                            | Private subnet                                      |
| PostgreSQL RDS                             | Private subnet                                      |
| Internal authentication API                | Private subnet                                      |

**Important:** Both public and private subnets belong to the same VPC.

- Public subnet: Has a route to an Internet Gateway. Resources can have public IP addresses.
- Private subnet: Does not have a direct route to an Internet Gateway. Outbound internet access can be provided through NAT.

## **3. What about other cloud providers?**

The same networking concept applies:

[Mitch's Portfolio](https://images.openai.com/static-rsc-4/kR0GYbQjOEjpGF49dzRf0WXLFyFUhm17eJq28D5F49J19euydxs9_UAZ9_3ZI0sqgmURhdWeUab6YVe5U1OK8pxUBWRGcGQL0rmPD5Ema7mhMyGOV2xl2e3TZ_NhBspDZ81VXaID2dkQH-WcmgLqr6Mmqy-VDnlXVx17zxjk1RE?purpose=inline)

**AWS VPC**

EC2 → Public/Private Subnets → VPC

[Top Website & Digital Marketing Company in Vadodara | Jashmainfo Soft](https://images.openai.com/static-rsc-4/xloFXOgc8mHRPPiwAGEUbUiYk311wDXYq2x-5vuzuU7yJ7LUbSuAtdX-UdYMLY3Cn4m_oHpGg-wdxPJPE-dtAgHDaUnyKCMB13k4_EbXMaO0O3L1iZOyRJthwwnokhoWxE2bw0U0VowOe1qAXKs3bvBIiKP7xiQPOytGoBME3c4?purpose=inline)

**Azure VNet**

Virtual Machines → Subnets → VNet

[Google Cloud to provide AI and cloud services to Brazilian energy firm Eneva - DCD](https://images.openai.com/static-rsc-4/-FVbC9XtAKul_uHGzh3mVEX4x-8593fHxTbehNONegGA6AFzi9KofvobY7RpqwT_5tf_OK2CoJ3V4jU7kxf8xQdTcVI9bcvvon_MYqoLaiB0JyhyZR4NGCl2eOdkcYdkbr2_UDqW9E7Bc047TmXfGog6FBZfpdwQFclDxOuW714?purpose=inline)

**Google Cloud VPC**

Compute Engine → Subnets → VPC Network

## **4. One important exception**

Not every cloud computing service requires you to place servers directly inside your VPC/VNet.

For example:

- AWS EC2: Runs inside a VPC.
- AWS Lambda: Runs in AWS-managed networking by default; you can configure VPC access.
- AWS RDS: Runs within a VPC.
- Azure App Service: Can run without VNet integration, or use it when needed.

## **5. Remember this for interviews**

**VPC/VNet = Your private networking boundary in the cloud.**

**Subnet = A smaller network segment inside that virtual network.**

**EC2/VM = A virtual server deployed into a subnet.**

For your banking application, a common enterprise architecture is:

[Modernize Natural and Adabas Workloads on AWS with IBM ModernSystems accelerator | AWS Partner Network (APN) Blog](https://images.openai.com/static-rsc-4/nWTyhUZk-f79KwZ12TbTUQ-ISSzADP8AXjli5aK_UcGWNOc5p0PKeRtCUE_LlsdSlRxns-hnkkTYr8cYOTa1apMdqq_DoJAzsBb0sUoBxki-P7QfbW3WvKZhkKsHlK1AY9IwfTNoojTtIXO3jvGdDVdfv3AMXmyxqAaspSrY_CA?purpose=inline)

[aws.amazon.com.rproxy.goskope.com](https://aws.amazon.com.rproxy.goskope.com/blogs/apn/modernize-natural-and-adabas-workloads-on-aws-with-ibm-modernsystems-accelerator/?utm_source=chatgpt.com)

Route 53 → WAF → ALB → Private EC2 instances (Node.js) → Private RDS PostgreSQL.

This keeps the application servers and database away from direct public internet access while allowing users to access the application through the public entry point.


---

# VPC Step by Step — AWS Banking Application Example

The most important thing to understand:

**A VPC is your own logically isolated private network inside a cloud provider. It is like creating your own private office network, but inside AWS.**

You don't need to purchase physical routers, switches or networking equipment. AWS manages the underlying infrastructure.

## **1. What exactly is a VPC?**

Imagine a bank has its own office network.

Inside the office:

- Employees use computers.
- Application servers process requests.
- Databases store customer information.
- Network rules control who can access which systems.

A VPC works similarly, except everything is hosted inside AWS.

For example, you create:

```plaintext
AWS Cloud
   |
   └── VPC: 10.0.0.0/16
          |
          ├── Web Servers
          ├── Application Servers
          └── Databases
```

The VPC provides a logically isolated networking environment for your resources.

Other AWS customers have their own isolated networking environments.

## **2. IP address / CIDR block**

When creating a VPC, you first define its IP address range.

For example:

```plaintext
VPC CIDR: 10.0.0.0/16
```

What does `/16` mean?

It defines how large your network address space is.

| CIDR        | Total IP addresses |
| ----------- | ------------------ |
| 10.0.0.0/16 | 65,536             |
| 10.0.1.0/24 | 256                |
| 10.0.2.0/24 | 256                |
| 10.0.3.0/24 | 256                |

Think of the VPC as a large building with 65,536 numbered address spaces.

You can divide that building into smaller sections called subnets.

## **3. What are subnets?**

A subnet is a smaller IP address range inside your VPC.

For your banking application, let's create two subnets.

```plaintext
AWS VPC — 10.0.0.0/16  (your isolated networking environment)
   |
   ├── Public subnet: 10.0.1.0/24
   |      └── Internet-facing Load Balancer
   |          (receives requests from internet users)
   |
   └── Private subnet: 10.0.2.0/24
          ├── Node.js Application Server
          └── PostgreSQL Database
          (not directly reachable from the public internet)
```

There are two common types:

**Public subnet**

Typically contains internet-facing resources such as:

- Application Load Balancer
- Bastion host (if required)
- Public web servers (if the architecture requires them)

**Private subnet**

Typically contains:

- Node.js backend
- Internal APIs
- PostgreSQL database
- Internal application services

**Important:** A subnet is considered public because its associated route table has a route to an Internet Gateway. Having a public IP and appropriate security rules is also necessary for direct internet connectivity.

## **4. What is a Route Table?**

This is one of the most important VPC concepts.

Imagine a person wants to travel from one building to another. They need directions. Similarly, when network traffic travels, AWS needs to know where to send it.

A Route Table contains routing rules.

**Public subnet route table**

| Destination | Target           |
| ----------- | ---------------- |
| 10.0.0.0/16 | Local            |
| 0.0.0.0/0   | Internet Gateway |

Meaning:

- Traffic within the VPC stays inside the VPC.
- Other IPv4 destinations are routed towards the Internet Gateway.

**Private subnet route table**

| Destination | Target      |
| ----------- | ----------- |
| 10.0.0.0/16 | Local       |
| 0.0.0.0/0   | NAT Gateway |

Meaning:

- Internal traffic stays inside the VPC.
- Outbound internet traffic goes through the NAT Gateway.

Remember: A VPC can have multiple route tables. Each subnet is associated with one route table at a time, either explicitly or through the main route table.

## **5. What are Internet Gateway and NAT Gateway?**

These two are often confusing.

**Internet Gateway (IGW)**

Allows communication between your VPC and the internet, subject to routing and security rules.

**NAT Gateway**

Allows resources in private subnets to initiate outbound internet connections without accepting unsolicited inbound internet connections.

Example:

Your Node.js backend runs inside a private subnet. It needs to download an operating system update.

Can it access the internet? Yes, through a NAT Gateway if the private subnet has the appropriate route.

But an internet user cannot directly initiate a connection to that private EC2 instance through the NAT Gateway.

## **6. What are Security Groups and Network ACLs?**

These are networking security controls. Think of them as security guards.

AWS provides two important mechanisms:

| Feature         | Security Group               | Network ACL        |
| --------------- | ---------------------------- | ------------------ |
| Applied to      | Network interfaces/resources | Subnet             |
| Stateful?       | Yes                          | No                 |
| Rules           | Allow only                   | Allow and deny     |
| Rule evaluation | All rules                    | Numbered, in order |

Example for your banking application:

**Node.js Security Group**

- Allow: Port 3000 from the ALB Security Group.
- Deny: Direct public access to Node.js.

**PostgreSQL Security Group**

- Allow: Port 5432 from the Node.js Security Group.
- Deny: Direct public database access.

This gives you layered network security.

## **7. What are VPC Endpoints, VPN and Direct Connect?**

These are additional networking features.

| Feature        | Purpose                                                 | Example                                               |
| -------------- | ------------------------------------------------------- | ----------------------------------------------------- |
| VPC Endpoint   | Private connectivity to supported AWS services          | EC2 accesses S3 without using a public internet route |
| VPN            | Encrypted connection between networks over the internet | Bank office connects to AWS                           |
| Direct Connect | Dedicated private network connection to AWS             | Bank data centre connects to AWS                      |

For example, if your bank already has an on-premises data centre, it can connect to its AWS VPC using VPN or Direct Connect.

## **8. How everything fits together in your banking application**

Let's combine all these concepts.

```plaintext
Banking Application Users
   |
 Internet
   |
 Internet Gateway  (internet connectivity for the VPC)
   |
 AWS VPC — 10.0.0.0/16  (private network)
   |
   ├── Public subnet · AZ-A
   |      └── Application Load Balancer (accepts HTTPS requests)
   |
   ├── Private subnet · AZ-A
   |      └── Node.js EC2
   |
   ├── Private subnet · AZ-B
   |      └── Node.js EC2
   |
   ├── Private database subnets · Multi-AZ configuration
   |      └── RDS PostgreSQL
   |
   └── NAT Gateway
          (provides outbound internet access to private resources when configured)
```

This is a simplified conceptual architecture. In a production Multi-AZ design, you would typically have public and private subnets in multiple Availability Zones, with the ALB spanning public subnets and RDS using private DB subnets.

## **9. How do major cloud providers differ?**

The concept is similar, but implementation differs.

| Concept                | AWS                    | Azure                               | Google Cloud                 |
| ---------------------- | ---------------------- | ----------------------------------- | ---------------------------- |
| Virtual network        | VPC                    | VNet                                | VPC Network                  |
| Subnet                 | Subnet                 | Subnet                              | Subnet                       |
| Virtual server         | EC2                    | Virtual Machine                     | Compute Engine               |
| Firewall               | Security Groups / NACL | NSG                                 | Firewall Rules               |
| Internet connectivity  | Internet Gateway       | Internet connectivity / NAT Gateway | Internet Gateway / Cloud NAT |
| Private service access | VPC Endpoints          | Private Endpoint                    | Private Service Connect      |

One particularly important difference:

- AWS VPC is regional.
- Azure VNet is regional.
- Google Cloud VPC Network is global, while its subnets are regional.

## **10. Remember these five concepts**

| Concept     | Simple meaning                                   |
| ----------- | ------------------------------------------------ |
| VPC         | Your private cloud network                       |
| CIDR        | IP address range                                 |
| Subnet      | Smaller network inside VPC                       |
| Route Table | Decides where traffic goes                       |
| Gateway     | Connects networks or provides access to services |

**Recommended learning order:** VPC → CIDR → Subnets → Route Tables → Internet Gateway → NAT Gateway → Security Groups → NACLs.

Once these concepts are clear, understanding ALB, EC2 Auto Scaling, RDS Multi-AZ and enterprise AWS architecture becomes much easier.
