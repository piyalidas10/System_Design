# OpenID Connect (OIDC) — Authentication on top of OAuth 2.0

> OIDC is a thin **identity layer on top of OAuth 2.0**. It lets a client verify *who the user is* (authentication) and obtain basic profile information, in an interoperable REST/JSON way. (Source: [openid.net](https://openid.net/developers/how-connect-works/))

OAuth answers "what may this app do?". OIDC answers "who just logged in?". See [OAuth](../OAuth/README.md) first if the flow is unfamiliar.

## Table of Contents
1. [Terminology](#1-terminology)
2. [How OIDC works](#2-how-oidc-works)
3. [The ID Token](#3-the-id-token)
4. [Flows: code, implicit, hybrid](#4-flows-code-implicit-hybrid)
5. [Scopes and claims](#5-scopes-and-claims)
6. [Important request parameters](#6-important-request-parameters)
7. [Discovery, JWKS and UserInfo](#7-discovery-jwks-and-userinfo)
8. [Validating an ID token](#8-validating-an-id-token)
9. [OIDC vs OAuth vs SAML](#9-oidc-vs-oauth-vs-saml)
10. [The OIDC specification family](#10-the-oidc-specification-family)
11. [Pitfalls](#11-pitfalls)
12. [Interview Q&A](#12-interview-qa)
13. [Key takeaways](#13-key-takeaways)
14. [Sources](#sources)

---

## 1. Terminology

| Term | Meaning |
|---|---|
| **End-User** | The human being authenticated |
| **RP** (Relying Party) | The OAuth client that relies on the OP to authenticate the user — your app |
| **OP** (OpenID Provider) | The OAuth authorization server that also authenticates users and issues ID tokens (Google, Entra ID, Okta, Keycloak) |
| **ID Token** | A signed **JWT** that asserts the authentication event |
| **UserInfo endpoint** | Protected API returning claims about the user |

## 2. How OIDC works

Official diagram from the OpenID Foundation:

![OpenID Connect flow](https://openid.net/wp-content/uploads/2023/05/openid-connect-digram-blue.png)

*Image: openid.net — "How OpenID Connect Works".*

The same flow as a sequence (Authorization Code flow, the recommended one):

```mermaid
sequenceDiagram
    autonumber
    participant U as End-User
    participant RP as Relying Party (app)
    participant OP as OpenID Provider

    U->>RP: Click "Log in"
    RP->>U: Redirect to OP /authorize<br/>scope=openid profile email, response_type=code,<br/>state, nonce, code_challenge (PKCE)
    U->>OP: Authenticate (password, MFA, passkey…) + consent
    OP->>U: Redirect back with code + state
    U->>RP: code, state
    RP->>OP: POST /token (code, code_verifier, client auth)
    OP-->>RP: id_token (JWT) + access_token (+ refresh_token)
    RP->>RP: Validate id_token (signature, iss, aud, exp, nonce)
    RP->>OP: GET /userinfo (Bearer access_token)  [optional]
    OP-->>RP: Claims (name, email, …)
    RP-->>U: Session established — logged in
```

The only thing that makes an OAuth request an OIDC request is the **`openid` scope**.

## 3. The ID Token

An ID Token is always a **JWT signed with JWS** (per OIDC Core 1.0). It can additionally be encrypted.

```json
{
  "iss": "https://op.example.com",
  "sub": "248289761001",
  "aud": "my-client-id",
  "exp": 1735693200,
  "iat": 1735689600,
  "auth_time": 1735689590,
  "nonce": "n-0S6_WzA2Mj",
  "acr": "urn:mace:incommon:iap:silver",
  "amr": ["pwd", "otp"],
  "azp": "my-client-id",
  "email": "jane@example.com"
}
```

| Claim | Meaning |
|---|---|
| `iss` | Issuer URL — who issued it |
| `sub` | Subject — **stable, unique user ID** at that issuer (use this, never email, as the key) |
| `aud` | Audience — must contain **your** client_id |
| `exp` / `iat` | Expiry / issued-at |
| `auth_time` | When the user actually authenticated |
| `nonce` | Value from the request, binds token to the session (replay defence) |
| `acr` | Authentication Context Class Reference — assurance level |
| `amr` | Authentication Methods References — e.g. `pwd`, `otp`, `hwk` |
| `azp` | Authorized party — the client the token was issued to |

### ID token vs access token

| | ID token | Access token |
|---|---|---|
| Audience | The **client** (RP) | The **resource server** (API) |
| Purpose | Prove the user logged in | Authorize API calls |
| Format | Always JWT | Opaque or JWT |
| Send to APIs? | **No** | Yes |

## 4. Flows: code, implicit, hybrid

Selected by `response_type`:

| Flow | `response_type` | Tokens returned from | Status |
|---|---|---|---|
| **Authorization Code** | `code` | Token endpoint (back channel) | **Use this** (+ PKCE) |
| Implicit | `id_token` or `id_token token` | Authorization endpoint (front channel) | Legacy |
| Hybrid | `code id_token`, `code token`, … | Both | Rare, specific needs |

```mermaid
flowchart TD
    A[Need user login?] --> B{Client type}
    B -->|Server web app| C[Code flow + PKCE<br/>confidential client]
    B -->|SPA / Mobile| D[Code flow + PKCE<br/>public client, or BFF]
    B -->|TV / CLI| E[Device Code flow]
    B -->|Legacy SPA| F[Implicit - migrate away]
```

## 5. Scopes and claims

| Scope | Claims it unlocks |
|---|---|
| `openid` | **Required.** Turns the request into OIDC; returns `sub` |
| `profile` | `name`, `family_name`, `given_name`, `picture`, `locale`, … |
| `email` | `email`, `email_verified` |
| `address` | `address` |
| `phone` | `phone_number`, `phone_number_verified` |
| `offline_access` | Request a **refresh token** |

Claims may be delivered in the ID token or fetched from `/userinfo`. Small ID token + UserInfo for the rest is the common pattern.

## 6. Important request parameters

| Parameter | Purpose |
|---|---|
| `state` | CSRF protection; returned unchanged |
| `nonce` | Ties the **ID token** to this auth request; client checks it matches — prevents token replay/injection |
| `prompt` | `none` (silent, fail if UI needed), `login` (force re-auth), `consent`, `select_account` |
| `max_age` | Max seconds since last authentication; forces re-login if older (and `auth_time` is then returned) |
| `acr_values` | Request a minimum assurance level (e.g. MFA) |
| `login_hint` | Pre-fill the username |

`state` protects the **redirect**; `nonce` protects the **ID token**. You need both.

## 7. Discovery, JWKS and UserInfo

```mermaid
flowchart LR
    RP[Relying Party] -- "GET /.well-known/openid-configuration" --> OP[OP]
    OP -- "issuer, authorization_endpoint,<br/>token_endpoint, userinfo_endpoint,<br/>jwks_uri, scopes_supported…" --> RP
    RP -- "GET jwks_uri" --> OP
    OP -- "public signing keys (JWK Set)" --> RP
```

- **Discovery document**: `{issuer}/.well-known/openid-configuration` — lets clients self-configure.
- **JWKS**: the OP's public keys; the RP verifies ID-token signatures locally and caches keys (refetch when an unknown `kid` appears → supports key rotation).
- **UserInfo**: a protected endpoint; call with the access token to get claims.

## 8. Validating an ID token

```mermaid
flowchart TD
    T[Received id_token] --> S{Signature valid<br/>against OP JWKS?<br/>alg allow-listed?}
    S -- no --> X[Reject]
    S -- yes --> I{iss == expected issuer?}
    I -- no --> X
    I -- yes --> A{aud contains my client_id?}
    A -- no --> X
    A -- yes --> E{exp in future?<br/>iat sane?}
    E -- no --> X
    E -- yes --> N{nonce == sent nonce?}
    N -- no --> X
    N -- yes --> OK[Accept — use sub as user key]
```

Never accept `alg: none` and never let the token choose its own algorithm — pin the expected one(s).

## 9. OIDC vs OAuth vs SAML

| | OAuth 2.0 | OIDC | SAML 2.0 |
|---|---|---|---|
| Purpose | Authorization | Authentication (+ authorization via OAuth) | Authentication / SSO |
| Token format | Opaque / JWT | JWT ID token | XML assertion |
| Transport | HTTP + JSON | HTTP + JSON | XML + browser redirect/POST |
| Mobile / SPA friendly | Yes | Yes | Poor |
| Typical use | API access | Consumer & modern enterprise login | Legacy enterprise SSO |

OIDC is also the successor to **OpenID 2.0**, and complements rather than replaces **FIDO** (FIDO authenticates the user to the OP; OIDC tells the app the result).

## 10. The OIDC specification family

Official spec map from the OpenID Foundation (December 2023):

![OpenID Connect spec map](https://openid.net/wp-content/uploads/2023/06/OpenIDConnect-Map-December2023.png)

*Image: openid.net.* Core defines the flows and ID token; Discovery, Dynamic Registration, Session Management, Front-/Back-Channel Logout and others extend it.

## 11. Pitfalls

| Pitfall | Fix |
|---|---|
| Using the **access token** to identify the user | Use the **ID token** (`sub`) |
| Keying users on `email` | Key on `iss` + `sub`; emails change |
| Not checking `nonce` / `aud` / `iss` | Token injection / mix-up attacks |
| Sending the ID token to APIs | APIs should take access tokens |
| Trusting `email_verified` blindly | Check it before linking accounts |
| Not handling key rotation | Cache JWKS but refetch on unknown `kid` |
| Assuming logout at the app logs out of the OP | Implement RP-initiated / back-channel logout |

## 12. Interview Q&A

**Q: What does OIDC add to OAuth?**
The ID token (signed JWT with user identity), the `openid` scope, UserInfo endpoint, discovery and standard claims.

**Q: What is `sub`?**
The unique, stable identifier of the user at that issuer. Not reassigned; use `(iss, sub)` as the key.

**Q: Difference between `state` and `nonce`?**
`state` binds the *request/response* to the browser session (CSRF). `nonce` binds the *ID token* to the session (replay).

**Q: Why not use the access token as proof of login?**
It's meant for the resource server, doesn't convey identity, and may be opaque. A token stolen from another app could be used to "log in" (confused-deputy).

**Q: How does the client get the OP's public keys?**
Via `jwks_uri` from the discovery document; cached, refreshed on unknown `kid`.

**Q: OIDC vs SAML?**
Both do SSO; OIDC is JSON/JWT, REST based and mobile-friendly; SAML is XML, enterprise-legacy.

## 13. Key takeaways
- OIDC = **OAuth 2.0 + `openid` scope + ID token**.
- The ID token is a **signed JWT for the client**; the access token is **for the API**.
- Use **Authorization Code + PKCE**, `state` **and** `nonce`.
- Verify signature via JWKS; check `iss`, `aud`, `exp`, `nonce`.
- Identify users by `iss` + `sub`.

---

## Sources
- How OpenID Connect Works — <https://openid.net/developers/how-connect-works/> (flow diagram and spec map images)
- OpenID Connect Core 1.0 — <https://openid.net/specs/openid-connect-core-1_0.html>
- OAuth 2.0 overview — <https://oauth.net/2/>

> **Note on provenance:** The definitions, ID-token claim list (`iss`, `sub`, `aud`, `exp`, `iat`, `auth_time`, `nonce`, `acr`, `amr`, `azp`), flow/`response_type` mapping, scopes, `prompt`/`max_age` parameters, discovery path and "ID tokens MUST be signed with JWS" come from the OpenID pages/spec fetched. The two images are the OpenID Foundation's, and both URLs returned HTTP 200 when checked. The Mermaid diagrams, JSON example values, comparison tables, pitfalls and Q&A are author synthesis/general knowledge.
