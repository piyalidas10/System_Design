# Chapter 12: The Login Flow

> [← Previous: Access Token + Refresh Token](./11-access-token-refresh-token.md) | [Index](./README.md) | [Next: When the Access Token Expires →](./13-when-the-access-token-expires.md)

**Timestamp:** 12:09 – 13:14

## Summary

### Login

1. Emma enters her email and password.
2. The Express server checks them, then does **two things at once**:
   - Sets the **refresh token** as an `HttpOnly` cookie.
   - Sends the **access token** in the response body.
3. The React app stores the access token **in memory** (for example in an Auth context) and uses it for every API call.

React stores access token in memory
```
let accessToken = response.data.accessToken;
```

API requests use the access token
```
axios.get('/api/tasks', {
  headers: {
    Authorization: `Bearer ${accessToken}`
  }
});
```

### Page refresh

Everything in memory is gone, including the access token. So when the app starts, **before it shows anything**:

1. It makes one quiet call to the **refresh endpoint**. The refresh cookie remains available according to its expiry and browser cookie rules.
```
POST /api/auth/refresh
```
2. The browser attaches the refresh cookie automatically.
3. The server checks it and replies with a **fresh access token**.
4. Emma sees a loading spinner for a split second, then she is back in her tasks, logged in. She never typed her password again.

> That's the trick that makes memory storage practical: **memory forgets on every refresh, and the cookie remembers for it.**

## Diagram: login

```mermaid
sequenceDiagram
    autonumber
    participant E as Emma
    participant R as React App
    participant S as Express Server

    E->>R: Enters email and password
    R->>S: POST /login
    S->>S: Verify credentials
    S-->>R: Set-Cookie refreshToken (HttpOnly) + body { accessToken }
    R->>R: Keep accessToken in memory (Auth context)
    R->>S: API calls with Authorization: Bearer accessToken
```

## Diagram: page refresh (silent re-login)

```mermaid
sequenceDiagram
    autonumber
    participant E as Emma
    participant R as React App
    participant S as Express Server

    E->>R: Presses refresh - memory wiped
    R->>R: App starts - show loading spinner
    R->>S: POST /refresh (browser attaches refresh cookie)
    S->>S: Validate refresh token
    S-->>R: New access token
    R->>R: Store in memory, hide spinner
    R-->>E: Tasks shown - still logged in
```

---

> [← Previous: Access Token + Refresh Token](./11-access-token-refresh-token.md) | [Index](./README.md) | [Next: When the Access Token Expires →](./13-when-the-access-token-expires.md)
