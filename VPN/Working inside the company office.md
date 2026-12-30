# **2. Working inside the company office – without remote VPN**

Now imagine you enter an IBM office with your company laptop.

The company already has a managed internal network. Your laptop connects to that network through corporate Wi-Fi or Ethernet.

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
