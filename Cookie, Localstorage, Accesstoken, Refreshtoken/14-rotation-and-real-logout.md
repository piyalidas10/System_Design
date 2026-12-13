# Chapter 14: Rotation and Real Logout

> [← Previous: When the Access Token Expires](./13-when-the-access-token-expires.md) | [Index](./README.md) | [Next: The Deployment Trap →](./15-the-deployment-trap.md)

**Timestamp:** 14:23 – 15:33

## Summary

### Refresh token rotation

Every time Emma's refresh token is used, the server gives her a **brand new one** and the **old one stops working**.

- The server keeps a record of refresh tokens in **MongoDB**, ideally **hashed**, just like passwords.
- This brings a little state back, but **only for refreshes** (every ~15 minutes), not on every request.

### Why maintain refresh tokens in a database?
Unlike access-token validation, refresh-token validation needs server-side session state.

For example, MongoDB or PostgreSQL can store:

|User ID | Refresh Token Hash |	Status
| ------ | ------------------ | ----------------- |
| 101	 | Hash-A	          | Revoked
| 101	 | Hash-B	          | Active

### Reuse detection

1. An attacker somehow steals Emma's refresh token and uses it. The server issues a new one to the attacker and invalidates the old one.
2. Later, Emma's app tries to use the **same old token**.
3. The server sees a token that was **already used**. That can only mean someone else has a copy.
4. It **cancels every session Emma has everywhere** and asks her to log in again.

### Logout finally means something

When Emma clicks log out:

- The server **deletes her refresh token from the database**.
- The server **clears the cookie**.
- Whatever copies exist anywhere are **dead within 15 minutes at most** (the access token lifetime).

1. React calls the logout API.
2. Server revokes the refresh session.
3. Server clears the refresh cookie.
4. React clears the access token from memory.

The setup is solid. Then you deploy it, and login breaks.

## Diagram: rotation

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server
    participant DB as MongoDB (hashed refresh tokens)

    C->>S: POST /refresh with RT1
    S->>DB: Is RT1 valid and unused?
    DB-->>S: Yes
    S->>DB: Mark RT1 used, store hash of RT2
    S-->>C: New access token + Set-Cookie RT2
```

## Diagram: reuse detection

```mermaid
sequenceDiagram
    autonumber
    participant A as Attacker
    participant E as Emma's App
    participant S as Server
    participant DB as MongoDB

    A->>S: POST /refresh with stolen RT1
    S->>DB: RT1 valid
    S-->>A: Access token + RT2
    E->>S: POST /refresh with RT1 (old)
    S->>DB: RT1 already used
    S->>DB: Revoke ALL of Emma's refresh tokens
    S-->>E: 401 - please log in again
    Note over A,S: RT2 is revoked too - attacker locked out
```

## Diagram: real logout

```mermaid
flowchart LR
    L["Emma clicks Log out"] --> D["Server deletes refresh token from DB"]
    D --> C["Server clears the cookie"]
    C --> X["Any stolen copy is dead"]
    X --> T["Existing access token dies within 15 min"]
```

---

> [← Previous: When the Access Token Expires](./13-when-the-access-token-expires.md) | [Index](./README.md) | [Next: The Deployment Trap →](./15-the-deployment-trap.md)
