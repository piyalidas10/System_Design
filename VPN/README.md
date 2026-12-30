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

![Remote Access VPN](imgs/Remote%20Access VPN.jpg)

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

## **9. Real-life enterprise scenario (IBM)**

Let's understand the complete process step by step, using a real-life enterprise company scenario such as IBM.

We will look at two situations:

1. Employee working from home using VPN.
2. Employee working inside the company office without a remote-access VPN.

### **9.1 Working from home – VPN connection**

Imagine you are an employee working from home. You want to access the company's internal employee portal (w3), source code repository, internal applications and databases.

![Remote Access VPN](imgs/Remote%20Access%20VPN.jpg)

**Remote employee connectivity**

1. **Employee laptop**

   ![Employee laptop](imgs/Employee%20laptop.jpg)

   Your company provides a laptop with:
   - Windows operating system
   - Company security policies
   - VPN client software
   - Endpoint protection
2. **Home Wi-Fi / Internet**

   ![Wi-Fi or Internet](imgs/Wi-Fi%20or%20Internet.jpg)

   Your laptop connects to your home router and gets internet access through your ISP (Internet Service Provider).

   Example: Airtel, Jio or BSNL.
3. **VPN client starts**

   ![VPN client starts](imgs/VPN%20client%20starts.jpg)

   You open the company's VPN client, such as Cisco Secure Client or another approved VPN application.

   You authenticate using your corporate credentials, MFA or device certificate.
4. **VPN gateway authenticates you**

   ![VPN gateway authenticates you](imgs/VPN%20gateway%20authenticates%20you.png)

   The company's VPN gateway verifies:
   - Your identity.
   - Your device compliance.
   - Your access permissions.
   - Your authentication factors.

   **Here is a quick look at what happens behind the scenes at each of your steps:**
   
   1. Identity & Authentication Factors: You enter your credentials (username/password) alongside Multi-Factor Authentication (MFA), such as a push notification, authenticator app code, or hardware token, to prove who you are.
   2. Device Compliance (Posture Check): Before granting entry, the gateway checks your device's health—verifying things like an up-to-date OS, active antivirus/EDR software, disk encryption, and a valid corporate device certificate.
   3. Access Permissions: Once your identity and device are verified, the gateway checks your role or security group to determine which specific internal networks, servers, or applications you are allowed to reach.
   4. Encrypted VPN Tunnel: With all checks passed, the gateway establishes an encrypted tunnel (commonly using protocols like IPsec, WireGuard, or TLS/SSL), ensuring all data traveling between your device and the company network is unreadable to outsiders.

   If approved, it establishes an encrypted VPN tunnel.
5. **Encrypted tunnel established**

   ![Encrypted tunnel established](imgs/Encrypted%20tunnel%20established.jpg)

   Your laptop can now send traffic through an encrypted connection to the corporate network.

   Someone on the public internet cannot simply read the traffic inside this tunnel.
6. **Corporate firewall and access policies**

   ![Corporate firewall and access policies](imgs/Corporate%20firewall%20and%20access%20policies.jpg)

   The company's security infrastructure checks which internal resources you are permitted to access.

   VPN access does not automatically mean access to every server or database.
7. **Access internal applications**

   ![Employee Intranet](imgs/Employee%20Intranet.jpg)

   You can access authorized resources such as:
   - IBM w3 employee portal.
   - Internal Git repositories.
   - Jira and Confluence.
   - Development environments.
   - Internal applications.

**Complete network flow**

```plaintext
Employee laptop (VPN client installed)
        |
Home Wi-Fi router
        |
Internet / ISP
        |
Corporate VPN Gateway (encrypted tunnel terminates here)
        |
Corporate firewall / security policies
        |
Internal corporate network
        |
Internal resources
   +---- Employee portal
   +---- Git / Jira
   +---- Application servers
   +---- Authorized databases
```

**What happens technically behind each step?**

Here is what happens in the background when you connect.

| Step | Technical operation   | Explanation                                                                                |
| ---- | --------------------- | ------------------------------------------------------------------------------------------ |
| 1    | Device registration   | Company identifies your managed laptop.                                                    |
| 2    | IP assignment         | Home router assigns a private IP, such as `192.168.1.10`.                                  |
| 3    | VPN authentication    | Corporate identity provider verifies your credentials and MFA.                             |
| 4    | VPN tunnel            | VPN establishes an encrypted connection, commonly using IPsec or TLS-based VPN technology. |
| 5    | Virtual IP assignment | VPN may assign your laptop a corporate VPN IP, such as `10.20.5.25`.                       |
| 6    | Routing               | Your laptop learns which corporate network destinations should use the VPN.                |
| 7    | DNS resolution        | Corporate DNS may resolve internal names such as `internal.company.com`.                   |
| 8    | Authorization         | Firewall and access policies determine which resources you can access.                     |
| 9    | Application access    | You open the internal application through the approved network path.                       |

