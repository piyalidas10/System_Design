# VPC + VPN + VDI

Think of **VPC, VPN and VDI as three different technologies that solve three different problems in an enterprise IT environment.**

1. **VPC:** Gives you your own logically isolated slice of a cloud provider's network where you control IP blocks, subnets, routing, and firewall rules.
2. **VPN:** Builds an encrypted tunnel between a user and a private network (Client VPN) or between two networks/clouds (Site-to-Site VPN).
3. **VDI:** Runs Windows or Linux desktops as virtual machines centrally—persistent (same machine each time) or non-persistent (fresh image per session)—so only display updates and inputs cross the wire

- **VPC:** Where do we host our applications and databases securely?
- **VPN:** How can employees securely connect to the company's private network?
- **VDI:** How can employees access a company-managed desktop from anywhere?

Let's understand them using a real-life banking company example.

## **1. Understand the concepts visually**

**1. VPC – Virtual Private Cloud**

![VPC](imgs/VPC.jpg)

Private cloud network

Imagine a secured office building where the company hosts its applications, servers and databases.

Example: AWS VPC containing Node.js servers and PostgreSQL.

**2. VPN – Virtual Private Network**

![VPC](imgs/VPN.jpg)

Secure connectivity

Imagine an encrypted private tunnel connecting your laptop to the company's network.

Example: Working from home and securely accessing internal IBM applications.

**3. VDI – Virtual Desktop Infrastructure**

![VDI](imgs/VDI.jpg)

Remote virtual computer

Imagine having a company computer running in a data center, which you operate through your personal laptop.

Example: Accessing a company-managed Windows desktop from home.


