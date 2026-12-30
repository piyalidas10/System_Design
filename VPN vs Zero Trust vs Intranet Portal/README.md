# **VPN vs Zero Trust vs Intranet Portal**

## **1. IBM w3 – an internal intranet and digital workplace portal**

IBM w3 is IBM's internal intranet and digital workplace portal for employees and authorized contractors. It sits behind the company network and single sign-on (w3id). An overview of its modernized setup is available in the IBM CIO w3 case study.

**What you can do on w3**

- **Search & directory:** Integrated search and a People directory.
- **News & updates:** Curated internal news feeds and customizable notifications.
- **Apps & access:** App license management and SSO entry points to internal tools.
- **Support & AI:** An IT Support hub featuring AskIT and the AskIBM generative AI assistant.

**Sign-in & external alternatives**

- **Employees (w3id):** Access to w3 itself typically requires being on IBM's internal network or VPN and authenticating with a w3id (passkey, IBM Verify, or password).
- **External/public accounts:** If you're outside IBM and just need account or portal access, use My IBM (or My IBM - India) for IBMid/account settings, or IBM Cloud for cloud resources.

## **2. Other companies' internal intranets and digital workplace portals**

Most large enterprises build or brand their own internal digital workplace hubs similar to IBM w3. These portals act as a "digital front door" for employees and contractors, sitting behind single sign-on (SSO) and VPN/Zero-Trust networks to house HR tools, directories, internal news and IT support.

**Notable corporate intranets & portals**

- **Google — Moma:** Google's internal intranet and unified search engine that connects employee directories, internal documentation, project wikis and company news.
- **Microsoft — MSW (MicrosoftWeb):** Microsoft's primary internal portal for company news, HR policies, campus info and tool navigation, heavily integrated with Microsoft 365 and Viva.
- **Accenture — Accenture Portal / MyConcerto:** A centralized digital workplace portal alongside myNav and MyConcerto, giving employees and contractors access to staffing, time-reporting (myTE), learning and internal communications.
- **Tata Consultancy Services (TCS) — Ultimatix:** Handles attendance, leave, payroll, project allocation, learning (iON/Fresco Play) and IT helpdesks for TCS associates.
- **Infosys — Sparsh:** Infosys's core intranet portal for internal announcements, employee services, policies, and links to operational tools like Lex (learning) and InfyMe.
- **Wipro — myWipro:** Wipro's centralized employee portal for HR workflows, timesheets, internal communications and support tickets.
- **Walmart — OneWalmart:** A portal serving both corporate staff and frontline retail associates with schedules, benefits, paystubs and operational guides.
- **Shell — The Hub:** Shell's global intranet designed for internal comms, knowledge sharing and workplace tools.
- **DBS Bank — iDBS:** Features an internal app-store experience where employees can browse, rate and request access to workplace software and support guides.

**Common features across these portals**

