# Chapter 16: What I'd Actually Use

> [← Previous: The Deployment Trap](./15-the-deployment-trap.md) | [Index](./README.md) | [Next: Wrap-Up →](./17-wrap-up.md)

**Timestamp:** 16:53 – 18:02

## Summary

Which setup should you actually use? It depends on your situation.

### 1. React app and API are one project on the same site (most MERN apps)

Keep it simple:

- Put the token (or a session ID) in **one `HttpOnly`, `Secure`, `SameSite=Lax` cookie**.
- **No** `localStorage`.
- **No** interceptors.
- **No** refresh logic.
- The browser does the work, and you are protected against **theft** and **forgery**.

### 2. Your API also serves a mobile app or other clients that need a bearer token

Use the **two-token setup**:

- **Access token in memory.**
- **Refresh token in an `HttpOnly` cookie, with rotation** and server-side storage.

### 3. When `localStorage` is fine

- A **prototype**
- A **hackathon project**
- An **internal tool** where the token is short-lived and there is nothing valuable behind it

If you understand the trade, it is a reasonable shortcut.

> The problem was never `localStorage` itself. It's storing a **long-lived key card** where any script can pick it up and walk away with it.

## Diagram: decision guide

```mermaid
flowchart TD
    S["Start: where should I keep my token?"] --> Q1{"Is it a prototype, hackathon or internal tool with a short-lived token and nothing valuable behind it?"}
    Q1 -->|"Yes"| R3["localStorage is an acceptable shortcut"]
    Q1 -->|"No"| Q2{"Does the API also serve mobile apps or other clients that need a bearer token?"}
    Q2 -->|"Yes"| R2["Two-token setup:<br/>access token in memory<br/>refresh token in HttpOnly cookie with rotation"]
    Q2 -->|"No"| Q3{"React app and API on the same site?"}
    Q3 -->|"Yes"| R1["One HttpOnly + Secure + SameSite=Lax cookie<br/>No localStorage, no interceptors, no refresh logic"]
    Q3 -->|"No"| F["Put them on the same site first<br/>shared parent domain or proxy rewrite"]
    F --> R1
```

## Comparison

| Setup | Complexity | Theft protection | Forgery protection | Best for |
| ----- | ---------- | ---------------- | ------------------ | -------- |
| Single `HttpOnly` + `Secure` + `SameSite=Lax` cookie | Low | Yes | Yes | Same-site MERN apps |
| Access token in memory + refresh cookie with rotation | Higher | Yes | Yes | APIs with mobile or other bearer-token clients |
| `localStorage` | Lowest | No | N/A | Prototypes, hackathons, short-lived internal tools |

---

> [← Previous: The Deployment Trap](./15-the-deployment-trap.md) | [Index](./README.md) | [Next: Wrap-Up →](./17-wrap-up.md)
