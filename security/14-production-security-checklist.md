# **Production Security Checklist – Enterprise Applications**

Production security should protect the entire application: **network, infrastructure, frontend, backend, APIs, databases, users, data and deployment pipeline.**

Here is a comprehensive security checklist for your Enterprise AI Data Assistant / Banking application.

## **1. Network & Infrastructure Security**

| # | Security                       | Purpose                                                                 |
| - | ------------------------------ | ----------------------------------------------------------------------- |
| 1 | WAF (Web Application Firewall) | Blocks malicious web requests, SQL injection patterns and XSS attempts. |
| 2 | Reverse Proxy (NGINX)          | Centralizes incoming traffic, routing and TLS termination.              |
| 3 | Private Networks / Private IPs | Isolates internal services from direct public access.                   |
| 4 | Firewall / Security Groups     | Controls inbound and outbound network connections.                      |
| 5 | Network Segmentation           | Separates frontend, backend, database and AI services.                  |
| 6 | VPN / Private Connectivity     | Provides secure access to internal infrastructure.                      |
| 7 | DDoS Protection                | Protects applications against distributed denial-of-service attacks.    |
| 8 | Egress Filtering               | Restricts unnecessary outbound connections from servers and containers. |
| 9 | DNS Security                   | Protects DNS infrastructure and reduces DNS-related attack risks.       |

## **2. Application & API Security**

| #  | Security                 | Purpose                                                                          |
| -- | ------------------------ | -------------------------------------------------------------------------------- |
| 10 | Input Validation         | Validates user input before processing.                                          |
| 11 | Output Encoding          | Prevents untrusted data from being interpreted as executable HTML or JavaScript. |
| 12 | SQL Injection Prevention | Uses parameterized queries and safe database access.                             |
| 13 | XSS Protection           | Prevents malicious scripts from executing in browsers.                           |
| 14 | CSRF Protection          | Prevents unauthorized cross-site requests using authenticated browser sessions.  |
| 15 | CORS Configuration       | Restricts which origins can access browser APIs.                                 |
| 16 | Rate Limiting            | Limits excessive API requests.                                                   |
| 17 | API Gateway Security     | Enforces centralized API authentication, routing and policies.                   |
| 18 | Request Size Limits      | Prevents excessively large requests and uploads.                                 |
| 19 | Security Headers         | Implements CSP, HSTS, X-Content-Type-Options and other appropriate headers.      |
| 20 | SSRF Protection          | Prevents attackers from abusing backend requests to access internal resources.   |

## **3. Authentication & Authorization**

| #  | Security                          | Purpose                                                          |
| -- | --------------------------------- | ---------------------------------------------------------------- |
| 21 | Authentication                    | Verifies user identity.                                          |
| 22 | Authorization                     | Determines what authenticated users can do.                      |
| 23 | RBAC                              | Assigns permissions according to user roles.                     |
| 24 | MFA (Multi-Factor Authentication) | Adds additional identity verification.                           |
| 25 | OAuth 2.0 / OpenID Connect        | Supports delegated authorization and identity verification.      |
| 26 | JWT Security                      | Protects token issuance, validation, expiry and claims.          |
| 27 | Session Management                | Protects login sessions and prevents session hijacking.          |
| 28 | Password Hashing                  | Stores passwords using Argon2id or bcrypt rather than plaintext. |
| 29 | Account Lockout / Throttling      | Reduces brute-force login attempts.                              |
| 30 | Least Privilege Access            | Gives users and services only the permissions they need.         |

## **4. Database & Data Security**

| #  | Security                   | Purpose                                                     |
| -- | -------------------------- | ----------------------------------------------------------- |
| 31 | Database Private Access    | Prevents direct public database connectivity.               |
| 32 | Database RBAC              | Controls database users and permissions.                    |
| 33 | Read-Only Database User    | Prevents unauthorized database modifications.               |
| 34 | Encryption at Rest         | Protects stored data.                                       |
| 35 | Encryption in Transit      | Protects data travelling across networks.                   |
| 36 | Database Auditing          | Records database activity and access.                       |
| 37 | Data Masking               | Hides sensitive information from unauthorized users.        |
| 38 | Backup Encryption          | Protects database backups.                                  |
| 39 | Backup & Disaster Recovery | Enables recovery after data loss or infrastructure failure. |
| 40 | Data Retention Policies    | Controls how long sensitive information is stored.          |