**Important concepts**

**A. What is a VPN IP?**

Your laptop can have two IP addresses:

- Home network IP: `192.168.1.10`
- Corporate VPN virtual IP: `10.20.5.25`

The VPN virtual IP allows the corporate network to identify and route traffic from your VPN connection.

**B. What is split tunneling?**

There are two common VPN routing configurations:

**Full tunnel VPN**

```plaintext
Employee laptop
      |
Corporate VPN
      |
Internet + corporate resources
```

All or almost all internet traffic passes through the corporate VPN.

**Split tunnel VPN**

```plaintext
Employee laptop
   |
   +---- Corporate traffic ----> VPN tunnel
   |
   +---- Public internet  ----> Home ISP
```

Corporate traffic goes through VPN, while ordinary internet traffic can go directly through your home ISP.

### **9.2 Working inside the company office – without remote VPN**

Now imagine you enter an IBM office with your company laptop.

The company already has a managed internal network. Your laptop connects to that network through corporate Wi-Fi or Ethernet.

**Step-by-step process**

1. **Enter the company building**

   ![Enter the company building](imgs/Enter%20the%20company%20building.jpg)

   You enter using your employee access card or another approved building authentication method.

   The physical access system controls entry to the premises.
2. **Connect to corporate Wi-Fi**

   ![Connect to corporate Wi-Fi](imgs/Connect%20to%20corporate%20Wi-Fi.jpg)

   Your laptop connects to the company's Wi-Fi SSID.

   For example: `Company-Corporate`.
3. **Network authentication**

   ![Network authentication](imgs/Network%20authentication.jpg)

   The company may use 802.1X authentication with a RADIUS server.

   It checks your identity and/or device certificate before granting network access.
4. **Network access control (NAC)**

   The network may check whether your laptop is company-managed, compliant and running approved security software.

   NAC can place devices into different network segments.
5. **IP address assignment**

   A DHCP server assigns your laptop an internal corporate IP address.

   Example: `10.10.20.45`.
6. **Corporate DNS**

   Your laptop uses corporate DNS to resolve internal application names into IP addresses.
7. **Access internal resources**

   You can access the employee portal, development tools and other resources allowed by your identity and network policies.

### **9.3 How does your laptop automatically connect when you enter the office?**

This is particularly interesting.

Some companies configure automatic corporate Wi-Fi connection using device certificates and enterprise authentication.

For example:

1. Your company laptop already has a corporate Wi-Fi profile configured.
2. You enter the office and your laptop detects the corporate Wi-Fi SSID.
3. Windows automatically connects to the saved network.
4. The laptop presents its device certificate or authenticates using configured credentials.
5. The corporate network validates the device through 802.1X / RADIUS.
6. DHCP assigns an internal IP address.
7. Network access policies determine which resources you can reach.

**Automatic office connectivity**

```plaintext
Company laptop (saved Wi-Fi profile)
        |
Corporate Wi-Fi access point
        |
RADIUS authentication server
        |
NAC / Network access policies
        |
DHCP + Corporate DNS
        |
Corporate network connected
```

Notice that this is automatic network authentication, not necessarily automatic VPN authentication.

### **9.4 Home vs office: final comparison**

| Feature        | Working from home                              | Working in office                 |
| -------------- | ---------------------------------------------- | --------------------------------- |
| Internet       | Home ISP                                       | Corporate network                 |
| Connection     | Home Wi-Fi                                     | Corporate Wi-Fi / Ethernet        |
| Authentication | VPN + MFA                                      | 802.1X / device authentication    |
| IP address     | VPN virtual IP                                 | Corporate internal IP             |
| VPN            | Usually required for traditional remote access | Usually unnecessary               |
| Security       | VPN gateway + firewall + policies              | NAC + firewall + network policies |
| Internal apps  | Through VPN or ZTNA                            | Through corporate network or ZTNA |

### **9.5 One more important enterprise concept: VPN vs ZTNA**

Modern companies increasingly use **ZTNA (Zero Trust Network Access)** instead of giving employees broad access to an entire corporate network.

- Traditional VPN: Establishes a secure network connection and provides access to permitted network destinations.
- ZTNA: Grants access to specific applications based on user identity, device health and access policies.

For example, an employee might access the internal Jira application through ZTNA without connecting to the entire corporate network.

**Remember this distinction:**

- VPN = Secure network connectivity.
- ZTNA = Controlled application-level access.
- NAC = Controls which devices can connect to the network.
- Firewall = Controls permitted network traffic.
- DNS = Resolves domain names into IP addresses.
- DHCP = Assigns IP addresses automatically.

These technologies can work together in a modern enterprise environment.
