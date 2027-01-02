# Traditional VPN vs Zero Trust: Controlling Employee Access

These two architectures show how companies control employee access to internal applications, networks, databases, and corporate resources.

The biggest difference:

- **Traditional VPN:** First connect to the corporate network, then access internal resources.
- **Zero Trust:** Verify the employee, device, and requested application before granting access. You don't necessarily need to join the corporate network.

```mermaid
flowchart LR
    subgraph T[Traditional VPN: network access]
        direction LR
        E1[Employee] --> V1[Join corporate network] --> R1[Access resources]
    end
    subgraph Z[Zero Trust: application access]
        direction LR
        E2[Employee] --> C2[Verify identity, device, app] --> R2[Access one application]
    end
```

---

## 1. Traditional architecture: Office LAN + VPN

There are two ways employees access company resources.

### A. Employee working inside the office

```mermaid
flowchart TD
    L[Employee laptop] --> W[Corporate Wi-Fi / Ethernet]
    W --> LAN[Office LAN]
    LAN --> FW[Corporate firewall]
    FW --> IN[Internal network]
    IN --> W3[IBM w3]
    IN --> APPS[Internal apps]
    W3 --> DB[(Database)]
    APPS --> AS[Application servers]
```

When an employee enters the office:

1. The laptop connects to corporate Wi-Fi or Ethernet.
2. The laptop receives an internal network connection.
3. Corporate network policies control access.
4. The employee authenticates using corporate SSO (for example, w3id).
5. The employee accesses authorized internal applications.

### B. Employee working remotely

```mermaid
flowchart TD
    L[Employee laptop - home] --> I[Internet]
    I --> VC[VPN client]
    VC ==>|Encrypted VPN tunnel| GW[Corporate VPN gateway]
    GW --> FW[Corporate firewall]
    FW --> IN[Internal network]
    IN --> W3[IBM w3]
    IN --> APPS[Internal apps]
```

Examples of VPN technologies:

- Cisco AnyConnect
- FortiClient
- Palo Alto GlobalProtect
- OpenVPN

The VPN creates an **encrypted connection between the employee's device and the corporate network**.

---

## 2. Modern architecture: Zero Trust

Zero Trust follows this principle:

> **Never trust automatically, always verify.**

Even if an employee is physically inside the office, access is not automatically granted to every internal resource.

```mermaid
flowchart TD
    L[Employee laptop] --> I[Internet]
    I --> IDP[Identity provider<br/>SSO / MFA]
    IDP --> IC[Identity check]
    IC --> DH[Device health check]
    DH --> ZT[Zero Trust access controller]
    ZT --> AG[Application gateway]
    AG --> W3[IBM w3<br/>Authorized access]
    AG --> HR[HR portal<br/>Authorized access]
```

### What does Zero Trust verify?

| Security layer | What it checks |
| --- | --- |
| Identity | Is this a legitimate employee? |
| MFA | Has the employee completed additional authentication? |
| Device posture | Is the laptop managed, patched and compliant? |
| Application policy | Is the employee authorized for this application? |
| Context | Is the access request coming from an acceptable location or situation? |
| Continuous verification | Has the access risk changed during the session? |

### Request flow

```mermaid
sequenceDiagram
    participant E as Employee + device
    participant IDP as Identity provider (SSO/MFA)
    participant ZT as Zero Trust controller
    participant APP as Application (e.g. HR portal)

    E->>IDP: Sign in
    IDP-->>E: MFA challenge
    E->>IDP: MFA response
    IDP-->>ZT: Identity verified
    E->>ZT: Device posture report
    ZT->>ZT: Check app policy + context
    ZT->>APP: Allow this user to this app only
    APP-->>E: Access granted
    loop During the session
        ZT->>ZT: Re-evaluate risk
    end
```

### Technologies used in Zero Trust

| Technology | Purpose |
| --- | --- |
| Zscaler ZPA | Private application access |
| Cloudflare Access | Application-level access |
| Microsoft Entra ID | Identity and access management |
| Okta | Identity and SSO |
| CrowdStrike | Endpoint security and device posture |

---

## 3. Traditional VPN vs Zero Trust

| Feature | Traditional VPN | Zero Trust |
| --- | --- | --- |
| Main concept | Network access | Application access |
| Authentication | VPN + SSO | Identity + MFA |
| Device verification | Optional / separate | Integrated into access policies |
| Network visibility | Potentially broad | Application-specific |
| Internal network access | Often granted | Not automatically granted |
| Remote working | VPN required | VPN may not be required |
| Office working | Office LAN | Identity and device verification |
| Security approach | Network perimeter | Identity-centric |

```mermaid
flowchart LR
    subgraph VPN[Traditional VPN]
        U1[User] --> N1[Corporate network]
        N1 --> A1[App 1]
        N1 --> A2[App 2]
        N1 --> A3[App 3]
    end
    subgraph ZTNA[Zero Trust]
        U2[User] --> P[Policy check]
        P --> B1[App 1 only]
        P -.->|denied| B2[App 2]
        P -.->|denied| B3[App 3]
    end
```

With a VPN, once the user is on the network, many resources may be reachable. With Zero Trust, each application is a separate decision.

---

## 4. Real-life example: employee enters the office

Imagine you work at IBM.

**Traditional architecture**

- The laptop connects to office Wi-Fi.
- It gets corporate LAN connectivity.
- You log in using w3id.
- You access permitted internal systems.

**Zero Trust architecture**

- The laptop connects to Wi-Fi.
- Identity is verified.
- Device compliance is checked.
- Access is granted per application.

> **Important:** Entering the office building does not necessarily trigger a VPN connection.
>
> In traditional environments, office Wi-Fi or Ethernet provides internal network connectivity, so a remote-access VPN is usually unnecessary.
>
> In modern environments, a ZTNA agent or secure access client can operate continuously, whether the employee is at home, in the office, or travelling.

---

## 5. Can companies combine both architectures?

Yes. This is a **hybrid architecture**.

```mermaid
flowchart TD
    EMP[Employees] --> OFF[Office]
    EMP --> REM[Remote]
    OFF --> LAN[Office LAN]
    REM --> NET[Internet]
    NET --> VZ[VPN / ZTNA]
    LAN --> IDP
    VZ --> IDP[Identity provider<br/>SSO / MFA]
    IDP --> POL[Access policies]
    POL --> RES[Corporate resources]
    RES --> W3[IBM w3]
    RES --> HR[HR portal]
    RES --> BANK[Banking apps]
```

For example:

- Legacy applications may still require VPN.
- Modern web applications may use ZTNA.
- SSO can provide a common login experience.
- Device management and endpoint security apply across both environments.

---

## 6. Key takeaway

Understand **VPN as network-level access** and **ZTNA as application-level access**. This distinction is fundamental to modern enterprise security architecture.
