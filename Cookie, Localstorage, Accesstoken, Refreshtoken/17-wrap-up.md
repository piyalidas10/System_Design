# Chapter 17: Wrap-Up

> [← Previous: What I'd Actually Use](./16-what-id-actually-use.md) | [Index](./README.md)

**Timestamp:** 18:02 – 18:41

## Summary

Next time you write `localStorage.setItem("token", ...)`, pause and ask:

> *If a script I didn't write read this right now, what could it do, and for how long?*

If the answer is **"anything, for a week"**, then:

1. Move the long-lived token to an **`HttpOnly` cookie**.
2. Keep the **access token in memory**.
3. Put your **front end and API on the same site**.

Your app doesn't have to be perfect. It just has to make **stealing Emma's login a lot harder than one line of code**.

## Final checklist

- [ ] Avoid storing long-lived authentication tokens in `localStorage`.
- [ ] Use HTTP-only cookies for refresh tokens or server-side sessions.
- [ ] Use `Secure` cookies over HTTPS.
- [ ] Configure `SameSite` appropriately.
- [ ] Keep access tokens short-lived.
- [ ] Store access tokens in memory when using the two-token architecture.
- [ ] Implement refresh-token rotation.
- [ ] Revoke refresh sessions on logout.
- [ ] Implement XSS prevention.
- [ ] Implement CSRF protection.
- [ ] Configure CORS correctly.
- [ ] Deploy frontend and backend under the same site when possible.

## Diagram: the full recommended architecture

```mermaid
flowchart TD
    subgraph Client["Browser"]
        M["Access token in memory - 15 min"]
        C["Refresh token cookie - HttpOnly, Secure, SameSite"]
    end

    subgraph Server["Express API"]
        A["Auth middleware - verify access token"]
        R["Refresh endpoint - rotate and detect reuse"]
    end

    DB[("MongoDB - hashed refresh tokens")]

    M -->|"Authorization header"| A
    C -->|"Cookie - refresh path only"| R
    R <--> DB
    R -->|"New access token + new refresh cookie"| Client

    subgraph Defences["Layered defences"]
        D1["HttpOnly - theft"]
        D2["Secure - snooping"]
        D3["SameSite - forgery"]
        D4["CSP and sanitization - XSS"]
    end
```

---

> [← Previous: What I'd Actually Use](./16-what-id-actually-use.md) | [Index](./README.md)
