# Chapter 8: What httpOnly Doesn't Fix

> [← Previous: httpOnly Cookies](./07-httponly-cookies.md) | [Index](./README.md) | [Next: The New Problem — CSRF →](./09-the-new-problem-csrf.md)

**Timestamp:** 7:20 – 8:35

## Summary

<span style="font-size: 20px;">An `HttpOnly` cookie stops a script from **stealing** the token. It doesn't stop the script from **using** it.</span>

<span style="font-size: 20px;">If an attacker's code is running on Emma's page, it can still call your API, and the browser will happily attach her cookie. So **while that tab is open, the attacker can act as Emma**.</span>

```
fetch('/api/tasks/delete', {
  method: 'DELETE',
  credentials: 'include'
});
```

The browser can automatically attach Emma's cookie.

Therefore, the malicious script may perform actions as Emma while it executes in her browser.


### What changed

| | `localStorage` token | `HttpOnly` cookie |
| - | -------------------- | ----------------- |
| Attacker gets | A key card that works **anywhere for 7 days** | Access **only inside Emma's open tab, while it is open** |
| After Emma closes the tab | Attacker still has access | Attacker has **nothing** |

That is a huge reduction in damage. But it also tells you something important:

> **Storage isn't your real defense against XSS. Preventing XSS is.**

### How to prevent XSS

- **Sanitize** any HTML you render. Avoid unsafe HTML rendering.
- Keep your **dependencies updated**. Keep npm dependencies updated.
- Add a **Content Security Policy (CSP)**. In Express, the `helmet` package gives you a good one in a single line. It tells the browser exactly which scripts are allowed to run.
- Avoid unnecessary third-party scripts.

```js
import helmet from "helmet";
app.use(helmet());
```

Cookies also bring a new problem, caused by the very thing that makes them convenient.

> HTTP-only cookies reduce token theft, but preventing XSS remains essential.

## Diagram: steal vs use

```mermaid
flowchart LR
    subgraph L["Token in localStorage"]
        L1["XSS runs"] --> L2["Reads token"]
        L2 --> L3["Sends it to attacker's server"]
        L3 --> L4["Used from anywhere for days"]
    end

    subgraph H["Token in HttpOnly cookie"]
        H1["XSS runs"] --> H2["Cannot read token"]
        H1 --> H3["Calls API from Emma's open tab"]
        H3 --> H4["Browser attaches cookie"]
        H4 --> H5["Attacker acts as Emma only while the tab is open"]
    end
```

```mermaid
flowchart TD
    D["Defence against XSS"] --> D1["Sanitize rendered HTML"]
    D --> D2["Keep dependencies updated"]
    D --> D3["Content Security Policy via helmet"]
    D3 --> D4["Browser only runs allowed scripts"]
```

---

> [← Previous: httpOnly Cookies](./07-httponly-cookies.md) | [Index](./README.md) | [Next: The New Problem — CSRF →](./09-the-new-problem-csrf.md)
