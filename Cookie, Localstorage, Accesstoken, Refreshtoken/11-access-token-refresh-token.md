# Chapter 11: Access Token + Refresh Token

> [← Previous: SameSite](./10-samesite.md) | [Index](./README.md) | [Next: The Login Flow →](./12-the-login-flow.md)

**Timestamp:** 10:58 – 12:09

## Summary

Instead of one long-lived token, Emma gets **two**.

| | **Access token** | **Refresh token** |
| - | ---------------- | ----------------- |
| Purpose | Checked by your API on **every request** | Has exactly one job: **get a new access token** when the old one runs out |
| Lifetime | **Short**, about 15 minutes | **Long**, e.g. 7 days |
| If stolen | Useless almost right away | Valuable, so it is protected harder |
| Where it lives | **Memory** (a variable in your React app) | **`HttpOnly`, `Secure`, `SameSite` cookie** |
| How it is sent | `Authorization` header, so it is **never sent automatically** and CSRF can't use it | Browser attaches the cookie automatically, but only to the refresh endpoint |

### Extra hardening

Limit the cookie **`path`** so the browser only sends the refresh token to your refresh endpoint and nowhere else.

```js
res.cookie("refreshToken", refreshToken, {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
  path: "/api/auth/refresh",       // only sent to the refresh endpoint
  maxAge: 7 * 24 * 60 * 60 * 1000, // 7 days
});
```

Because the access token isn't sitting in storage, there is **no one-line way to grab it**.

### Why split the tokens?
The access token is short-lived, so exposure has a limited lifetime.

The refresh token is more valuable and receives additional protection through HTTP-only cookies and server-side session management.

### Hotel analogy

The **access card** opens your room for 15 minutes. The **master pass** stays locked at the front desk.

## Diagram: where each token lives

```mermaid
flowchart LR
    subgraph Browser
        subgraph Mem["JS Memory - React state or context"]
            AT["Access token<br/>15 min"]
        end
        subgraph CJ["Cookie jar - HttpOnly, Secure, SameSite, path=/api/auth/refresh"]
            RT["Refresh token<br/>7 days"]
        end
    end

    AT -->|"Authorization: Bearer"| API["Any API endpoint"]
    RT -->|"Cookie - refresh path only"| REF["POST /api/auth/refresh"]
    REF -->|"New access token"| AT
```

---

> [← Previous: SameSite](./10-samesite.md) | [Index](./README.md) | [Next: The Login Flow →](./12-the-login-flow.md)