## **5. Docker & Container Security**

| #  | Security                        | Purpose                                                              |
| -- | ------------------------------- | -------------------------------------------------------------------- |
| 41 | Docker Private Networks         | Isolates container communication.                                    |
| 42 | Non-Root Containers             | Prevents applications from running with unnecessary root privileges. |
| 43 | Minimal Base Images             | Reduces the number of vulnerable packages.                           |
| 44 | Container Image Scanning        | Detects known vulnerabilities in container images.                   |
| 45 | Docker Secrets / Secret Manager | Protects database passwords and API credentials.                     |
| 46 | Read-Only Container Filesystem  | Prevents unnecessary filesystem modifications.                       |
| 47 | Resource Limits                 | Restricts CPU and memory consumption.                                |
| 48 | Linux Capabilities Restriction  | Removes unnecessary container privileges.                            |
| 49 | Container Runtime Security      | Monitors suspicious container activity.                              |
| 50 | Docker Socket Protection        | Prevents unauthorized access to the Docker daemon.                   |

## **6. TLS, Encryption & Secret Management**

| #  | Security               | Purpose                                                   |
| -- | ---------------------- | --------------------------------------------------------- |
| 51 | HTTPS / TLS            | Encrypts browser-to-server communication.                 |
| 52 | Internal TLS           | Encrypts communication between internal services.         |
| 53 | Mutual TLS (mTLS)      | Authenticates both communicating services.                |
| 54 | Key Management (KMS)   | Securely manages encryption keys.                         |
| 55 | Secrets Management     | Securely stores passwords, tokens and credentials.        |
| 56 | Certificate Management | Handles certificate issuance, renewal and revocation.     |
| 57 | Key Rotation           | Periodically replaces cryptographic keys and credentials. |

## **7. DevSecOps & CI/CD Security**

| #  | Security                            | Purpose                                                                  |
| -- | ----------------------------------- | ------------------------------------------------------------------------ |
| 58 | SAST                                | Detects vulnerabilities in source code.                                  |
| 59 | DAST                                | Detects vulnerabilities by testing a running application.                |
| 60 | SCA (Software Composition Analysis) | Detects vulnerable third-party dependencies.                             |
| 61 | Dependency Scanning                 | Identifies vulnerable npm, Python and other packages.                    |
| 62 | Secret Scanning                     | Detects accidentally committed credentials.                              |
| 63 | Infrastructure as Code Scanning     | Identifies insecure Docker, Terraform and infrastructure configurations. |
| 64 | Container Image Signing             | Helps verify image authenticity and integrity.                           |
| 65 | SBOM (Software Bill of Materials)   | Records software components included in an application.                  |
| 66 | Secure CI/CD Pipeline               | Prevents unauthorized or compromised build and deployment processes.     |
| 67 | Code Review & Approval              | Ensures changes are reviewed before production deployment.               |

## **8. Monitoring, Logging & Incident Response**

| #  | Security                 | Purpose                                                           |
| -- | ------------------------ | ----------------------------------------------------------------- |
| 68 | Centralized Logging      | Collects application and infrastructure logs.                     |
| 69 | Security Monitoring      | Detects suspicious activities.                                    |
| 70 | SIEM                     | Correlates security events across systems.                        |
| 71 | IDS / IPS                | Detects and, where configured, blocks malicious network activity. |
| 72 | Audit Trails             | Records who accessed or changed sensitive resources.              |
| 73 | Vulnerability Management | Tracks and fixes known security vulnerabilities.                  |
| 74 | Incident Response        | Defines how to handle security incidents.                         |
| 75 | Disaster Recovery        | Restores application services after major failures.               |
| 76 | Alerting & Notifications | Notifies teams about critical security events.                    |