- **Unified search & people directory:** Looking up reporting lines, skills and contact details across hundreds of thousands of staff.
- **SSO app launchers:** One-click access to SaaS tools (like Workday, SAP SuccessFactors, ServiceNow or Concur) without logging in repeatedly.
- **Role-based access:** Separate permission tiers so authorized contractors and vendors see only relevant project tools, while full-time staff see payroll and benefits.
- **AI assistants:** Internal generative AI bots (similar to IBM's AskIBM) trained on company policies and IT troubleshooting docs.

## **3. Example: Cognizant – OneCognizant (1C)**

OneCognizant (1C) is Cognizant's primary internal intranet and digital workplace portal for employees (associates) and authorized contractors. It serves as a centralized, app-store-style hub sitting behind single sign-on (SSO) and Zero-Trust security (Zscaler).

**Key features of OneCognizant (1C)**

- **App-store interface:** Works like an internal app marketplace where associates search for and launch specific "micro-apps" (such as TruTime, ESA or PeopleSoft) rather than navigating deep menus.
- **Time & attendance:** Houses TruTime (daily work hours) and ESA (Enterprise Systems Architecture) for project-level timesheets, leave requests and billing allocation.
- **HR & payroll:** Single sign-on access to PeopleSoft / HCM for payslips, tax declarations, benefits and personal profile updates, alongside Relo for relocation services.
- **Learning & upskilling:** Connects to Cognizant Academy and Udemy Business for mandatory compliance training and role-based certifications.
- **IT & workplace support:** Includes GSD (Global Service Desk) for raising IT tickets, requesting software access and managing hardware assets.
- **Pre-joining & onboarding:** New hires and interns use a dedicated pre-boarding view of OneCognizant to accept offer letters and submit background verification (BGV) documents before day one.

**Access & security**

- **Authentication:** Associates sign in using their Cognizant Associate ID / corporate email and Microsoft Authenticator multi-factor authentication (MFA), routed through Zscaler.
- **Contractor access:** Authorized contractors receive a dedicated contractor ID with restricted role-based access, limiting visibility to project-specific apps, timesheets and IT support while hiding full-time employee benefits.

## **4. Are these portals VPNs?**

No. These portals are not VPNs. They are internal web applications (intranets) that sit behind a VPN or Zero-Trust security layer.

Think of it like a secure office building:

- The **VPN / Zero-Trust tool** (like Cisco AnyConnect or Zscaler) is the security badge and locked front gate that encrypts your internet connection and proves you are on an authorized device.
- The **Intranet Portal** (like IBM w3, OneCognizant or TCS Ultimatix) is the lobby and workspace inside the building where you actually find your desk, tools and HR forms.

## **5. VPN vs Zero Trust vs Intranet Portal**

These are three different things, although they work together.

**1. VPN (Virtual Private Network)**

Provides a secure connection to an organization's private network.

A virtual private network (VPN) creates an encrypted "tunnel" over a public network like the internet so your traffic stays private and your real IP address is masked. Instead of sending data straight from your device to a website or office server, it routes through a VPN server first—helping protect you on public Wi-Fi and letting remote workers reach internal networks.

Examples: Cisco AnyConnect, FortiClient, GlobalProtect.

**2. Zero Trust Network Access (ZTNA)**

![Zero Trust Network Access](imgs/Zero%20Trust%20Network%20Access.png)

Verifies the user, device and access permissions before allowing access to specific applications.

Examples: Zscaler Private Access (ZPA), Cloudflare Zero Trust.

**3. Intranet / Digital Workplace Portal**

Provides employees access to HR, payroll, timesheets, learning, IT support and company applications.

Examples: IBM w3, Cognizant OneCognizant, TCS Ultimatix.

## **6. Real-world company comparison**

| Company   | Security / Network access       | Employee portal  |
| --------- | ------------------------------- | ---------------- |
| IBM       | IBM VPN / Zero Trust            | IBM w3           |
| Cognizant | Zscaler                         | OneCognizant     |
| TCS       | Corporate VPN / security access | Ultimatix        |
| Infosys   | Corporate VPN / security access | Sparsh           |
| Accenture | Corporate security / Zero Trust | Accenture Portal |

*These are illustrative associations, not a definitive inventory of each company's current security products.*

## **7. How they work together**

Consider yourself working remotely for Cognizant.

```plaintext
Your laptop (working from home)
        |
Zscaler / Secure Access
(verifies identity, device and access permissions)
        |
OneCognizant Portal (employee digital workplace)
        |
        +---- TruTime        (attendance)
        +---- PeopleSoft     (HR services)
        +---- Academy        (learning)
        +---- Service Desk   (IT support)
```

One important distinction: Zscaler is not itself necessarily a traditional VPN. Its ZTNA solution can provide application-specific access without putting your entire device on the corporate network.

**Remember this:**

- VPN = Secure network connection.
- ZTNA = Secure, identity-based application access.
- Intranet = Employee workspace and applications.

This distinction is particularly important when learning enterprise IT infrastructure and security architecture.
