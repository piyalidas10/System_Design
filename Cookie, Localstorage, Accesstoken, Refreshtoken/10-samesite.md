# Chapter 10: SameSite

> [← Previous: The New Problem — CSRF](./09-the-new-problem-csrf.md) | [Index](./README.md) | [Next: Access Token + Refresh Token →](./11-access-token-refresh-token.md)

**Timestamp:** 9:43 – 10:58

## Summary

`SameSite` tells the browser **when to send the cookie**.

| Value | Behaviour | Result |
| ----- | --------- | ------ |
| **`Strict`** | Cookie is sent only when the request comes **from your own site**. | The sketchy website's hidden form is sent **without** the cookie, so the API sees nobody logged in. |
| **`Lax`** | Almost as strict, but the cookie still comes along when Emma **clicks a normal link** to your app from somewhere else, so she arrives logged in. | Cross-site form posts and background requests still go **without** the cookie. |
| **`None`** | Cookie is sent **everywhere, on every cross-site request**. Requires the `Secure` flag. | Use only when you have no choice. Add extra CSRF protection: a **CSRF token** or checking the **Origin header** on every request. |

Modern browsers already treat cookies as **`Lax`** if you don't say otherwise.

### The three flags together

| Flag | Protects against |
| ---- | ---------------- |
| `HttpOnly` | **Theft** |
| `Secure` | **Snooping** |
| `SameSite` | **Forgery** |

Now we can build the setup that uses all of this. It starts by splitting one token into two.

## Diagram: what the browser does per SameSite value

```mermaid
flowchart TD
    R["Request to your API"] --> Q{"Where did the request originate?"}
    Q -->|"Your own site"| OK["Cookie sent - all modes"]
    Q -->|"Another site"| X{"SameSite value"}
    X -->|"Strict"| N1["Cookie NOT sent"]
    X -->|"Lax"| L{"Type of request"}
    L -->|"Top-level link click"| Y1["Cookie sent"]
    L -->|"Form POST or background request"| N2["Cookie NOT sent"]
    X -->|"None + Secure"| Y2["Cookie sent - add CSRF token or Origin check"]
```

---

> [← Previous: The New Problem — CSRF](./09-the-new-problem-csrf.md) | [Index](./README.md) | [Next: Access Token + Refresh Token →](./11-access-token-refresh-token.md)
