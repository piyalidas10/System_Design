# VPN, ZTNA, 802.1X and SSO: Enterprise Network Security Building Blocks

These four technologies are fundamental building blocks of enterprise network security. Companies such as IBM, TCS, Cognizant, Infosys and Accenture use combinations of them to control how employees connect to corporate networks, internal applications and enterprise resources.

This guide explains them with a real-world enterprise example.

---

## 1. Four important enterprise security technologies

| Technology | What it does | Purpose |
| --- | --- | --- |
| **VPN** (Virtual Private Network) | Creates an encrypted network connection between an employee's device and the company's private network | Secure remote network access |
| **ZTNA** (Zero Trust Network Access) | Gives access to specific applications after verifying the user's identity, device and access policies | Application-level secure access |
| **802.1X** (Network Access Control) | Authenticates a device or user before allowing access to a corporate wired or Wi-Fi network | Secure office network entry |
| **SSO** (Single Sign-On) | Lets employees log in once and access multiple authorized applications without re-entering credentials | Centralized authentication |

```mermaid
flowchart LR
    EMP[Employee] --> X[802.1X<br/>Join office network]
    EMP --> V[VPN<br/>Remote network access]
    EMP --> Z[ZTNA<br/>Per-application access]
    X --> S[SSO<br/>Log in once]
    V --> S
    Z --> S
    S --> APPS[Enterprise applications]
```

---

## 2. How they work together in a real company

Imagine you are an employee at IBM. You have:

- A company-issued laptop
- Corporate Wi-Fi
- An IBM employee identity (w3id)
- Access to internal applications
- Access to development environments

```mermaid
flowchart TD
    L[Company laptop] --> LOC{Where is the employee?}
    LOC -->|In the office| WIFI[Corporate Wi-Fi / LAN]
    WIFI --> DOT[802.1X + RADIUS<br/>device / user authentication]
    DOT --> NET[Corporate network]
    LOC -->|At home| MODE{Access model}
    MODE -->|Traditional| VPN[VPN gateway<br/>encrypted tunnel]
    MODE -->|Modern| ZTNA[ZTNA policy engine<br/>identity + device + policy]
    VPN --> NET
    NET --> IDP[Identity Provider<br/>SSO + MFA]
    ZTNA --> IDP
    IDP --> APPS[Employee portal / dev apps / internal systems]
```

### Step 1: Enter the office (802.1X)

You enter the office and connect your laptop to corporate Wi-Fi.

1. The laptop connects to the corporate access point.
2. The Wi-Fi infrastructure requests authentication.
3. Authentication is performed using **802.1X**, typically with an authentication server such as **RADIUS**.
4. Your corporate credentials or device certificate are verified.
5. Network access is granted according to the company's policies.

```mermaid
sequenceDiagram
    participant L as Laptop (supplicant)
    participant AP as Access point / switch (authenticator)
    participant R as RADIUS server (authentication server)
    L->>AP: Connect, request network access
    AP->>L: Ask for identity
    L->>AP: Credentials / device certificate
    AP->>R: Forward authentication request
    R->>R: Verify credentials or certificate
    R-->>AP: Access-Accept (with policy, e.g. VLAN)
    AP-->>L: Network access granted
```

### Step 2: Access internal applications (SSO)

You open the employee portal.

1. The application redirects you to the company's Identity Provider (IdP).
2. You authenticate using your corporate identity.
3. The IdP issues an authentication token or assertion.
4. Other integrated applications recognize your authenticated session.

Examples of identity platforms: Microsoft Entra ID, Okta, Ping Identity.

```mermaid
sequenceDiagram
    participant U as Employee
    participant A as Employee portal
    participant IDP as Identity Provider
    participant B as Another app
    U->>A: Open portal
    A-->>U: Redirect to IdP
    U->>IDP: Log in (+ MFA)
    IDP-->>U: Token / assertion
    U->>A: Present token
    A-->>U: Access granted
    U->>B: Open second app
    B-->>U: Redirect to IdP
    IDP-->>U: Existing session, token issued silently
    U->>B: Present token
    B-->>U: Access granted, no new login
```

### Step 3: Work remotely (VPN)

Now imagine you are working from home.

1. Connect to your home internet.
2. Launch the corporate VPN client.
3. Authenticate using corporate credentials and possibly MFA.
4. The VPN establishes an encrypted tunnel.
5. You can reach permitted corporate network resources.

Examples: Cisco Secure Client, Palo Alto GlobalProtect.

