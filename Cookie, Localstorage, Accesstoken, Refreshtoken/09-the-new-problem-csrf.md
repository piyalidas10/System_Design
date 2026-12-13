# Chapter 9: The New Problem — CSRF

> [← Previous: What httpOnly Doesn't Fix](./08-what-httponly-doesnt-fix.md) | [Index](./README.md) | [Next: SameSite →](./10-samesite.md)

**Timestamp:** 8:35 – 9:43

## Summary

The browser attaches cookies **automatically**. That is the whole point, but it attaches them to **every request to your server, no matter which website started it**.

CSRF stands for Cross-Site Request Forgery.

It occurs when an attacker tricks a user's browser into making an unwanted request to a website where the user is already authenticated.

### Scenario

1. Emma is logged into your task manager.
2. In another tab, she opens a sketchy website.
3. Hidden on that page is a form that posts to your API to **delete all of Emma's tasks**.
4. Emma never clicks anything. The form submits itself.
5. The browser, trying to be helpful, attaches Emma's cookie.
6. Your server sees a valid cookie and deletes everything.

This is **Cross-Site Request Forgery (CSRF)**. The attacker never sees the cookie. They don't need to. They just trick the browser into using it.

### The trade-off

| Storage | XSS | CSRF |
| ------- | --- | ---- |
| `localStorage` + `Authorization` header | **Steals** the token | **Not applicable** (nothing is sent automatically) |
| `HttpOnly` cookie | Can't steal it | **Can borrow it** |

Did we just trade one problem for another? Luckily, browsers gave us a fix: the third flag.

## Diagram: CSRF attack

```mermaid
sequenceDiagram
    autonumber
    participant E as Emma's Browser
    participant T as Task Manager (api.taskapp.com)
    participant M as Sketchy Website

    E->>T: Logged in - session cookie stored
    E->>M: Emma opens another tab
    M-->>E: Page with hidden auto-submitting form
    E->>T: POST /tasks/delete-all (browser attaches Emma's cookie)
    T->>T: Valid cookie - looks legitimate
    T-->>E: All tasks deleted
    Note over M: Attacker never saw the cookie
```

---

> [← Previous: What httpOnly Doesn't Fix](./08-what-httponly-doesnt-fix.md) | [Index](./README.md) | [Next: SameSite →](./10-samesite.md)
