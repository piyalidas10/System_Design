# Chapter 3: Who Can Read localStorage

> [← Previous: Why Everyone Uses localStorage](./02-why-everyone-uses-localstorage.md) | [Index](./README.md) | [Next: How a Script Gets In (XSS) →](./04-how-a-script-gets-in-xss.md)

**Timestamp:** 2:06 – 3:04

## Summary

Here is the part most tutorials skip: **`localStorage` isn't private to your code. It's private to your website.**

Any JavaScript running on your page can read it:

- Components you wrote.
- Every **npm package** in your bundle.
- Every **analytics script**.
- Every **chat widget**.
- Every **ad or tracking tag** someone adds to the page later.

They all run with the **same permissions as your own code**. For all of them, reading Emma's token is exactly one line:

```js
localStorage.getItem("token");
```

- No permission prompt.
- No warning in the console.
- No automatic notification.
- No special authorization required.
- Nothing in your server logs.

From the browser's point of view, that script belongs to your site, so it is allowed.

> Your token is only as safe as the **least trustworthy script** on your page.

This raises the question: how does a script you didn't write end up running on your page at all?

## Diagram: everything on the page shares one storage

```mermaid
flowchart TD
    LS[("localStorage<br/>token = eyJhbGciOi...")]

    subgraph Page["Your website - one origin"]
        A["Your React components"]
        B["npm packages in the bundle"]
        C["Analytics script"]
        D["Chat widget"]
        E["Ad / tracking tag added later"]
    end

    A -->|"getItem - allowed"| LS
    B -->|"getItem - allowed"| LS
    C -->|"getItem - allowed"| LS
    D -->|"getItem - allowed"| LS
    E -->|"getItem - allowed"| LS
```

---

> [← Previous: Why Everyone Uses localStorage](./02-why-everyone-uses-localstorage.md) | [Index](./README.md) | [Next: How a Script Gets In (XSS) →](./04-how-a-script-gets-in-xss.md)
