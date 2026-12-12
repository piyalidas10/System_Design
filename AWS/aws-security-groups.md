# AWS Security Groups

Security groups act as your EC2 instance's firewall. They decide who can communicate with it, and on which ports.

## What Is a Security Group?

A security group is a traffic controller for your EC2 instances.

> It determines whom it lets in, and whom it excludes.

It's not just about ports and IP addresses; it's about secure access control. Any traffic not explicitly allowed is automatically denied, so your instance is protected by default.

## Where Are Security Groups Used?

Security groups can be attached to:

- EC2 instances
- Load balancers
- RDS databases
- VPC-enabled Lambda functions

## How Security Groups Work

- **Allow rules only:** Anything not allowed is automatically blocked.
- **Stateful:** When incoming traffic (inbound) is permitted, the response automatically goes back without needing an outbound rule for that response.

This makes access easier to manage than with traditional firewalls.

## Inbound Rules (Incoming Traffic)

Inbound rules specify who can access your instance. Only traffic matching these rules is allowed through.

Example (illustrative):

| Type  | Protocol | Port | Source        | Purpose                |
| ----- | -------- | ---- | ------------- | ---------------------- |
| SSH   | TCP      | 22   | x.x.x.x/32    | Admin access from your IP |
| HTTP  | TCP      | 80   | 0.0.0.0/0     | Public web traffic     |
| HTTPS | TCP      | 443  | 0.0.0.0/0     | Public secure web traffic |

## Outbound Rules (Outgoing Traffic)

Outbound rules define where your instance is allowed to send traffic.

By default, all outbound traffic is allowed, which lets your instance:

- Download updates
- Connect to APIs
- Reach the internet (if routing allows)

## A Quick Look at VPC

<img src="./imgs/AWS Security Groups.jpg" />

A VPC (Virtual Private Cloud) is your own private network inside AWS. Any security group you create belongs to a specific VPC, even if you haven't launched an instance yet. You can't use it outside that network.

So when AWS asks you to select a VPC while creating a security group, it is making sure your firewall rules belong to the right network.

## Understanding CIDR in Security Groups

CIDR (Classless Inter-Domain Routing) is a way to define ranges of IP addresses. In security groups, it tells AWS who is allowed to connect to your instance.

Common examples (illustrative):

| CIDR           | Meaning                              |
| -------------- | ------------------------------------ |
| `x.x.x.x/32`   | A single IP address                  |
| `10.0.0.0/16`  | All addresses in a private VPC range |
| `0.0.0.0/0`    | Any IPv4 address (anywhere)          |

CIDR is how you filter traffic without touching your subnets or route tables.

<img src="./imgs/CIDR.webp" />

## Creating a Security Group

Even before launching an instance, you can create security groups inside a VPC. Think of this as preparing your firewall rules in advance.

When creating a security group, you:

1. Pick the VPC it belongs to.
2. Add inbound rules (who can reach it).
3. Add outbound rules (where it can send traffic).

Once that's done, any instance you attach it to later will follow those rules automatically.

## Security Group Referencing

Normally, when you allow traffic in a security group, you specify IP addresses or ranges (CIDR). For example, you might allow your laptop's IP (`x.x.x.x/32`) to access your server on SSH port 22.

But what if you have multiple instances in your VPC, like a web server, an application server, and a database server? Instead of writing the IP of the web server every time, AWS lets you allow traffic from another security group. This is called **Security Group Referencing**.

<img src="./imgs/Security Group Referencing.webp" />

Example:

- You have an Application Security Group (**App SG**) for your app servers.
- You have a Database Security Group (**DB SG**) for your database servers.
- You want the database to accept traffic only from the app servers.

Instead of using IP addresses, you set the source of **DB SG** to **App SG**. Then:

- Any instance attached to App SG can access the database.
- If you add more app instances later, they automatically get access, with no need to change IP rules.

Why this is useful:

- You don't have to manage IP addresses manually.
- It makes security rules dynamic and easier to scale.
- It matches the tiered architecture of many applications: Web → App → DB.

## Summary

Think of security groups as your instance's personal firewall. Even if you haven't launched an EC2 instance yet, understanding them now will make everything easier later.
