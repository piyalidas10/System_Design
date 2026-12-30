# **1. Working from home – VPN connection**

Imagine you are an employee working from home. You want to access the company's internal employee portal (w3), source code repository, internal applications and databases.

![Remote Access VPN](imgs/Remote%20Access%20VPN.jpg)

## **Remote employee connectivity**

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

## **Complete network flow**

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

## **What happens technically behind each step?**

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

### **Important concepts**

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
