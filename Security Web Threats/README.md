# XSS vs CSRF vs SSRF vs SQL Injection vs CORS

**XSS, CSRF, SSRF, and SQL Injection are web security vulnerabilities, whereas CORS is a browser security mechanism used to safely relax cross-origin restrictions.**

<img src="./Web Security Attacks Infographic.png" />

## Quick Comparison

| **Concept**                              | **Type**         | **Primary Target**                | **Core Mechanism**                                                              | **Main Defense**                                    |
| ---------------------------------------- | ---------------- | --------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------- |
| **XSS** (Cross-Site Scripting)           | Vulnerability    | User's Browser                    | Injecting malicious scripts into a trusted website.                             | Output encoding, Content Security Policy (CSP).     |
| **CSRF** (Cross-Site Request Forgery)    | Vulnerability    | Web Application (via User)        | Tricking a logged-in user's browser into sending unauthorized requests.         | Anti-CSRF tokens, `SameSite` cookies.               |
| **SSRF** (Server-Side Request Forgery)   | Vulnerability    | Backend Server / Internal Network | Tricking a server into making requests to unintended internal or external URLs. | Domain allowlists, blocking private IP ranges.      |
| **SQL Injection** (SQLi)                 | Vulnerability    | Database                          | Injecting malicious SQL commands through unvalidated user input.                | Parameterized queries (prepared statements).        |
| **CORS** (Cross-Origin Resource Sharing) | Security Feature | Browser / API                     | HTTP headers that tell a browser which external origins can read its responses. | Proper `Access-Control-Allow-Origin` configuration. |

---

## How They Differ in Practice

- **XSS vs. CSRF.** XSS exploits the **trust a user has in a website** by running attacker-controlled JavaScript inside the victim's browser. CSRF exploits the **trust a website has in a user's browser** by forcing the browser to automatically send session cookies with a forged request from a malicious site.
- **CSRF vs. SSRF.** Both forge HTTP requests, but they originate from different places. CSRF forces the **client's browser** to send a request using the user's identity. SSRF forces the **backend server** to send a request using the server's network privileges, allowing attackers to bypass firewalls and reach internal services (like `localhost` or cloud metadata).
- **XSS vs. SQL Injection.** Both are injection flaws caused by untrusted user input, but they target different layers. XSS injects client-side code (JavaScript/HTML) that executes in a **visitor's browser**. SQL Injection injects database commands that execute directly on the **backend database** to read, alter, or delete data.
- **CORS vs. CSRF.** CORS is not an attack; it is a controlled way to relax the browser's Same-Origin Policy so trusted websites can read API responses across different domains. A common misconception is that CORS stops CSRF. While CORS blocks a malicious site from *reading* cross-origin responses, browsers can still *send* simple cross-origin requests (like form submissions) unless protected by CSRF defenses.

---

Let's understand all five concepts using a **real-world banking application**: what happens, how an attacker exploits the weakness, and how developers prevent it.

The most important thing to understand is that these five concepts target different parts of a web application.

## 1. Understand the five concepts

### XSS

<img src="./imgs/XSS.jpg" />

**Attacks the user's browser**

An attacker injects malicious JavaScript into a trusted website. When another user visits the affected page, the script executes in their browser.

**Banking example:** An attacker injects a malicious script into a customer support message. Another employee opens that message, and the script executes in their browser.

**Prevention:**

- Context-aware output encoding.
- Avoid unsafe HTML rendering.
- Sanitize HTML when HTML input is required.
- Content Security Policy (CSP).
- Use secure cookie attributes.

### CSRF

<img src="./imgs/CSRF.png" />

**Attacks through the user's browser**

An attacker tricks an authenticated user into unknowingly sending an unauthorized request to a website.

**Banking example:**

1. Employee logs into the banking application.
2. Browser stores the authentication cookie.
3. Employee visits a malicious website.
4. That website causes the browser to submit an unauthorized banking request.
5. Browser may automatically attach the banking session cookie.

**Prevention:**

- Anti-CSRF tokens.
- SameSite cookies.
- Verify Origin/Referer where appropriate.
- Require re-authentication for sensitive operations.

### SSRF

<img src="./imgs/SSRF.webp" />

**Attacks the backend server**

An attacker tricks your backend server into sending HTTP requests to unintended destinations.

**Banking example:**

Imagine your banking application has a feature that fetches a document from a URL.

1. Attacker submits a malicious URL.
2. Backend fetches that URL.
3. The URL points to an internal service.
4. Backend accesses a resource that the external attacker cannot access directly.

**Prevention:**

- Strict URL/domain allowlists.
- Block private, loopback and link-local IP ranges.
- Validate DNS resolution and redirects.
- Restrict outbound network access.
- Apply cloud metadata protections.

### SQL Injection

<img src="./imgs/SQL-Injection.png" />

**Attacks the database**

An attacker manipulates user input so that the backend executes unintended SQL commands.

**Banking example:**

Suppose your login API constructs SQL like this:

