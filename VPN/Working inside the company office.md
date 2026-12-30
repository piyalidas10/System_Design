# **2. Working inside the company office – without remote VPN**

Now imagine you enter an IBM office with your company laptop.

The company already has a managed internal network. Your laptop connects to that network through corporate Wi-Fi or Ethernet.

> Some companies configure automatic corporate Wi-Fi connection using device certificates and enterprise authentication.

**For example:**
1. Your company laptop already has a corporate Wi-Fi profile configured.
2. You enter the office and your laptop detects the corporate Wi-Fi SSID.
3. Windows automatically connects to the saved network.
4. The laptop presents its device certificate or authenticates using configured credentials.
5. The corporate network validates the device through 802.1X / RADIUS.
6. DHCP assigns an internal IP address.
7. Network access policies determine which resources you can reach.

> Entering an office building does not automatically mean that your VPN connects. In many enterprise setups, the opposite happens: your VPN disconnects because you are already inside the trusted corporate network.

**Here is what happens:**
1. You enter the office.
2. Your laptop detects the corporate Wi-Fi network.
3. Your laptop authenticates using an enterprise-managed certificate or corporate credentials.
4. The Wi-Fi infrastructure verifies your device and identity.
5. Your laptop receives access to the permitted corporate network.
6. You open IBM w3.
7. SSO authenticates you and grants access to authorized applications.
Notice that you may not need a VPN at all.

> **This is commonly implemented using IEEE 802.1X authentication, EAP and RADIUS-based network access control.**

## **Step-by-step process**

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


## **How does the laptop know it has entered the office?**
This is the most important part.

**The laptop can identify whether it is on a trusted corporate network using mechanisms such as:**
- Corporate Wi-Fi SSID.
- Internal DNS server addresses.
- Corporate DNS suffix.
- Internal network connectivity.
- Digital certificates.
- Trusted Network Detection (TND).

**For example:**

![Laptop network detection](imgs/Laptop%20network%20detection.png)

## **Important technologies to learn**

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

## **One final distinction**

There are two different enterprise architectures:

- **Traditional architecture:** Office LAN + remote-access VPN.
- **Modern Zero Trust architecture:** Identity + device verification + application-specific access, potentially without a traditional VPN.

For example, a company might use Zscaler ZPA so employees can access an internal application without connecting their entire laptop to the corporate network.

**My recommendation:** Learn these four technologies together: VPN, ZTNA, 802.1X and SSO. They will give you a solid foundation for understanding how IBM, Cognizant, TCS and other large enterprises secure employee access.


## **Home vs office: final comparison**

| Feature        | Working from home                              | Working in office                 |
| -------------- | ---------------------------------------------- | --------------------------------- |
| Internet       | Home ISP                                       | Corporate network                 |
| Connection     | Home Wi-Fi                                     | Corporate Wi-Fi / Ethernet        |
| Authentication | VPN + MFA                                      | 802.1X / device authentication    |
| IP address     | VPN virtual IP                                 | Corporate internal IP             |
| VPN            | Usually required for traditional remote access | Usually unnecessary               |
| Security       | VPN gateway + firewall + policies              | NAC + firewall + network policies |
| Internal apps  | Through VPN or ZTNA                            | Through corporate network or ZTNA |

## **One more important enterprise concept: VPN vs ZTNA**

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