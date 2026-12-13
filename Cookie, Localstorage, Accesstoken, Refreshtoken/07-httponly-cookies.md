# Chapter 7: httpOnly Cookies

> [← Previous: Three Places to Keep a Token](./06-three-places-to-keep-a-token.md) | [Index](./README.md) | [Next: What httpOnly Doesn't Fix →](./08-what-httponly-doesnt-fix.md)

**Timestamp:** 6:16 – 7:20

## Summary

When Emma logs in, instead of putting the token in the response body, the Express server **sets it as a cookie with the `HttpOnly` flag**.

- `HttpOnly` means **JavaScript can't see the cookie at all**.
- Your code can't read it, React can't read it, and the hijacked npm package can't read it.
- If a script asks for `document.cookie`, this cookie simply isn't in the list.

HTTP-only cookies help protect authentication tokens from being stolen through JavaScript.

### How it works ?
Instead of sending the token in the response body and storing it in localStorage, the Express server sets a cookie.

### How does the token reach the API?

**The browser handles it.** Every time your app makes a request to your server, the browser attaches the cookie automatically. Your Express middleware reads it, verifies it, and carries on as before.

### Add `Secure`

With the `Secure` flag, the cookie is only sent over **HTTPS**, so nobody on the café Wi-Fi can pick it up.

```js
res.cookie("token", jwt, {
  httpOnly: true,   // JS cannot read it
  secure: true,     // HTTPS only
  sameSite: "lax",  // see Chapter 10
});
```

### Understanding the three important flags
1. HttpOnly
```
httpOnly: true
```

Prevents JavaScript from reading the cookie through browser APIs.

2. Secure
```
secure: true
```

The browser sends the cookie only over HTTPS connections.

3. SameSite
```
sameSite: 'lax'
```

Controls when the browser sends cookies in cross-site contexts.

### How the authentication request works
```
React Application
       |
       | Login request
       v
Express Authentication API
       |
       | Set HTTP-only cookie
       v
Browser Cookie Storage
       |
       | Automatically attaches cookie
       v
Express API
       |
       | Verify authentication
       v
Protected Resource
```

> **Important: React cannot directly read the HTTP-only cookie. The browser handles it automatically.**

### Hotel analogy

The key card is now **locked inside the door**, and only the hotel's own system can use it. Nobody can slip it into their pocket.

Problem solved? Not quite. There is one honest limit.

## Diagram: cookie flow

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant JS as Page JavaScript
    participant S as Express Server

    B->>S: POST /login
    S-->>B: Set-Cookie: token=jwt#59; HttpOnly#59; Secure
    Note over B: Cookie stored by the browser, not by JS
    JS->>B: document.cookie
    B-->>JS: token is NOT listed
    B->>S: Any request - cookie attached automatically over HTTPS
    S->>S: Middleware reads and verifies cookie
    S-->>B: Response
```

---

> [← Previous: Three Places to Keep a Token](./06-three-places-to-keep-a-token.md) | [Index](./README.md) | [Next: What httpOnly Doesn't Fix →](./08-what-httponly-doesnt-fix.md)
