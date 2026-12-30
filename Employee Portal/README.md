# **1. List of major companies: Employee portals and security/network access**

Below is a reference list of major IT companies, consulting firms, banks and multinational corporations, comparing their employee digital workplace portals with their network security/access solutions.

One important point: **Employee portal names are often publicly known, but the exact VPN, ZTNA and endpoint security products used internally may vary by country, business unit, employee type and project.** I have marked uncertain combinations rather than assuming every company uses a particular VPN.

## **A. IT services and consulting companies**

| Company        | Employee portal / digital workplace           | Security / network access                                  |
| -------------- | --------------------------------------------- | ---------------------------------------------------------- |
| IBM            | **w3** (yourIBM)                              | IBM VPN / enterprise identity and access controls          |
| Cognizant      | **OneCognizant (1C)**                         | Zscaler / corporate secure access                          |
| TCS            | **Ultimatix**                                 | Corporate VPN / enterprise network security                |
| Infosys        | **InfyMe / Sparsh**                           | Corporate VPN / enterprise security                        |
| Wipro          | **The Dot**                                   | Zscaler / corporate security access                        |
| Accenture      | **Portal / Accenture employee workplace**     | Enterprise VPN / Zscaler and other secure access solutions |
| Capgemini      | Internal employee portal / digital workplace  | Enterprise VPN / ZTNA                                      |
| HCLTech        | Employee portal / MyHCL                       | Corporate VPN / enterprise security                        |
| Tech Mahindra  | Employee self-service / internal portal       | Corporate VPN / enterprise security                        |
| LTIMindtree    | Employee digital workplace                    | Corporate VPN / enterprise security                        |
| DXC Technology | Employee portal / digital workplace           | Enterprise VPN / secure remote access                      |
| Deloitte       | Deloitte employee workplace / internal portal | Enterprise VPN / Zero Trust                                |
| PwC            | PwC internal network / digital workplace      | Enterprise VPN / secure access                             |
| EY             | EY employee digital workplace                 | Enterprise VPN / Zero Trust                                |
| KPMG           | KPMG employee intranet                        | Enterprise VPN / secure access                             |

## **B. Banking and financial companies**

| Company        | Employee portal / workplace       | Security / network access      |
| -------------- | --------------------------------- | ------------------------------ |
| JPMorgan Chase | Internal employee workplace       | Enterprise VPN / ZTNA          |
| Goldman Sachs  | Internal employee workplace       | Enterprise secure access       |
| Morgan Stanley | Internal employee workplace       | Enterprise VPN / ZTNA          |
| HSBC           | Internal employee workplace       | Enterprise VPN / Zero Trust    |
| Barclays       | Internal employee workplace       | Enterprise secure access       |
| Deutsche Bank  | Internal employee workplace       | Enterprise VPN / ZTNA          |
| Citi           | Internal employee workplace       | Enterprise VPN / secure access |
| Wells Fargo    | Internal employee workplace       | Enterprise VPN / Zero Trust    |
| DBS Bank       | iDBS / internal digital workplace | Enterprise security access     |

## **C. Technology and product companies**

| Company    | Employee portal / workplace                            | Security / network access                                |
| ---------- | ------------------------------------------------------ | -------------------------------------------------------- |
| Google     | Moma (internal intranet)                               | Google enterprise identity / BeyondCorp-style Zero Trust |
| Microsoft  | Internal employee workplace                            | Microsoft Entra / enterprise access controls             |
| Amazon     | Internal employee tools / A to Z for employee services | Corporate secure access                                  |
| Meta       | Internal employee workplace                            | Enterprise Zero Trust / secure access                    |
| Apple      | Internal employee workplace                            | Enterprise secure access                                 |
| Cisco      | Internal employee workplace                            | Cisco Secure Client / enterprise security                |
| Oracle     | Internal employee workplace                            | Enterprise VPN / secure access                           |
| Salesforce | Internal employee workplace                            | Enterprise identity / secure access                      |
| Adobe      | Internal employee workplace                            | Enterprise VPN / Zero Trust                              |

