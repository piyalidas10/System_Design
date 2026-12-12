# **AWS Cloud Architecture — Index**

This directory contains deep-dives, manual walkthroughs, and production best practices for AWS cloud infrastructure.

Each guide breaks down a core AWS service, architecture pattern, or deployment blueprint with real-world banking application examples.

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