```js
const sql =
  "SELECT * FROM users WHERE username = '" +
  username +
  "'";
```

If user input is directly concatenated into SQL, an attacker may change the meaning of the query.

**Prevention:**

- Parameterized queries.
- Prepared statements.
- Least-privilege database accounts.
- Input validation.
- Avoid dynamic SQL construction from untrusted input.

### CORS

<img src="./imgs/CORS.png" />

**Browser security mechanism**

CORS stands for Cross-Origin Resource Sharing.

It allows a server to specify which browser origins are permitted to read its cross-origin responses.

**Banking example:**

Your Angular application runs at:

`https://bank.example.com`

Your backend API runs at:

`https://api.bank.example.com`

These are different origins because their hostnames differ.

The backend can allow the Angular application's origin through response headers.

**Prevention/configuration:**

- Explicitly allow trusted origins.
- Avoid wildcard origins with credentialed requests.
- Restrict allowed methods and headers.
- Configure credential handling carefully.

---

## 2. Understand the difference visually

Imagine your banking application has these layers:

```
USER / BROWSER
  Angular Frontend
  XSS · CSRF
        |
   HTTP / HTTPS
        |
BACKEND API
  Node.js / Express
  SSRF
  CORS configuration
  Database queries
        |
DATABASE
  PostgreSQL
  SQL Injection
```

> Note: This is a simplified conceptual mapping. XSS, CSRF and CORS involve browser behavior, while SSRF and SQL injection primarily involve server-side behavior.

---

## 3. XSS vs CSRF vs SSRF — the confusing three

These three are easy to confuse.

| Question               | XSS                              | CSRF                                | SSRF                                |
| ---------------------- | -------------------------------- | ----------------------------------- | ----------------------------------- |
| Who is tricked?        | Browser executes injected script | User's browser sends forged request | Backend server sends forged request |
| Where does it execute? | Browser                          | Browser initiates request           | Backend                             |
| Attacker exploits      | Website's trust with user        | Website's trust in user's session   | Server's network privileges         |
| Typical target         | User data/session                | Authenticated actions               | Internal services                   |

**Easy way to remember:**

- XSS = Execute malicious script in browser.
- CSRF = Force browser to send unauthorized request.
- SSRF = Force server to send unauthorized request.

---

## 4. CORS vs CSRF — very important interview question

A common misconception is that CORS protects your application against CSRF.

It does not.

Consider:

- Banking application: `https://bank.example.com`
- Attacker website: `https://evil.example.net`

The attacker website attempts to send a request to the banking application.

There are two separate questions:

1. Can the attacker's browser send the request?
2. Can the attacker's JavaScript read the response?

CORS primarily controls the second question.

For certain simple cross-origin requests, the browser can send the request even when the response is not available to the attacker's JavaScript.

Therefore:

**CORS is not a replacement for CSRF protection.**

---

## 5. How to protect your Angular + Node.js + PostgreSQL project

Let's apply these protections to the Enterprise AI Data Assistant architecture.

| Security concern | Angular                                     | Node.js                                         | PostgreSQL         |
| ---------------- | ------------------------------------------- | ----------------------------------------------- | ------------------ |
| XSS              | Avoid unsafe HTML; sanitize where necessary | Encode output appropriately                     | —                  |
| CSRF             | Send CSRF token when required               | Validate token and origin                       | —                  |
| SSRF             | —                                           | Validate URL and restrict outbound access       | —                  |
| SQL Injection    | Never construct SQL                         | Parameterized queries and SQL parser validation | Restricted DB role |
| CORS             | Use correct API origin                      | Configure origin allowlist                      | —                  |

For a Text-to-SQL application, pay particular attention to SQL injection.

Even though Phi-3 generates SQL, **never trust LLM-generated SQL**. Validate it on the Node.js backend, enforce read-only access, apply query limits and use a restricted PostgreSQL account.

---

## 6. Interview revision

| Interview question                                  | Short answer                                           |
| --------------------------------------------------- | ------------------------------------------------------ |
| Which attack executes JavaScript in a browser?      | XSS                                                    |
| Which attack exploits authenticated user sessions?  | CSRF                                                   |
| Which attack tricks a backend into making requests? | SSRF                                                   |
| Which attack manipulates database queries?          | SQL Injection                                          |
| Is CORS a vulnerability?                            | No, it is a browser security mechanism.                |
| Does CORS prevent CSRF?                             | No.                                                    |
| Best SQL injection prevention?                      | Parameterized queries.                                 |
| Best CSRF prevention?                               | CSRF tokens and appropriate SameSite cookies.          |
| Best SSRF prevention?                               | Destination allowlists and network-level restrictions. |
| Best XSS prevention?                                | Context-aware output encoding.                         |

**Recommendation:** Learn these alongside the OWASP Top 10. These concepts are especially important when building enterprise applications with Angular, Node.js, APIs and databases.

Useful reference: [OWASP Top 10 – Web Application Security Risks](https://owasp.org/www-project-top-ten/).
