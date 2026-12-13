# Chapter 13: When the Access Token Expires

> [← Previous: The Login Flow](./12-the-login-flow.md) | [Index](./README.md) | [Next: Rotation and Real Logout →](./14-rotation-and-real-logout.md)

**Timestamp:** 13:14 – 14:23

## Summary

Emma is dragging a task to *done*. The app sends the request and the server replies **`401 Unauthorized`**. Her access token just expired. You don't want to kick her out to the login page.

### Axios response interceptor

A small function that sees every response before your components do. On a `401` it:

1. **Pauses.**
2. Calls the **refresh endpoint**.
3. Gets a **new access token**.
4. **Retries Emma's original request** with it.

Her task moves to done. She never saw a thing.

### The trap: parallel 401s

Emma's dashboard might fire **five requests at once**, and all five come back with `401`. If each triggers its own refresh, you send five refresh requests simultaneously and they can trip over each other.

**Fix: keep a single refresh in flight.**

- The first `401` starts the refresh.
- The other four **wait for the same result**.
- Then all of them retry.

### If the refresh itself fails

Emma's session really is over. Send her to the **login page**.

```js
let refreshPromise = null;

api.interceptors.response.use(
  (res) => res,
  async (error) => {
    const original = error.config;
    if (error.response?.status === 401 && !original._retry) {
      original._retry = true;
      try {
        refreshPromise ??= axios.post("/api/auth/refresh").finally(() => (refreshPromise = null));
        const { data } = await refreshPromise;
        setAccessToken(data.accessToken);
        original.headers.Authorization = `Bearer ${data.accessToken}`;
        return api(original);
      } catch {
        redirectToLogin();
      }
    }
    return Promise.reject(error);
  }
);
```

This handles expiry. But what if the refresh token itself gets stolen?

## Diagram: interceptor flow

```mermaid
flowchart TD
    A["App sends request"] --> B["Server responds"]
    B --> C{"Status 401?"}
    C -->|"No"| D["Return response to component"]
    C -->|"Yes"| E{"Refresh already in flight?"}
    E -->|"Yes"| F["Wait for the same refresh result"]
    E -->|"No"| G["Call POST /refresh"]
    G --> H{"Refresh succeeded?"}
    F --> H
    H -->|"Yes"| I["Store new access token"]
    I --> J["Retry original request"]
    J --> D
    H -->|"No"| K["Session over - redirect to login"]
```

```mermaid
sequenceDiagram
    autonumber
    participant D as Dashboard (5 requests)
    participant I as Interceptor
    participant S as Server

    D->>S: 5 requests in parallel
    S-->>I: 5 x 401
    I->>S: ONE POST /refresh
    S-->>I: New access token
    I->>S: Retry all 5 with new token
    S-->>D: 5 x 200
```

---

> [← Previous: The Login Flow](./12-the-login-flow.md) | [Index](./README.md) | [Next: Rotation and Real Logout →](./14-rotation-and-real-logout.md)