## **9. AI / LLM Security (Important for your Text-to-SQL project)**

| #  | Security                    | Purpose                                                                                             |
| -- | --------------------------- | --------------------------------------------------------------------------------------------------- |
| 77 | Prompt Injection Protection | Detects and mitigates malicious instructions in user input.                                         |
| 78 | SQL Query Validation        | Validates LLM-generated SQL before execution.                                                       |
| 79 | SQL Allowlisting            | Allows only approved operations, schemas and tables.                                                |
| 80 | Read-Only SQL Execution     | Prevents INSERT, UPDATE, DELETE and other unauthorized operations.                                  |
| 81 | Query Timeout               | Prevents expensive or long-running SQL queries.                                                     |
| 82 | Row Limits                  | Prevents excessive customer data retrieval.                                                         |
| 83 | Sensitive Data Filtering    | Prevents exposure of account numbers and other sensitive information.                               |
| 84 | LLM Output Validation       | Validates model responses before displaying or executing them.                                      |
| 85 | AI Audit Logging            | Records prompts, generated SQL, execution decisions and outcomes with appropriate privacy controls. |
| 86 | Model Security              | Controls model provenance, versions and approved model access.                                      |

## **10. Production security architecture – how everything fits together**

![Architecture & Design — Security Review](https://images.openai.com/static-rsc-4/2_Jh-BgdeN8PshHnA1i16Rc2TA5VT44UOt7w6CTkt401cs1zKfeEKO-1m1sz5muxzV9ov8R2RzdewXAgNuMZBioj3fF65nTT1f5Ue9TMGFtXZ1AJxEmPgbd9d2jJkGlccJsUljX-2q_BRcntKIku15TJ7G3wQ3p6H7IdrkBg1QU?purpose=inline)

[Architecture & Design — Security Review | by Sandeep Sharma | Medium](https://medium.com/%40sandeepsharmaster/architecture-design-security-review-d295989c518f?utm_source=chatgpt.com)

Think of production security as multiple independent layers:

## **Security implementation priorities**

A practical order for your banking application.

1. **Network security**

   WAF, NGINX, private networks, firewalls and network segmentation.
2. **Identity security**

   Authentication, authorization, RBAC, MFA and least privilege.
3. **Application security**

   Input validation, SQL injection prevention, XSS, CSRF and rate limiting.
4. **Data security**

   Encryption, database permissions, audit logs, masking and backups.
5. **Infrastructure security**

   Docker hardening, secrets management, image scanning and patching.
6. **DevSecOps**

   SAST, DAST, SCA, secret scanning and secure CI/CD.
7. **Monitoring and recovery**

   SIEM, IDS/IPS, alerts, incident response and disaster recovery.
8. **AI security**

   Prompt injection defense, SQL validation, read-only execution and data protection.

## **11. My recommendation: What to learn first**

For your current stack (Angular 22 + Node.js + PostgreSQL + Ollama + Docker Compose), start with these 15 security concepts:

| Priority | Security concept                       |
| -------- | -------------------------------------- |
| 1        | Authentication & JWT                   |
| 2        | RBAC and Authorization                 |
| 3        | WAF                                    |
| 4        | NGINX Reverse Proxy                    |
| 5        | Docker Private Networks                |
| 6        | Firewall and Port Restrictions         |
| 7        | HTTPS / TLS                            |
| 8        | SQL Injection Prevention               |
| 9        | PostgreSQL Read-Only Permissions       |
| 10       | Rate Limiting                          |
| 11       | Secrets Management                     |
| 12       | Docker Container Hardening             |
| 13       | SAST / DAST                            |
| 14       | Logging, Monitoring and Auditing       |
| 15       | AI Prompt Injection and SQL Validation |

**One important distinction:** Security is not just about preventing unauthorized access. It must also protect data confidentiality, data integrity, service availability and the ability to recover after an incident.

This is the foundation of enterprise application security.
