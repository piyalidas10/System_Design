# Chapter 1: Intro — One Line of Code Steals Emma's Login

> [← Index](./README.md) | [Next: Why Everyone Uses localStorage →](./02-why-everyone-uses-localstorage.md)

**Timestamp:** 0:00 – 0:57

## Summary

Emma logs into your Task Manager app. Her token goes where it almost always goes: **`localStorage`**. Almost every MERN tutorial does this.

Somewhere on that page, one line of JavaScript you didn't write runs. It reads the token and quietly sends it to someone else's server. That person is now **Emma, from another country, on another device, for the next 7 days.**

- When Emma clicks **log out**, nothing changes for the attacker. Their copy still works.
- No password was stolen.
- No database was hacked.
- Just one line of code reading one value from the one place every tutorial told you to put it.

## What this series covers

1. Exactly how the theft happens.
2. Where tokens should live instead.
3. The setup recommended for every MERN app today.
4. The one case where `localStorage` is actually fine.

## Diagram: the attack in one picture

```mermaid
sequenceDiagram
    autonumber
    participant Emma as Emma's Browser
    participant App as Task Manager Page
    participant Evil as Attacker's Server

    Emma->>App: Logs in
    App->>Emma: Token saved in localStorage
    Note over App: A script you did not write runs on the page
    App->>App: localStorage.getItem("token")
    App->>Evil: Sends Emma's token
    Note over Evil: Attacker is now "Emma" for 7 days
    Emma->>App: Clicks Log out (deletes only Emma's copy)
    Evil->>App: Uses stolen copy - still works
```

---

> [← Index](./README.md) | [Next: Why Everyone Uses localStorage →](./02-why-everyone-uses-localstorage.md)
