# **What is a VPN? Explained from the basics**

You already know one use of a VPN: **accessing a website or service that is restricted in your geographical region.**

That's correct! But VPN has a much bigger purpose, especially in networking, cybersecurity, corporate IT, and cloud architecture.

<img src="./imgs/VPN Beginner’s Guide Infographic.png" />

Let's understand it step by step with real-world examples.

## **1. What is a VPN?**

VPN stands for **Virtual Private Network**.

Think of a VPN as a private, encrypted tunnel between your device and another network through the internet.

Normally, when you access a website, your device communicates with that website through your internet service provider (ISP).

With a VPN, your internet traffic first travels through an encrypted tunnel to a VPN server. The VPN server then forwards your request to the destination.

![How a VPN works](imgs/vpn_works.svg)

In simple words:

- **Virtual:** No physical private cable is required.
- **Private:** Traffic inside the VPN tunnel is encrypted.
- **Network:** It connects devices or networks so they can communicate.

## **2. Normal internet connection vs VPN connection**

Let's say you are sitting in Kolkata and want to access a website.

**A. Without VPN**

```plaintext
Your laptop (Kolkata)
        |
Normal internet connection
        |
Your ISP (Internet Service Provider)
        |
Website server
```

Your website generally sees your public IP address, which can indicate that your connection is coming from India.

**B. With VPN**

```plaintext
Your laptop (Kolkata)
        |
Encrypted VPN tunnel
        |
VPN server (USA)
        |
Website server
```

Now the website generally sees the VPN server's US IP address instead of your original public IP.

That's why some geographically restricted websites may become accessible.

## **3. Why do people use VPNs?**

There are five common use cases.

![VPN Beginner's Guide Infographic](imgs/VPN%20Beginner%E2%80%99s%20Guide%20Infographic.png)

**1. Access geographically restricted websites**

Example: You are in India but connect through a VPN server in the USA. Websites may treat your connection as coming from the USA.

**2. Security on public Wi-Fi**

When using Wi-Fi at an airport, hotel or café, a VPN encrypts traffic between your device and the VPN server, helping protect it from local network snooping.

**3. Work remotely (very important)**

Employees working from home can connect securely to their company's private network and access internal applications.

**4. Hide your original public IP from destination websites**

Websites generally see the VPN server's IP instead of your home internet IP.

**5. Connect different office networks**

A company can securely connect its Kolkata, London and New York offices over the internet.

## **4. The most important use case: Corporate VPN**

Let's take a real-life banking example.

Imagine:

- A bank has its internal application hosted in AWS.
- Its database is inside a private subnet.
- Employees work from home.
- The bank doesn't want its internal application exposed directly to the public internet.

How can employees access the internal application?

One solution is a VPN.

The flow looks like this:

1. Employee opens their laptop at home.
2. Employee connects to the company's VPN.
3. VPN authenticates the employee.
4. An encrypted tunnel is established.
5. Employee can access authorized internal resources in the company's private network.

For example:

```plaintext
Employee (Home)
      |
      |
   Internet
      |
      |
 Corporate VPN
      |
      |
    AWS VPC
      |
      +------ Private Subnet
                  |
                  +---- Internal Application
                  |
                  +---- PostgreSQL Database
```

**Important:** VPN access does not automatically grant access to everything. Authentication, network routing, security groups and application permissions still control what the employee can access.

## **5. Two important types of VPN**

There are two types you should understand as a software developer learning AWS networking.

**A. Remote Access VPN**

One individual device connects to a company's private network.

![Remote Access VPN](imgs/Remote%20Access%20VPN.jpg)

Example: An employee working from home connects to the bank's internal network.

Employee → Company network

**B. Site-to-Site VPN**

Two entire networks connect to each other through an encrypted tunnel.

![Site-to-Site VPN](imgs/Site-to-Site%20VPN.jpg)

Example: Kolkata office network connects to London office network.

Office network → Office network

## **6. VPN vs Proxy vs Firewall**

These three terms are often confused.

| Technology | Main responsibility                                      |
| ---------- | -------------------------------------------------------- |
| VPN        | Creates an encrypted connection between networks/devices |
| Proxy      | Forwards requests on behalf of a client                  |
| Firewall   | Controls which network traffic is allowed or blocked     |

For example:

- VPN: Securely connect your home laptop to your bank's network.
- Proxy: Forward your browser request through another server.
- Firewall: Block unauthorized connections to your application.

A VPN is not a complete anonymity solution. The VPN provider may see your traffic metadata, and websites can still identify you through cookies, account logins or browser fingerprinting. HTTPS also remains important.

## **7. How does VPN relate to AWS?**

Since you are learning AWS VPC, subnets, Route 53, ALB and security groups, this is an important connection.

AWS provides two relevant services:

**AWS Client VPN**

Used when individual employees need secure remote access to resources inside an AWS VPC.

Example: A developer connects their laptop to an AWS-hosted private application.

**AWS Site-to-Site VPN**

Used when an on-premises company network needs a secure connection to an AWS VPC.

Example: A bank's physical data centre connects to its AWS cloud network.

Official documentation:

- [AWS Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)
- [AWS Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)

## **8. Check your understanding**

Let's see if the concept is clear.

**1. An employee is working from home and wants to access an internal banking application hosted in AWS. What would be a suitable VPN type?**

- Remote Access VPN ✅
- Site-to-Site VPN
- Public Proxy

Correct! Remote Access VPN connects an individual employee's device to the company's private network.

**2. A bank wants to connect its Kolkata office network with its London office network. Which VPN is suitable?**

- Remote Access VPN
- Site-to-Site VPN ✅
- Browser VPN extension

Correct! Site-to-Site VPN connects two networks, rather than just one employee's device.

**3. Does a VPN replace a firewall?**

- Yes
- No ✅

Correct! VPN creates a secure tunnel. A firewall controls which traffic is allowed or blocked.

**My recommendation for your AWS learning:** Learn VPN immediately after understanding VPC, public/private subnets, route tables and security groups. VPN makes much more sense once you understand how private networks communicate.
