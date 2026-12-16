# Where Should You Store Tokens? — localStorage vs Cookies vs Memory (MERN)

This directory explains why storing JWTs in `localStorage` is risky, how XSS and CSRF fit in, and the token-storage setup recommended for MERN apps. Each chapter has its own file with a summary and diagrams.

**Running example:** Emma uses a Task Manager app (React + Express + MongoDB).


Stop Storing JWTs in localStorage (Do This Instead) : https://www.youtube.com/watch?v=7Nn7q5G11jk

---

## Chapters

| #  | Chapter | Time | Topic |
| -- | ------- | ---- | ----- |
| 01 | [Intro: One Line of Code Steals Emma's Login](./01-intro-one-line-steals-login.md) | 0:00 | The attack in one picture |
| 02 | [Why Everyone Uses localStorage](./02-why-everyone-uses-localstorage.md) | 1:02 | Convenience, JWT as a key card |
| 03 | [Who Can Read localStorage](./03-who-can-read-localstorage.md) | 2:06 | Every script on the page shares it |
| 04 | [How a Script Gets In (XSS)](./04-how-a-script-gets-in-xss.md) | 3:04 | `dangerouslySetInnerHTML`, npm supply chain |
| 05 | [Why a Stolen JWT Hurts So Much](./05-why-a-stolen-jwt-hurts.md) | 4:19 | Stateless tokens, useless logout |
| 06 | [Three Places to Keep a Token](./06-three-places-to-keep-a-token.md) | 5:23 | Web storage, memory, cookie |
| 07 | [httpOnly Cookies](./07-httponly-cookies.md) | 6:16 | `HttpOnly` + `Secure` |
| 08 | [What httpOnly Doesn't Fix](./08-what-httponly-doesnt-fix.md) | 7:20 | Steal vs use; CSP and `helmet` |
| 09 | [The New Problem: CSRF](./09-the-new-problem-csrf.md) | 8:35 | Cookies sent automatically |
| 10 | [SameSite](./10-samesite.md) | 9:43 | `Strict`, `Lax`, `None` |
| 11 | [Access Token + Refresh Token](./11-access-token-refresh-token.md) | 10:58 | Memory + cookie split |
| 12 | [The Login Flow](./12-the-login-flow.md) | 12:09 | Login and silent refresh on reload |
| 13 | [When the Access Token Expires](./13-when-the-access-token-expires.md) | 13:14 | Axios interceptor, single refresh in flight |
| 14 | [Rotation and Real Logout](./14-rotation-and-real-logout.md) | 14:23 | Refresh rotation, reuse detection |
| 15 | [The Deployment Trap](./15-the-deployment-trap.md) | 15:33 | Cross-site cookies, Safari, CORS, `trust proxy` |
| 16 | [What I'd Actually Use](./16-what-id-actually-use.md) | 16:53 | Decision guide |
| 17 | [Wrap-Up](./17-wrap-up.md) | 18:02 | Checklist |

> The source transcript contains 17 chapters (not 16), so there are 17 files.

---

## Learning Path

```mermaid
flowchart LR
    subgraph P1["The Problem"]
        C1["1 Intro"] --> C2["2 Why localStorage"] --> C3["3 Who can read"] --> C4["4 XSS"] --> C5["5 Stolen JWT"]
    end
    subgraph P2["The Cookie Fix"]
        C6["6 Three places"] --> C7["7 httpOnly"] --> C8["8 Limits"] --> C9["9 CSRF"] --> C10["10 SameSite"]
    end
    subgraph P3["The Full Setup"]
        C11["11 Access + Refresh"] --> C12["12 Login flow"] --> C13["13 Expiry"] --> C14["14 Rotation"]
    end
    subgraph P4["Real World"]
        C15["15 Deployment"] --> C16["16 What to use"] --> C17["17 Wrap-up"]
    end
    C5 --> C6
    C10 --> C11
    C14 --> C15
```

---

## Quick Reference

| Storage option | Stolen by XSS? | Affected by CSRF? | Survives refresh? |
| -------------- | -------------- | ----------------- | ----------------- |
| `localStorage` | **Yes** | No | Yes |
| `sessionStorage` | **Yes** | No | Until tab closes |
| Memory (variable / React state) | Hard (no storage key) | No | No |
| `HttpOnly` cookie | **No** (but can be used while tab is open) | **Yes** unless `SameSite` or CSRF token | Yes |

| Cookie flag | Protects against |
| ----------- | ---------------- |
| `HttpOnly` | Theft by scripts |
| `Secure` | Snooping on non-HTTPS networks |
| `SameSite` | Cross-site request forgery |

## Recommended setups

| Situation | Setup |
| --------- | ----- |
| React + API on the same site | One `HttpOnly` + `Secure` + `SameSite=Lax` cookie |
| API also serves mobile or other bearer-token clients | Access token in memory + refresh token in `HttpOnly` cookie with rotation |
| Prototype, hackathon, short-lived internal tool | `localStorage` is an acceptable shortcut |

## Related

- [Security Web Threats](../Security%20Web%20Threats/README.md): XSS, CSRF, SSRF, SQL injection and CORS compared.
