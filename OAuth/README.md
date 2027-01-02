# OAuth 2.0 — Delegated Authorization

> OAuth 2.0 is the industry-standard protocol for **authorization**: it lets an application get *limited* access to a resource on a user's behalf **without ever seeing the user's password**. (Source: [oauth.net/2](https://oauth.net/2/))

OAuth is **not** an authentication protocol. If you need to know *who the user is*, add [OIDC](../OIDC/README.md) on top.

## Table of Contents
1. [Roles](#1-roles)
2. [Grant types at a glance](#2-grant-types-at-a-glance)
3. [Authorization Code + PKCE (the default)](#3-authorization-code--pkce-the-default)
4. [Client Credentials (machine-to-machine)](#4-client-credentials-machine-to-machine)
5. [Device Code, Implicit, Password](#5-device-code-implicit-password)
6. [Tokens](#6-tokens)
7. [Scopes](#7-scopes)
8. [Related RFCs](#8-related-rfcs)
9. [Best practices](#9-best-practices)
10. [Common pitfalls](#10-common-pitfalls)
11. [Interview Q&A](#11-interview-qa)
12. [Key takeaways](#12-key-takeaways)
13. [Sources](#sources)

---

## 1. Roles

| Role | Meaning | Example |
|---|---|---|
| Resource Owner | Owns the data, grants access | The user |
| Client | App asking for access | Mobile app, web app, backend job |
| Authorization Server (AS) | Authenticates the owner, issues tokens | Keycloak, Okta, Auth0, Entra ID |
| Resource Server (RS) | API holding the data, validates tokens | Photos API, Payments API |

```mermaid
flowchart LR
    RO[Resource Owner<br/>user] -- approves --> AS[Authorization Server]
    C[Client app] -- 1. asks for authorization --> AS
    AS -- 2. access token --> C
    C -- 3. API call + access token --> RS[Resource Server / API]
    RS -- validate token --> AS
```

## 2. Grant types at a glance

| Grant | Use for | User involved? | Status |
|---|---|---|---|
| **Authorization Code (+ PKCE)** | Web, SPA, mobile, native apps | Yes | **Recommended for all** |
| **Client Credentials** | Service-to-service, cron jobs | No | Current |
| **Device Code** (RFC 8628) | TVs, CLIs, IoT without a browser | Yes (on 2nd device) | Current |
| **Refresh Token** | Get new access tokens silently | No | Current |
| Implicit | Old SPAs | Yes | **Legacy — do not use** |
| Password (ROPC) | Old trusted first-party apps | Yes | **Legacy — do not use** |

Per oauth.net, Authorization Code should **always** be used with PKCE — even for confidential clients. OAuth 2.1 (in progress) consolidates this and drops Implicit and Password.

## 3. Authorization Code + PKCE (the default)

The client sends the user to the AS in the browser (front channel). The AS returns a short-lived **code**; the client swaps it for tokens over a direct back-channel call. Tokens never travel through the browser URL.

```mermaid
sequenceDiagram
    autonumber
    participant U as User (browser)
    participant C as Client app
    participant AS as Authorization Server
    participant RS as Resource Server

    C->>C: Generate code_verifier (random)<br/>code_challenge = BASE64URL(SHA256(verifier))
    C->>U: Redirect to /authorize<br/>response_type=code, client_id, redirect_uri,<br/>scope, state, code_challenge, code_challenge_method=S256
    U->>AS: GET /authorize
    AS->>U: Login + consent screen
    U->>AS: Authenticates and approves
    AS->>U: 302 redirect_uri?code=abc&state=xyz
    U->>C: Deliver code + state
    C->>C: Check state matches
    C->>AS: POST /token<br/>grant_type=authorization_code, code, redirect_uri,<br/>client_id, code_verifier
    AS->>AS: SHA256(code_verifier) == stored code_challenge ?
    AS-->>C: access_token (+ refresh_token)
    C->>RS: GET /resource  Authorization: Bearer access_token
    RS-->>C: 200 data
```

### Why PKCE (RFC 7636)?
Without it, anyone who steals the `code` from the redirect (malicious app on the device, log, referrer) can swap it for tokens. PKCE binds the code to a secret only the original client holds:

- **code_verifier** — random 43–128 char string kept by the client.
- **code_challenge** — `BASE64URL(SHA256(code_verifier))` sent in the first request.
- At the token step the client sends the **verifier**; the AS re-hashes and compares.

PKCE is **not** client authentication — it protects the *flow*, not the identity of the client.

### Working PKCE generator (tested against the RFC 7636 Appendix B vector)

```python
import base64, hashlib, secrets

def b64url(b): return base64.urlsafe_b64encode(b).rstrip(b"=").decode()

def make_pkce():
    verifier = b64url(secrets.token_bytes(32))          # 43 chars
    challenge = b64url(hashlib.sha256(verifier.encode()).digest())
    return verifier, challenge

# RFC 7636 Appendix B test vector
v = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
assert b64url(hashlib.sha256(v.encode()).digest()) == "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM"
```

### Example requests

```http
GET /authorize?response_type=code
    &client_id=my-app
    &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcb
    &scope=photos.read
    &state=af0ifjsldkj
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256

POST /token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=abc&redirect_uri=https%3A%2F%2Fapp.example.com%2Fcb
&client_id=my-app&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

## 4. Client Credentials (machine-to-machine)

No user. The service authenticates **as itself** and receives an access token. There is no refresh token — just ask again when it expires.

```mermaid
sequenceDiagram
    participant S as Service A (client)
    participant AS as Authorization Server
    participant API as Service B (resource server)
    S->>AS: POST /token<br/>grant_type=client_credentials, scope=orders.read<br/>+ client authentication (secret / private_key_jwt / mTLS)
    AS-->>S: access_token (short-lived)
    S->>API: Authorization: Bearer access_token
    API-->>S: 200
```

Prefer stronger client authentication than a shared secret: `private_key_jwt` or [mTLS (RFC 8705)](../mTLS/README.md).

## 5. Device Code, Implicit, Password

```mermaid
sequenceDiagram
    participant D as Device (TV / CLI)
    participant AS as Authorization Server
    participant U as User (phone / laptop)
    D->>AS: POST /device_authorization
    AS-->>D: device_code, user_code, verification_uri
    D->>U: Display "Go to example.com/activate, enter WDJB-MJHT"
    loop poll
        D->>AS: POST /token (device_code)
        AS-->>D: authorization_pending
    end
    U->>AS: Open verification_uri, enter user_code, log in, approve
    D->>AS: POST /token (device_code)
    AS-->>D: access_token
```

- **Implicit**: returned tokens directly in the URL fragment → leaks via history/referrer, no way to bind tokens. Replaced by Code + PKCE.
- **Password**: the client collects the user's password — defeats the purpose of OAuth, breaks MFA/SSO. Avoid.

## 6. Tokens

| Token | Purpose | Lifetime | Notes |
|---|---|---|---|
| Access token | Presented to the RS | Minutes | Opaque string or JWT ([RFC 9068](https://oauth.net/2/jwt-access-tokens/)) |
| Refresh token | Get new access tokens | Days–months | Rotate on use; store securely; bound to client |
| ID token | Proves user authentication | Minutes | **OIDC only** — see [OIDC](../OIDC/README.md) |

Key rules from oauth.net on access tokens:
- The **client must treat it as opaque** — it is not meant to be read by the client.
- It does **not** convey user identity (use the ID token / UserInfo for that).
- It is meant **only for the resource server**.

### Opaque vs JWT access tokens

| | Opaque (reference) | JWT (self-contained) |
|---|---|---|
| Validation | Introspection call (RFC 7662) | Verify signature locally |
| Revocation | Immediate | Hard until expiry |
| Latency | +1 call (cacheable) | None |
| Data leakage | None | Claims readable by anyone holding it |

See the [JWT section](../Security%20%26%20Observability/REAME.md) of the overview for validation checks (`iss`, `aud`, `exp`, signature `alg`).

### Sender-constrained tokens
A plain **bearer** token works for whoever holds it. To stop replay of a stolen token, bind it to a key:
- **DPoP** (RFC 9449) — client proves possession of a key per request (application layer).
- **mTLS-bound tokens** (RFC 8705) — token carries `cnf: {"x5t#S256": ...}`; RS checks the TLS client cert matches.

## 7. Scopes

A scope is a **named permission** the client requests (`photos.read`, `payments.write`). The user consents to the scope; the token carries it; the RS enforces it.

- Scopes limit **what the client may do**, not what the *user* may do. The effective permission is the **intersection** of user rights and granted scopes.
- Keep scopes coarse and meaningful; do fine-grained decisions in the API with [RBAC/ABAC](../Security%20%26%20Observability/REAME.md).
- For rich, per-transaction authorization (e.g. "pay €50 to X") see Rich Authorization Requests (RFC 9396).

## 8. Related RFCs

| RFC | What |
|---|---|
| 6749 | OAuth 2.0 framework |
| 6750 | Bearer token usage |
| 7636 | PKCE |
| 7009 | Token revocation |
| 7662 | Token introspection |
| 8414 | Authorization server metadata (discovery) |
| 8628 | Device authorization grant |
| 8693 | Token exchange |
| 8705 | mTLS client auth + certificate-bound tokens |
| 9068 | JWT profile for access tokens |
| 9126 | Pushed Authorization Requests (PAR) |
| 9396 | Rich Authorization Requests |
| 9449 | DPoP |
| 9700 | OAuth 2.0 Security Best Current Practice |

## 9. Best practices
- Use **Authorization Code + PKCE (S256)** for every interactive client.
- Register **exact** redirect URIs; compare by exact string match.
- Always send and verify **`state`** (CSRF protection).
- Keep access tokens **short-lived** (5–15 min); **rotate** refresh tokens.
- Validate at the RS: signature, `iss`, `aud`, `exp`, `scope`.
- SPA/mobile: no client secrets in the app; consider a **BFF** (backend-for-frontend) that holds tokens server-side.
- Use `private_key_jwt` or mTLS for confidential clients; add DPoP/mTLS binding for high-risk APIs.

## 10. Common pitfalls

| Pitfall | Consequence |
|---|---|
| Using OAuth as login ("I got an access token so the user is X") | Account takeover / confused deputy — use OIDC |
| Wildcard / prefix redirect URIs | Code theft through open redirects |
| Skipping `state` | CSRF login attacks |
| Storing tokens in `localStorage` | XSS steals tokens |
| Long-lived JWT access tokens with no revocation path | Stolen token valid for hours/days |
| Accepting tokens with wrong `aud` | Token meant for API A used against API B |
| Reading the access token in the client | Breaks when the AS switches to opaque tokens |

## 11. Interview Q&A

**Q: OAuth vs OIDC?**
OAuth 2.0 = authorization (access to resources). OIDC = identity layer on top that adds an ID token and UserInfo for authentication.

**Q: Why PKCE if I already have a client secret?**
PKCE protects the *authorization code in transit* and works for public clients that can't keep a secret. It's recommended even for confidential clients.

**Q: Which grant for a microservice calling another microservice?**
Client Credentials, with mTLS or `private_key_jwt` client auth.

**Q: Access token vs refresh token?**
Access token: short-lived, sent to APIs. Refresh token: long-lived, sent only to the AS to mint new access tokens; rotate and store safely.

**Q: How do you revoke a JWT access token?**
Keep it short-lived; use opaque tokens + introspection; or maintain a deny list / use token-binding and revoke the refresh token.

**Q: What is a bearer token's weakness, and how to fix it?**
Anyone holding it can use it. Sender-constrain via DPoP or mTLS-bound tokens.

## 12. Key takeaways
- OAuth = **delegated authorization**, not authentication.
- **Auth Code + PKCE** for users; **Client Credentials** for machines.
- Implicit and Password are legacy.
- Access tokens are for the **resource server**, opaque to the client.
- Scopes limit the client; fine-grained rules belong in the API.

---

## Sources
- OAuth 2.0 overview — <https://oauth.net/2/>
- Authorization Code grant — <https://oauth.net/2/grant-types/authorization-code/>
- PKCE — <https://oauth.net/2/pkce/>
- Client Credentials grant — <https://oauth.net/2/grant-types/client-credentials/>
- Access Tokens — <https://oauth.net/2/access-tokens/>
- mTLS (RFC 8705) — <https://oauth.net/2/mtls/>

> **Note on provenance:** oauth.net pages contain no diagrams, so every diagram here is a Mermaid sketch drawn by the author. The definitions, grant status (Legacy/recommended), PKCE mechanics, access-token rules and the RFC list come from the pages above. Request examples, the pitfalls table, Q&A and the opaque-vs-JWT comparison are general knowledge/author synthesis. The PKCE code was run and checked against the RFC 7636 Appendix B test vector.
