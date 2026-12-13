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

- [ ] No long-lived token in `localStorage` or `sessionStorage`.
- [ ] Refresh token in an `HttpOnly`, `Secure`, `SameSite` cookie, with a restricted `path`.
- [ ] Access token short-lived (about 15 minutes) and held in memory.
- [ ] Refresh token rotation with reuse detection; tokens hashed in the database.
- [ ] Logout deletes the server-side refresh token and clears the cookie.
- [ ] XSS prevention: sanitize HTML, update dependencies, add CSP (`helmet`).
- [ ] Front end and API on the same site; CORS uses an exact origin with credentials; `trust proxy` set behind proxies.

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
