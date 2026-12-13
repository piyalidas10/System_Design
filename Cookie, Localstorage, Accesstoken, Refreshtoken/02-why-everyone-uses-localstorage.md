# Chapter 2: Why Everyone Uses localStorage

> [← Previous: Intro](./01-intro-one-line-steals-login.md) | [Index](./README.md) | [Next: Who Can Read localStorage →](./03-who-can-read-localstorage.md)

**Timestamp:** 1:02 – 2:06

## Summary

When Emma logs in:

1. Your Express server checks her password.
2. It signs a **JWT** and sends it back in the response.
3. Your React app needs to keep that token somewhere, because every later request must prove who Emma is.
4. You write one line: `localStorage.setItem("token", token)`.
5. On every request, Axios reads it back and puts it in the `Authorization: Bearer <token>` header.

**When Emma logs in, the authentication flow looks like this:**
```
React Application
       |
       | 1. Email + Password
       v
Express Authentication API
       |
       | 2. Validate credentials
       | 3. Generate JWT
       v
React Application
       |
       | 4. Store JWT
       v
localStorage
```


```js
// after login
localStorage.setItem("token", token);

// on every request
axios.interceptors.request.use((config) => {
  config.headers.Authorization = `Bearer ${localStorage.getItem("token")}`;
  return config;
});
```

### Why it is so popular

- It is **one line of code**.
- It **survives a page refresh**.
- It **survives closing the browser**. Emma opens the app tomorrow and she is still logged in.

### The JWT idea (hotel key card)

The server doesn't remember anything. **The token itself is the proof.** The front desk doesn't check who you are every time. Whoever holds the card gets into the room.

JWT stands for JSON Web Token.

Think of JWT as a hotel key card.
- The hotel front desk issues a key card.
- The key card provides access to a room.
- Whoever holds the valid key card can enter.
Similarly, whoever possesses a valid JWT can authenticate as the token's owner.

> The real question isn't whether your token works. It's **who else can pick it up**.

## Diagram: the typical localStorage flow

```mermaid
sequenceDiagram
    autonumber
    participant R as React App
    participant S as Express Server

    R->>S: POST /login (email, password)
    S->>S: Verify password, sign JWT
    S-->>R: 200 OK + JWT in response body
    R->>R: localStorage.setItem("token", jwt)
    loop Every API call
        R->>R: Read token from localStorage
        R->>S: Request + Authorization: Bearer jwt
        S->>S: Verify signature (no lookup)
        S-->>R: Response
    end
```

---

> [← Previous: Intro](./01-intro-one-line-steals-login.md) | [Index](./README.md) | [Next: Who Can Read localStorage →](./03-who-can-read-localstorage.md)
