# Chapter 6: Three Places to Keep a Token

> [← Previous: Why a Stolen JWT Hurts So Much](./05-why-a-stolen-jwt-hurts.md) | [Index](./README.md) | [Next: httpOnly Cookies →](./07-httponly-cookies.md)

**Timestamp:** 5:23 – 6:16

## Summary

There are really three options for where a browser can keep a token.

| # | Option | Survives refresh? | Readable by any page script? | Notes |
| - | ------ | ----------------- | ---------------------------- | ----- |
| 1 | **Web storage** (`localStorage` / `sessionStorage`) | `localStorage`: yes. `sessionStorage`: until tab closes | **Yes** | `sessionStorage` clears when the tab closes, which sounds safer, but a script can still read it with one line. *Same problem, shorter life.* |
| 2 | **Plain memory** (JS variable, React state or context) | **No** | Only if the script can reach your variable | Nothing is written to disk. |
| 3 | **Cookie** with three special flags | Yes | **No**, when `HttpOnly` is set | Most developers have used cookies, but few have used the three flags on purpose. |

The three flags work together to solve the exact problem from the previous chapters:

- `HttpOnly`: against theft.
- `Secure`: against snooping.
- `SameSite`: against forgery.

Start with the strongest one, the flag that makes the token invisible to JavaScript.

### 1. localStorage
```
localStorage.setItem('token', token);
```

- Persistent storage.
- Survives browser refresh.
- Vulnerable to token theft through XSS.

### 2. sessionStorage
```
sessionStorage.setItem('token', token);
```

- Generally survives page refresh.
- Cleared when the tab's page session ends.
- Still accessible to JavaScript.
- Does not solve the XSS token-theft problem.

### 3. JavaScript Memory
```
let accessToken = null;

accessToken = response.data.accessToken;
```

- Stored in a JavaScript variable.
- Lost when the page reloads.
- Not persisted to browser storage.
- Still accessible to malicious JavaScript executing in the same page.

### 4. HTTP-only Cookie
A cookie configured with the HttpOnly flag cannot be read through JavaScript APIs such as document.cookie.

The browser automatically manages and sends it according to its cookie rules.


## Diagram: the three options

```mermaid
flowchart TD
    T["Where do I keep the token?"] --> W["1. Web storage"]
    T --> M["2. Memory"]
    T --> C["3. Cookie with flags"]

    W --> W1["localStorage - persistent"]
    W --> W2["sessionStorage - cleared on tab close"]
    W1 --> WR["Any script can read it - risky"]
    W2 --> WR

    M --> M1["JS variable / React state / context"]
    M1 --> M2["Not on disk - lost on refresh"]

    C --> C1["HttpOnly - JS cannot read"]
    C --> C2["Secure - HTTPS only"]
    C --> C3["SameSite - controls cross-site sending"]
```

---

> [← Previous: Why a Stolen JWT Hurts So Much](./05-why-a-stolen-jwt-hurts.md) | [Index](./README.md) | [Next: httpOnly Cookies →](./07-httponly-cookies.md)