**Important:** Some entries above describe internal workplace systems without a reliably established public-facing product name. They should not be treated as confirmed portal brand names.

### **Some portal names with public documentation**

- IBM w3: [IBM intranet overview](https://media.nngroup.com/media/reports/free/Intranet_Design_Annual_2017.pdf#page=243).
- Infosys Sparsh: [Infosys sustainability report](https://www.infosys.com/sustainability/documents/infosys-sustainability-report-0809.pdf#page=12). Infosys has also introduced InfyMe as a modern employee experience portal.
- TCS Ultimatix: [TCS platform reference](https://effquo.com/company/nse-tcs).
- Wipro The Dot: This is a more recent employee experience platform name.

# **2. How does VPN automatically connect when you enter a company's building?**

This is an interesting enterprise networking concept.

First, one correction:

**Entering an office building does not automatically mean that your VPN connects. In many enterprise setups, the opposite happens: your VPN disconnects because you are already inside the trusted corporate network.**

Let's understand both scenarios.

## **Scenario A: You enter the office and connect to corporate Wi-Fi**

Imagine you work at IBM.

![Connect to corporate Wi-Fi](../VPN/imgs/Connect%20to%20corporate%20Wi-Fi.jpg)

Here is what happens:

1. You enter the office.
2. Your laptop detects the corporate Wi-Fi network.
3. Your laptop authenticates using an enterprise-managed certificate or corporate credentials.
4. The Wi-Fi infrastructure verifies your device and identity.
5. Your laptop receives access to the permitted corporate network.
6. You open IBM w3.
7. SSO authenticates you and grants access to authorized applications.

Notice that **you may not need a VPN at all**.

This is commonly implemented using IEEE 802.1X authentication, EAP and RADIUS-based network access control.

## **Scenario B: You are working from home**

The process is different:

1. You turn on your company laptop.
2. The VPN client starts automatically.
3. The laptop authenticates using a device certificate, user credentials or other approved authentication.
4. An encrypted VPN tunnel is established to the company's VPN gateway.
5. You can access the internal resources permitted by your company.

Examples of VPN clients include:

- Cisco Secure Client (formerly AnyConnect)
- FortiClient
- Palo Alto GlobalProtect
- Check Point VPN

Microsoft documents how Always On VPN can establish connections automatically and use trusted-network detection.

## **Scenario C: How does the laptop know it has entered the office?**

This is the most important part.

The laptop can identify whether it is on a trusted corporate network using mechanisms such as:

- Corporate Wi-Fi SSID.
- Internal DNS server addresses.
- Corporate DNS suffix.
- Internal network connectivity.
- Digital certificates.
- Trusted Network Detection (TND).

For example:

![Laptop network detection](../VPN/imgs/Laptop%20network%20detection.png)

```plaintext
Company-managed laptop
(VPN client + network detection policies)
        |
        +---- Home network   -> Untrusted -> VPN automatically connects
        |
        +---- Office network -> Trusted   -> VPN may disconnect or remain inactive
```

Cisco's Trusted Network Detection, for example, can identify trusted networks through DNS domains, DNS servers and internal HTTPS certificate validation.

## **3. Complete picture: Home vs Office**

## **Working from home**

```plaintext
Company laptop
      |
VPN Client (automatic connection)
      |
Corporate VPN Gateway (encrypted tunnel)
      |
Internal applications (w3 / HR / IT / Project tools)
```

## **Working from office**

```plaintext
Company laptop
      |
Corporate Wi-Fi / Ethernet (802.1X authentication)
      |
Corporate LAN (trusted network, subject to access policies)
      |
Internal applications (w3 / HR / IT / Project tools)
```

## **4. Important technologies to learn**

Since you're learning enterprise architecture, these are useful concepts to understand:

| Technology                | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| VPN                       | Encrypted remote network connectivity     |
| ZTNA                      | Secure application-specific access        |
| 802.1X                    | Network authentication                    |
| RADIUS                    | Centralized network authentication        |
| EAP-TLS                   | Certificate-based authentication          |
| Active Directory          | Enterprise identity and device management |
| Microsoft Entra ID        | Cloud identity and access management      |
| SSO                       | Single Sign-On                            |
| MFA                       | Multi-factor authentication               |
| NAC                       | Network Access Control                    |
| Always On VPN             | Automatically managed VPN connectivity    |
| Trusted Network Detection | Detects trusted corporate networks        |

## **5. One final distinction**

There are two different enterprise architectures:

- **Traditional architecture:** Office LAN + remote-access VPN.
- **Modern Zero Trust architecture:** Identity + device verification + application-specific access, potentially without a traditional VPN.

For example, a company might use Zscaler ZPA so employees can access an internal application without connecting their entire laptop to the corporate network.

**My recommendation:** Learn these four technologies together: VPN, ZTNA, 802.1X and SSO. They will give you a solid foundation for understanding how IBM, Cognizant, TCS and other large enterprises secure employee access.

# **3. Employee Portal – how it connects from the office and from home**

## **3.1 What is an Employee Portal?**

An **Employee Portal** is a company's private digital workplace where employees access their work-related applications, information, services and resources from one central location.

Think of it as a company's internal version of a website like Google or Amazon, but designed exclusively for employees.

For example, imagine you work remotely or from the office at Cognizant.

**Cognizant – Employee Digital Workplace**

![Employee Intranet](../VPN/imgs/Employee%20Intranet.jpg)

- **TruTime:** Attendance and timesheets
- **PeopleSoft:** HR and employee records
- **Academy:** Training and certifications
- **Service Desk:** IT support and incidents

*Illustrative employee portal layout, not an actual Cognizant screenshot.*

### **Why does a company need an employee portal?**

Without a central portal, employees would need to remember separate URLs for:

- Attendance management.
- Salary slips and tax documents.
- Leave applications.
- HR information.
- Training courses.
- IT support.
- Internal announcements.
- Project-related applications.

An employee portal brings these services together.

**Important distinction:** The portal is not necessarily where all these applications run. It often provides links, dashboards and single sign-on (SSO) to applications hosted on different servers.

For example:

`Employee Portal → TruTime → Attendance Application`

`Employee Portal → PeopleSoft → HR Application`

## **3.2 How does the employee portal connect inside the company's building and from home?**

This is the interesting part.

The employee portal does not automatically connect simply because you enter the office building.

Instead, the company has designed its network so that employees connecting through its office network can reach internal resources using approved network and identity controls.

![employee portal connect inside the company's building and from home](./Secure%20Employee%20Portal%20Access%20Paths.png)


There are two different scenarios.

### **Scenario A: Employee working inside the office**

Imagine you enter a Cognizant office with your company laptop.

![Enter the company building](../VPN/imgs/Enter%20the%20company%20building.jpg)

**Step-by-step connection**

**Step 1: Connect to the corporate network**

Your laptop connects through either:

- Corporate Wi-Fi (enterprise wireless network).
- Wired Ethernet connection at your desk.

**Step 2: Network authentication**

The company's network checks whether your device and credentials are authorized.

Enterprise networks commonly use:

- WPA2/WPA3-Enterprise.
- 802.1X authentication.
- RADIUS authentication.
- Certificates.
- Active Directory or another identity provider.

For example, your company laptop might already have a device certificate installed.

**Step 3: Receive network access**

After successful authentication, the network provides your laptop with:

- An IP address.
- DNS configuration.
- Network access permissions.
- Access to permitted internal resources.

**Step 4: Open the employee portal**

You open the employee portal in Chrome:

`https://employee.company.com`

Your browser resolves the portal's DNS name and establishes an HTTPS connection to the portal.

**Step 5: Authenticate using SSO**

The portal may redirect you to the company's identity provider.

You authenticate using your corporate credentials, MFA or an already established session.

**Step 6: Access applications**

You can now access authorized applications such as attendance, HR and learning systems.

**Office network architecture**

```plaintext
Employee company laptop
        |
Corporate Wi-Fi / Ethernet
        |
Enterprise network authentication (802.1X / RADIUS / certificates)
        |
Corporate network (DNS, routing, firewalls, access policies)
        |
Employee Portal (HTTPS + SSO authentication)
        |
        +---- TruTime
        +---- PeopleSoft
        +---- Academy
        +---- Service Desk
```

Notice that there are two separate authentication activities:

1. Network authentication: Can this laptop connect to the corporate network?
2. Application authentication: Is this employee authorized to use the portal and its applications?

They are related, but they are not the same thing.

### **Scenario B: Employee working from home**

Now imagine you are working remotely using your Cognizant company laptop.

![Wi-Fi or Internet](../VPN/imgs/Wi-Fi%20or%20Internet.jpg)

At home, you are not connected to the company's internal office network.

You are connected to your home Wi-Fi, which uses your home broadband connection.

So how do you access the same employee portal?

**Step-by-step connection**

**Step 1: Connect to home Wi-Fi**

Your company laptop connects to your home router.

```plaintext
Company Laptop
      |
   Home Wi-Fi
      |
  Home Router
      |
 Internet
```

**Step 2: Secure access software starts**

Your company laptop may already have enterprise security software installed, such as Zscaler Client Connector.

Depending on company configuration, it can start automatically when Windows starts.

It can check:

- Employee identity.
- Device identity.
- Device security posture.
- Access policies.
- Whether the requested application is permitted.

**Step 3: Secure connection to company resources**

Depending on the architecture, the company may use:

- Traditional VPN.
- ZTNA (Zero Trust Network Access).
- Secure Web Gateway (SWG).
- Identity-aware application access.

For example, with Zscaler ZTNA, your laptop can be granted access to a particular internal application without receiving unrestricted access to the entire corporate network.

**Step 4: Open the employee portal**

You open:

`https://employee.company.com`

Your browser establishes an HTTPS connection.

The identity provider checks your SSO session and any additional security requirements.

**Step 5: Access your applications**

After authorization, you can use the same employee services available to you in the office, subject to your permissions.

**Home network architecture**

```plaintext
Company laptop (Windows + company-managed security agent)
        |
Home Wi-Fi / Router
        |
Internet / ISP
        |
Enterprise secure access
(Zscaler / VPN / ZTNA, depending on company setup;
 identity + device verification + access policy)
        |
Corporate application environment
(application gateway / internal network / cloud applications)
        |
Employee Portal
(SSO -> TruTime, PeopleSoft, Academy, Service Desk)
```

*This is a conceptual architecture. A ZTNA deployment may connect directly to an application connector rather than route traffic through the corporate network.*

## **3.3 Office vs Home: What actually changes?**

| Item                | Inside office              | Working from home          |
| ------------------- | -------------------------- | -------------------------- |
| Internet/network    | Corporate Wi-Fi / Ethernet | Home Wi-Fi                 |
| Initial network     | Corporate LAN              | Home router + ISP          |
| Network security    | Office network controls    | VPN / ZTNA / secure access |
| Device verification | May be required            | May be required            |
| Employee login      | SSO                        | SSO                        |
| Employee portal     | Same portal                | Same portal                |
| TruTime             | Same application           | Same application           |
| HR services         | Same application           | Same application           |

**The key concept:** Your employee portal does not change when you move from office to home. What changes is the network path and the security checks used to reach it.

## **3.4 Why does it sometimes look like the portal connects automatically when you enter the office?**

This is usually because of three technologies working together.

### **A. Automatic corporate Wi-Fi connection**

Your company laptop has a corporate Wi-Fi profile configured by IT.

For example:

```plaintext
Company Laptop
      |
Detects corporate Wi-Fi
      |
Authenticates using device certificate
      |
Connects to corporate Wi-Fi
      |
Receives IP address and DNS
```

You don't necessarily need to enter your password every time.

### **B. Single Sign-On (SSO)**

Your company laptop may already have an authenticated Windows or browser session.

When you open the employee portal, the identity provider recognises your existing login session.

You may not need to enter your username and password again.

### **C. Intranet homepage configuration**

The company may configure the employee portal as:

- Your browser's homepage.
- A managed browser bookmark.
- A link in the Windows Start menu.
- A company application launcher.

This makes it appear that the portal opens automatically.

**Important:** Connecting to corporate Wi-Fi does not automatically mean you are logged into the employee portal. Network connectivity and application authentication are separate.

## **3.5 How does the company know you are inside its building?**

A simplified example:

![Connect to corporate Wi-Fi](../VPN/imgs/Connect%20to%20corporate%20Wi-Fi.jpg)

When your company laptop connects to the office Wi-Fi:

1. It detects the corporate Wi-Fi network.
2. It authenticates with the enterprise wireless infrastructure.
3. The wireless access point connects to the company's network.
4. Network infrastructure applies access policies.
5. Your laptop receives network configuration and can reach permitted internal resources.

The company can also use network location, device certificates and other signals to determine whether a device is connected through an office network.

However, **being physically inside the building is not necessarily enough**. Someone connecting through guest Wi-Fi may have no access to internal employee applications.

## **3.6 Real-world example: IBM vs Cognizant**

**IBM**

- Employee workplace: w3
- Identity: w3id / enterprise identity
- Network: Corporate network and approved remote-access solutions

**Cognizant**

- Employee workplace: OneCognizant
- Identity: Corporate identity / SSO
- Network: Corporate network and approved remote-access solutions

These are illustrative technology categories, not confirmation of every company's current internal configuration.

## **3.7 One more important distinction: Portal vs VPN vs ZTNA**

| Technology       | Actual responsibility                                |
| ---------------- | ---------------------------------------------------- |
| Employee Portal  | Provides access to employee services                 |
| Wi-Fi / Ethernet | Connects your laptop to a network                    |
| VPN              | Creates an encrypted connection to a private network |
| ZTNA             | Provides controlled access to specific applications  |
| SSO              | Authenticates employees across applications          |
| MFA              | Adds another identity verification factor            |
| EDR              | Monitors and protects the endpoint device            |
| DNS              | Resolves application names into IP addresses         |

Think of it this way:

- **Wi-Fi:** Gets you connected.
- **VPN/ZTNA:** Provides an approved path to company resources.
- **SSO:** Establishes who you are.
- **Employee Portal:** Gives you access to your employee services.

## **3.8 Complete picture: Office and remote working**

There are two entry paths to the same corporate applications:

```plaintext
 OFFICE EMPLOYEE                          REMOTE EMPLOYEE
        |                                        |
 Corporate Laptop                         Corporate Laptop
        |                                        |
 Corporate Wi-Fi                           Home Wi-Fi
        |                                        |
 Corporate LAN                               Internet
        |                                        |
        |                                  Zscaler / VPN
        |                                        |
        |                                  Secure Access
        |                                        |
        +--------------------+-------------------+
                             |
                             v
                     Identity Provider
                       (SSO / MFA)
                             |
                             v
                      Employee Portal
                             |
              +--------------+--------------+
              |              |              |
           TruTime       PeopleSoft       Academy
```

The diagram is simplified: in a real Zero Trust deployment, identity verification and application access policies can be enforced at multiple points.

**The most important takeaway:** Companies don't need to move their employee portal when employees move from office to home. They maintain the same applications and identity systems, while providing different secure network paths for office and remote employees.

This is also why an employee can log into OneCognizant or IBM w3 from home without physically entering the company's building.
