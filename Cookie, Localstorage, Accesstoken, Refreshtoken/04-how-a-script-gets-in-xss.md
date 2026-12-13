# Chapter 4: How a Script Gets In (XSS)

> [← Previous: Who Can Read localStorage](./03-who-can-read-localstorage.md) | [Index](./README.md) | [Next: Why a Stolen JWT Hurts So Much →](./05-why-a-stolen-jwt-hurts.md)

**Timestamp:** 3:04 – 4:19

## Summary

The name for this is **Cross-Site Scripting (XSS)**: an attacker gets their JavaScript to run inside your website.

### Example: Task Manager application
Suppose users can add task descriptions using HTML or Markdown.

A developer uses React's:
```
<div
  dangerouslySetInnerHTML={{
    __html: taskDescription
  }}
/>
```

An attacker saves malicious content that executes when another user opens the task.

React normally protects against HTML injection when rendering text through JSX expressions.

For example:
```
<div>{taskDescription}</div>
```

### React helps, but not completely

When you render text with curly braces, React **escapes** it. A task titled with a `<script>` tag just shows up as plain text.

Real apps poke holes in that protection.

### How XSS steals a JWT
```
Attacker injects malicious JavaScript
             |
             v
Emma opens the affected page
             |
             v
JavaScript executes in browser
             |
             v
Reads localStorage token
             |
             v
Sends token to attacker's server
             |
             v
Attacker impersonates Emma
```

### Path 1: unsafe HTML rendering

Say your task manager lets people write task descriptions in Markdown, and you render the HTML with `dangerouslySetInnerHTML`.

1. A teammate saves a description containing a hidden `<img>` tag with a malicious handler.
2. Emma opens that task.
3. The attacker's code runs in her browser.

### Path 2: supply-chain attack (no change to your app)

In **September 2025**, attackers hijacked popular npm packages such as **Chalk** and **Debug**, which have billions of downloads every week, and slipped in code that ran inside users' browsers.

> You didn't write a single bad line. You just ran `npm install`.

Once a script like that runs, a token in `localStorage` is the **easiest prize on the page**.

> Key takeaway: XSS can compromise authentication even when your own application code appears trustworthy.

But why is a stolen JWT so much worse than a stolen session?

## Diagram: two ways a script gets in

```mermaid
flowchart LR
    subgraph P1["Path 1 - Unsafe rendering"]
        A1["Teammate saves a Markdown task with a hidden img tag"] --> A2["App renders it with dangerouslySetInnerHTML"]
        A2 --> A3["Emma opens the task"]
    end

    subgraph P2["Path 2 - Supply chain"]
        B1["Attacker hijacks an npm package such as Chalk or Debug"] --> B2["Developer runs npm install"]
        B2 --> B3["Malicious code ships in the bundle"]
    end

    A3 --> X["Attacker JavaScript runs in Emma's browser"]
    B3 --> X
    X --> Y["Reads the token from localStorage"]
```

```mermaid
flowchart TD
    T["User text"] --> Q{"How is it rendered?"}
    Q -->|"JSX curly braces"| S["React escapes it - shown as plain text - safe"]
    Q -->|"dangerouslySetInnerHTML"| U["HTML is parsed - script can run - unsafe"]
```

---

> [← Previous: Who Can Read localStorage](./03-who-can-read-localstorage.md) | [Index](./README.md) | [Next: Why a Stolen JWT Hurts So Much →](./05-why-a-stolen-jwt-hurts.md)
