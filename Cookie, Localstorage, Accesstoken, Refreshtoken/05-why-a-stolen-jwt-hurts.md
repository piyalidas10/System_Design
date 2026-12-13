# Chapter 5: Why a Stolen JWT Hurts So Much

> [← Previous: How a Script Gets In (XSS)](./04-how-a-script-gets-in-xss.md) | [Index](./README.md) | [Next: Three Places to Keep a Token →](./06-three-places-to-keep-a-token.md)

**Timestamp:** 4:19 – 5:23

## Summary

A JWT is **not stored by the server**. The server only checks the signature. That makes it fast and scalable, but it is also the problem.

JWT authentication is often described as stateless authentication.

The server verifies the JWT signature and its claims rather than looking up a session record on every request.

**What happens when a JWT is stolen?**
1. Emma logs in.
2. Server generates a JWT.
3. Emma's browser stores it in localStorage.
4. Attacker steals the JWT.
5. Attacker sends the JWT to the API.
6. Server verifies its signature.
7. Server accepts the request if the token is still valid.

The server cannot automatically distinguish Emma's original token from the attacker's copied token.

- When an attacker sends Emma's stolen token from their laptop, the server checks the signature, sees it is valid, and lets them in.
- The server **cannot tell the difference** between Emma and someone holding Emma's key card.
- The token keeps working **until it expires**. In many tutorials that is **7 or 30 days**.

### Logging out doesn't help

In most apps, log out just **removes the token from `localStorage`**. That deletes Emma's copy. **The attacker's copy still works.**

### Changing the password doesn't help either

Unless you built a way to reject old tokens, which most apps haven't.

Changing the password does not automatically invalidate already-issued JWTs unless the application implements additional revocation or validation mechanisms.

> The danger isn't that a script can do something while Emma's tab is open. It's that **the token can be carried away and used anywhere for days**.

If `localStorage` is the problem, where else can a browser keep a token?

## Diagram: why the server can't tell them apart

```mermaid
sequenceDiagram
    autonumber
    participant E as Emma
    participant A as Attacker
    participant S as Server (stateless JWT check)

    Note over E,A: Attacker already copied Emma's token
    E->>S: Request + token
    S->>S: Signature valid, not expired
    S-->>E: 200 OK
    A->>S: Request + same token (from another country)
    S->>S: Signature valid, not expired
    S-->>A: 200 OK
    E->>E: Log out - deletes local copy only
    A->>S: Request + same token
    S-->>A: 200 OK (still valid until expiry)
```

```mermaid
timeline
    title Lifetime of a stolen long-lived JWT
    Day 0 : Token stolen
    Day 0 : Emma logs out - no effect on attacker
    Day 1-6 : Attacker acts as Emma
    Day 7 : Token finally expires
```

---

> [← Previous: How a Script Gets In (XSS)](./04-how-a-script-gets-in-xss.md) | [Index](./README.md) | [Next: Three Places to Keep a Token →](./06-three-places-to-keep-a-token.md)