[VDI (virtual desktop infrastructure)](https://cloud.google.com/discover/what-is-virtual-desktop-infrastructure-vdi?hl=en)

## **2. Real-life example: Working for a bank**

Suppose you work as a Senior Software Developer at a banking company.

The company has:

- AWS infrastructure.
- Internal banking applications.
- Customer databases.
- Employee laptops.
- Remote employees and office employees.

Here's how each technology helps.

### **A. VPC – Where applications live**

The company creates an AWS VPC.

Inside that VPC:

| Component               | Purpose                          |
| ----------------------- | -------------------------------- |
| Public subnet           | ALB, internet-facing entry point |
| Private subnet          | Node.js application servers      |
| Private database subnet | PostgreSQL database              |
| Security Groups         | Control network traffic          |

For example:

Your banking application runs inside a private subnet, and the PostgreSQL database is not directly accessible from the public internet.

**Remember:** VPC creates the private network boundary. It does not automatically provide employee access to that network.

### **B. VPN – How employees connect**

Suppose you are working from home.

1. You switch on your laptop.
2. You connect to your home Wi-Fi.
3. You launch the company's VPN client.
4. You authenticate using company credentials and possibly MFA.
5. VPN establishes an encrypted connection.
6. You can access authorized internal company resources.

For example:

- Internal employee portal.
- Internal Git repositories.
- Private application servers.
- Internal development environments.

**Remember:** VPN provides secure network connectivity. It doesn't provide you with a new Windows desktop.

### **C. VDI – How employees get a company desktop**

Suppose you have your personal laptop at home.

Your company doesn't want sensitive banking information stored on your personal laptop.

Instead:

1. You open the company's VDI application.
2. You authenticate.
3. A virtual Windows desktop starts on a company-managed server.
4. You see the Windows desktop on your laptop.
5. You open applications and work normally.

The important difference:

- Your personal laptop displays the desktop.
- The actual desktop OS and applications run remotely.
- Company data can remain in the centralized environment, subject to its configuration.

Examples of VDI solutions:

- Citrix Virtual Apps and Desktops
- Omnissa Horizon
- Amazon WorkSpaces
- Azure Virtual Desktop

## **3. Side-by-side comparison**

| Feature                   | VPC                   | VPN                           | VDI                            |
| ------------------------- | --------------------- | ----------------------------- | ------------------------------ |
| Full form                 | Virtual Private Cloud | Virtual Private Network       | Virtual Desktop Infrastructure |
| Main purpose              | Private network       | Secure connection             | Remote desktop                 |
| Provides                  | Network               | Encrypted tunnel              | Virtual computer               |
| Runs on                   | Cloud infrastructure  | Client device and VPN gateway | Central server                 |
| Provides Windows desktop? | No                    | No                            | Yes                            |
| Encrypts connection?      | Not inherently        | Yes                           | Depends on connection protocol |
| Example                   | AWS VPC               | Cisco AnyConnect              | Amazon WorkSpaces              |

## **4. How VPC + VPN + VDI work together**

**They usually complement rather than replace each other:**
- VPC + VPN: Put databases and app servers in a VPC, then use a VPN so engineers or on-prem offices can reach them privately.
- VPC + VDI + VPN: Host VDI desktops inside (or peering into) a VPC, optionally fronted by a VPN, so contractors use locked-down virtual machines without copying files onto personal laptops.

### VPC + VPN
**Secure network access**

![VPC + VPN](imgs/VPC%20+%20VPN.jpg)

Scenario: A bank hosts its banking application and PostgreSQL database inside AWS.

**Architecture:**
```
Employee laptop / Office network
             |
            VPN
             |
          Internet
             |
        AWS VPN Gateway
             |
          AWS VPC
             |
       +-----+------+
       |            |
    EC2 App       RDS DB
    Server       PostgreSQL
```

**How it works:**
1. Employee connects to the corporate VPN.
2. VPN establishes secure connectivity to AWS.
3. Employee accesses authorized private resources.
4. Application servers communicate with the database.
Use case: Developers, administrators and office networks need private access to AWS resources.

### 2. VPC + VDI + VPN
**Secure remote desktop**

![VPC + VDI + VPN](imgs/VPC%20+%20VPN%20+%20VDI.png)

Scenario: A bank hires contractors who need access to internal banking applications, but the bank doesn't want customer data downloaded onto their personal laptops.

**Architecture:**
```
Contractor laptop
       |
      VPN
       |
    Internet
       |
  AWS VPN Gateway
       |
     AWS VPC
       |
  +----------------+
  | VDI Servers    |
  | Virtual Windows|
  | Desktops       |
  +----------------+
       |
  Internal Applications
       |
  PostgreSQL Database
```

**How it works:**
1. Contractor connects through VPN.
2. Contractor authenticates.
3. Contractor opens their assigned virtual desktop.
4. The desktop runs inside the AWS VPC.
5. The virtual desktop accesses internal banking applications.
6. Data can remain within the managed environment, subject to clipboard, download and other security policies.

Use case: Contractors, outsourced employees and support teams working with sensitive company data.

**Final takeaway:**
- VPC + VPN = Securely connect to private cloud resources.
- VPC + VDI + VPN = Securely connect and work through a managed virtual desktop.
- VPC + VDI without endpoint VPN = Modern alternative using a secure VDI gateway.
All three are valid enterprise architectures.

### **What's the actual difference?**

| Dimension              | VPC + VPN                        | VPC + VDI + VPN                 |
| ---------------------- | -------------------------------- | ------------------------------- |
| Main objective         | Private network access           | Controlled remote desktop       |
| VPN                    | Yes                              | Yes, in this architecture       |
| VDI                    | No                               | Yes                             |
| Where applications run | AWS VPC                          | AWS VPC                         |
| Where employee works   | Local laptop                     | Remote virtual desktop          |
| Endpoint data exposure | Depends on local access controls | Can be more tightly controlled  |
| Typical users          | Developers, IT administrators    | Contractors, banking operations |


This is where things become interesting.

### A company can use all three technologies together.

![Securing Remote Worker Environment using AWS](../AWS/imgs/Securing%20Remote%20Worker%20Environment%20using%20AWS.png)

Imagine this workflow:

1. You are at home using your personal laptop.
2. You connect to the company using VPN.
3. You authenticate and access the VDI portal.
4. The company provides your virtual Windows desktop.
5. Your virtual desktop accesses authorized applications hosted inside the VPC.
6. Those applications communicate with databases inside private subnets.

Understand the flow
1. Remote employee: You use your personal laptop from home.
2. VPN: You establish an encrypted connection to the company network.
3. VDI access: You authenticate and open the company's virtual desktop.
4. VPC: The VDI servers run inside the private cloud network.
5. Company resources: Your virtual desktop accesses authorized applications and databases inside the VPC.

Notice how each technology has a different responsibility:

- VPC protects and organizes the cloud network.
- VPN securely connects the employee's device or network.
- VDI provides the remote working desktop.

| Technology | Real-life responsibility           |
| ---------- | ---------------------------------- |
| VPC        | Provides the private environment   |
| VPN        | Provides the secure connection     |
| VDI        | Provides the remote company desktop |

## **5. One important distinction: VPN vs VDI**

People often confuse these two.

Imagine you are working from home.

**VPN**

![VPN](imgs/VPN%20-%20working%20from%20home.jpg)

You use your own laptop's Windows operating system and securely connect to the company network.

**VDI**

![VDI](imgs/VDI%20-%20Windows%20365.png)

You use a remote company's Windows operating system displayed on your laptop.

You can also use VDI without a traditional user-device VPN. For example, a VDI service can provide secure access through its own gateway and authentication mechanisms.

## **6. Do you always need a VPN?**

**You do not necessarily need a VPN to access Microsoft 365 or a cloud-hosted virtual desktop.**

This is an important distinction in modern enterprise architecture.

First, let's separate two things:

1. **Microsoft 365** – Cloud-based productivity applications.
2. **VDI / Cloud PC** – A remotely hosted Windows desktop.

They are not the same thing.

### **A. Accessing Microsoft 365 without VPN**

![Microsoft 365](imgs/Microsoft%20365.jpg)

For example, you open:

- Outlook
- Microsoft Teams
- SharePoint
- OneDrive
- Word Online
- Excel Online

You can access these through the internet.

Typical connection:

```plaintext
Your laptop
     |
Internet
     |
Microsoft Entra ID authentication
     |
Microsoft 365 cloud services
```

No traditional VPN is necessarily required.

Your company might still enforce MFA, device compliance, Conditional Access or other security policies.

### **B. Accessing a virtual desktop without VPN**

![Microsoft 365 without VPN](imgs/virtual%20desktop%20without%20VPN.png)

[Windows App to connect to devices and apps](https://learn.microsoft.com/en-us/windows-app/get-started-connect-devices-desktops-apps?tabs=windows-avd%2Cwindows-w365%2Cwindows-devbox%2Cmacos-rds%2Cwindows-pc&pivots=azure-virtual-desktop)

For example, Microsoft offers Azure Virtual Desktop and Windows 365.

You can connect to your Cloud PC over the internet.

Typical architecture:

```plaintext
Your personal laptop
        |
Internet / HTTPS
        |
Microsoft identity and connection services
        |
Your hosted Windows desktop
        |
Company applications and resources
```

The connection is secured by the platform; a traditional VPN on your laptop isn't inherently necessary.

[Windows 365 Architecture](https://learn.microsoft.com/pl-pl/windows-365/enterprise/architecture)

### **C. When do you actually need VPN?**

| Scenario                                                     | VPN required?                               |
| ------------------------------------------------------------ | ------------------------------------------- |
| Microsoft Outlook 365                                        | Usually no                                  |
| Microsoft Teams                                              | Usually no                                  |
| SharePoint Online                                            | Usually no                                  |
| OneDrive                                                     | Usually no                                  |
| Windows 365 Cloud PC                                         | Usually no                                  |
| Azure Virtual Desktop                                        | Usually no                                  |
| Internal application accessible only through private network | Often yes                                   |
| Private AWS EC2 server                                       | Depends on connectivity architecture        |
| Private PostgreSQL database                                  | Requires an authorized private network path |

### **D. How this relates to VPC + VPN + VDI**

The earlier architecture was one possible enterprise setup, not a mandatory architecture.

There are two common patterns:

**Architecture A: Traditional VPN-based access**

```plaintext
Employee laptop
      |
     VPN
      |
Corporate VPC / Private network
      |
VDI + Internal applications
```

**Architecture B: Modern cloud-hosted desktop**

```plaintext
Employee laptop
      |
Internet + Identity authentication
      |
Cloud VDI / Windows 365
      |
Authorized company resources
```

Traditional endpoint VPN not required.

**The key takeaway:** VPN is a network connectivity solution, not a mandatory prerequisite for VDI or Microsoft 365. Modern cloud platforms can securely authenticate users and deliver applications and desktops directly over the internet.

This is one reason why enterprises are increasingly adopting Zero Trust architecture instead of relying exclusively on traditional VPN-based access.

## **7. Modern cloud VDI vs VPC + VPN + VDI**

**Modern cloud-based VDI does not necessarily require VPN, but VPC + VPN + VDI can absolutely be used together.**

The choice depends on how the company designs its network and security architecture.

### **A. Two possible enterprise architectures**

#### **Architecture A: Modern cloud VDI (without traditional VPN)**

![Modern cloud VDI (without traditional VPN)](imgs/Modern%20cloud%20VDI%20(without%20traditional%20VPN).png)

VPN not required.

Example: Microsoft Windows 365 or Azure Virtual Desktop.

Flow:

1. Employee opens a VDI client/browser.
2. Connects through the internet.
3. Authenticates through Microsoft Entra ID.
4. Microsoft provides the remote desktop.
5. The desktop accesses authorized company resources.

Here, a traditional VPN client on the employee's laptop is not necessary.

#### **Architecture B: VPC + VPN + VDI**

![VPC + VPN + VDI](imgs/VPC%20+%20VPN%20+%20VDI.png)

All three technologies together.

Example: A bank hosts its own VDI infrastructure inside AWS.

Flow:

1. Employee connects to the company VPN.
2. VPN establishes private network connectivity to AWS VPC.
3. Employee accesses the VDI environment.
4. VDI runs on virtual machines inside private subnets.
5. VDI accesses internal banking applications and databases.

Here, all three technologies work together.

### **B. Comparison**

| Feature                     | Modern Cloud VDI                | Traditional VDI in VPC  |
| --------------------------- | ------------------------------- | ----------------------- |
| VDI hosted centrally        | Yes                             | Yes                     |
| VPC required                | Not necessarily                 | Yes, in this example    |
| Traditional VPN required    | No                              | Often                   |
| Identity authentication     | Yes                             | Yes                     |
| Private applications access | Through configured connectivity | Through private network |
| Example                     | Windows 365                     | Self-hosted AWS VDI     |

### **C. What should you remember?**

Think of these as independent building blocks:

- **VPC:** Where your cloud infrastructure lives.
- **VPN:** How you establish private network connectivity.
- **VDI:** Where your remote desktop runs.

They are not competing technologies.

One important nuance: Even modern cloud VDI can connect to private resources through VPNs, private network connections, or other secure networking arrangements. Sometimes the VPN connects the cloud VDI environment to the corporate network rather than connecting the employee's laptop.

**My recommendation for your AWS learning:** Understand both architectures. The first represents modern managed cloud desktop services; the second represents an enterprise that operates its own VDI infrastructure inside a private AWS VPC.

## **8. Interview-ready explanation**

If someone asks you in an interview:

**What is the difference between VPC, VPN and VDI?**

You can answer:

> VPC is a logically isolated network in a cloud environment where organizations deploy applications, servers and databases.
>
> VPN provides encrypted connectivity between remote users or networks and private corporate resources.
>
> VDI provides centralized virtual desktops hosted on servers, allowing employees to access a company-managed desktop remotely.
>
> These technologies can work together in enterprise architecture to provide secure infrastructure, connectivity and remote working environments.

**My suggestion:** Learn these three alongside AWS VPC, subnets, route tables, security groups, Client VPN and Amazon WorkSpaces. Together, they give you a strong understanding of enterprise network and remote-access architecture.
