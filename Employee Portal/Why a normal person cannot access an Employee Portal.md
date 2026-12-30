# **Why can't a normal person access an Employee Portal?**

Because an **Employee Portal is designed for authorised employees, not the general public.** Companies protect it using identity authentication, access policies and network security.

However, there is an important distinction: an employee portal can be accessible through the public internet while still preventing unauthorised people from accessing its contents.

Let's understand this.

## **1. Public website vs Employee Portal**

Consider Cognizant.

**Public website**

`www.cognizant.com`

Public access

- Clients
- Job seekers
- Investors
- General visitors

![Employee Intranet](../VPN/imgs/Employee%20Intranet.jpg)

**Employee portal**

`OneCognizant`

Restricted access

- Employees
- Authorised contractors
- Approved users

The public website is intended for everyone. The employee portal contains internal business information and employee services.

## **2. How does a normal person get blocked?**

Imagine a normal person tries to access a company's employee portal from their personal laptop.

```plaintext
Personal Laptop
      |
 Home Wi-Fi
      |
   Internet
      |
      v
Employee Portal URL
      |
      v
Security Gateway
      |
      v
Identity Verification
      |
      X
Access Denied
```

![Corporate firewall and access policies](../VPN/imgs/Corporate%20firewall%20and%20access%20policies.jpg)

There are several possible security layers.

| Security layer    | What happens?                                    |
| ----------------- | ------------------------------------------------ |
| Network firewall  | May block connections from unauthorised networks |
| VPN / ZTNA        | May require an approved secure connection        |
| SSO               | Requires a valid corporate identity              |
| MFA               | Requires additional verification                 |
| RBAC              | Checks whether the employee has permission       |
| Device compliance | May require a company-managed device             |

Not every company uses all these restrictions.

## **3. Important: Is the employee portal actually on the public internet?**

There are three common architectures.

### **Architecture A: Completely internal portal**

```plaintext
Corporate office / VPN
        |
Internal firewall
        |
Employee Portal (private network only)
```

- Portal is hosted on private infrastructure.
- Only authorised corporate networks can reach it.
- A normal internet user cannot directly reach the portal.

### **Architecture B: Publicly reachable, but login protected**

```plaintext
Internet
    |
WAF / Security Gateway
    |
Employee Portal Login (authentication required)
    |
Employee dashboard
```

Here, anyone might be able to open the login page, but only authorised employees can access the protected content.

### **Architecture C: Zero Trust / ZTNA**

```plaintext
Employee laptop
      |
Zscaler / ZTNA (identity + device + access policy)
      |
Private Employee Portal (authorised access)
```

The portal may not be directly exposed to the public internet at all. ZTNA provides an authorised connection to the application.

## **4. Real-life analogy**

Imagine a corporate office building.

- Public website = Company's reception area. Anyone can enter.
- Employee portal = Employee-only office area.
- SSO = Employee identity card.
- MFA = Additional identity verification.
- VPN / ZTNA = Approved entrance route.
- RBAC = Determines which rooms you can enter.

Even if a visitor knows the office address, that doesn't mean they can enter the employee-only area.

## **5. One important security concept**

**Knowing the URL is not the same as having permission to access the application.**

For example:

`https://employee.company.com`

A normal person might know this URL, but without the appropriate identity, device and access permissions, they cannot access protected employee information.

This is called **access control**, and it is a fundamental part of enterprise cybersecurity.

Since you're learning AWS networking, the next useful concept is understanding how a company can host an employee portal in a **private AWS VPC subnet**, expose it through VPN or ZTNA, and prevent direct public internet access.