```mermaid
flowchart LR
    H[Laptop at home] --> I[Internet]
    I ==>|Encrypted tunnel| GW[VPN gateway]
    GW --> NET[Corporate private network]
    NET --> P[Employee portal]
    NET --> SYS[Internal systems]
```

### Step 4: Modern remote access (ZTNA)

Instead of broad network access through a VPN, the company may use ZTNA. For example:

- You are authorized to access the employee portal.
- You are authorized to access a development application.
- You are **not** authorized to access the production database.

ZTNA evaluates access policies and grants access to individual applications, rather than automatically trusting the entire network.

```mermaid
flowchart LR
    H[Laptop anywhere] --> IDP[Identity Provider + MFA]
    IDP --> PE[ZTNA policy engine<br/>identity + device + policy]
    PE -->|Allowed| PORTAL[Employee portal]
    PE -->|Allowed| DEV[Development app]
    PE -.->|Denied| DB[(Production DB)]
```

---

## 3. VPN vs ZTNA vs 802.1X vs SSO

| Feature | VPN | ZTNA | 802.1X | SSO |
| --- | --- | --- | --- | --- |
| Main purpose | Secure network tunnel | Secure app access | Network authentication | Identity authentication |
| Works at | Network layer | Application access layer | Network access layer | Identity/application layer |
| Main use | Remote employees | Remote and internal apps | Office Wi-Fi/LAN | Multiple applications |
| Verifies identity | Yes | Yes | Yes | Yes |
| Encrypts traffic | Yes | Depends on implementation | Not inherently | Not inherently |

> **Important:** these technologies are not direct replacements for one another. They solve different security problems.

---

## 4. Traditional vs modern enterprise architecture

**Traditional model:** VPN provides access to the corporate network, subject to network permissions.

```mermaid
flowchart TD
    L[Employee laptop] --> GW[VPN gateway]
    GW ==>|Encrypted tunnel| NET[Corporate private network]
    NET --> P[Employee portal]
    NET --> S[Internal systems]
```

**Modern Zero Trust model:** access is granted per application based on identity and policy, not simply network location.

```mermaid
flowchart TD
    L[Employee laptop] --> IDP[Identity Provider + MFA<br/>user authentication]
    IDP --> PE[ZTNA policy engine<br/>identity + device + access policy]
    PE -->|Allowed| P[Employee portal]
    PE -.->|Denied| DB[(Production DB)]
```

---

## 5. Where does each technology fit?

| Enterprise component | Technology |
| --- | --- |
| Office Wi-Fi authentication | 802.1X |
| Remote employee connectivity | VPN |
| Application-specific remote access | ZTNA |
| Employee login | SSO |
| Additional login verification | MFA |
| Central identity management | IdP |
| Network access decisions | RADIUS / NAC |
| Device compliance | MDM / EDR |

---

## 6. Technologies and products worth learning

| Product | Used for |
| --- | --- |
| **Cisco Secure Client** | VPN and endpoint connectivity |
| **Zscaler** | ZTNA and Zero Trust security |
| **Microsoft Entra ID** | SSO, identity and MFA |
| **Palo Alto GlobalProtect** | VPN and enterprise network security |
| **Okta** | SSO and identity management |

---

## 7. Recommended learning sequence

```mermaid
flowchart LR
    A[1. 802.1X + RADIUS] --> B[2. VPN] --> C[3. SSO + OAuth 2.0 + OIDC + SAML] --> D[4. MFA] --> E[5. ZTNA + Zero Trust] --> F[6. IAM + RBAC]
```

1. **802.1X + RADIUS:** how an employee's laptop gets permission to join office Wi-Fi.
2. **VPN:** how remote employees securely connect to corporate resources.
3. **SSO + OAuth 2.0 + OIDC + SAML:** how enterprise authentication works.
4. **MFA:** how additional identity verification works.
5. **ZTNA + Zero Trust:** how modern enterprises provide application-specific access.
6. **IAM + RBAC:** how employees receive different application permissions.

### The most important distinction to remember

| Technology | The question it asks |
| --- | --- |
| **802.1X** | Can this device/user join the network? |
| **VPN** | Can this device establish a secure connection to the corporate network? |
| **SSO** | Who are you? |
| **ZTNA** | Should you be allowed to access this particular application? |

These concepts also help you understand how enterprise applications, internal banking systems, cloud VPCs, private APIs and corporate employee portals are secured.
