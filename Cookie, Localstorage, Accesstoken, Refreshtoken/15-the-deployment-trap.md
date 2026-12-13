# Chapter 15: The Deployment Trap

> [← Previous: Rotation and Real Logout](./14-rotation-and-real-logout.md) | [Index](./README.md) | [Next: What I'd Actually Use →](./16-what-id-actually-use.md)

**Timestamp:** 15:33 – 16:53

## Summary

### On your laptop

- React: `localhost:5173`
- Express: `localhost:5000`

Same **site**, so cookies just work.

### After you deploy

- Front end goes to **Vercel**.
- Back end goes to **Render**.

They are now on **two completely different domains**. To the browser, your API's cookie is a **third-party cookie**.

1. `SameSite=Lax` or `Strict` stops it from being sent at all.
2. You switch to `SameSite=None; Secure`, and on your laptop it works again.
3. You open the app on an **iPhone**. **Safari blocks third-party cookies by default.**
4. Emma logs in and is thrown straight back to the login page.

### The real fix: put both on the same site

**Option A: one parent domain**

- `app.yourdomain.com`
- `api.yourdomain.com`

**Option B: Vercel rewrites**

Proxy `/api` to your backend so the browser thinks everything is **one origin**.
configure a reverse proxy:
```
https://example.com
       |
       v
     NGINX
       |
       +------------------+
       |                  |
       v                  v
   Frontend            Backend
   Angular             Express
```

The browser communicates through the same public site.

### Don't forget the server side

| Where | Setting |
| ----- | ------- |
| **CORS** | `credentials: true` with your **exact front-end URL**, not `*` |
| **Axios** | `withCredentials: true` |
| **Express behind Render's proxy** | `app.set("trust proxy", 1)`, otherwise your `Secure` cookie never gets set |

```js
app.set("trust proxy", 1);
app.use(cors({ origin: "https://app.yourdomain.com", credentials: true }));
```

```js
axios.defaults.withCredentials = true;
```

### Backend CORS
```
app.use(cors({
  origin: 'https://app.example.com',
  credentials: true
}));
```

Never use origin: '*' with credentialed CORS requests.

Axios
```
axios.defaults.withCredentials = true;
```

Express behind reverse proxy
```
app.set('trust proxy', 1);
```

Configure this according to your actual proxy topology.

This helps Express correctly recognize HTTPS requests behind a trusted proxy.


## Diagram: why cookies break after deployment

```mermaid
flowchart TD
    subgraph Local["Laptop"]
        L1["localhost:5173 - React"] <-->|"Same site - cookies work"| L2["localhost:5000 - Express"]
    end

    subgraph Prod["Deployed - different sites"]
        P1["myapp.vercel.app - React"] -.->|"Third-party cookie"| P2["myapi.onrender.com - Express"]
        P2 --> S1["SameSite Lax or Strict: cookie not sent"]
        P2 --> S2["SameSite None + Secure: works on desktop"]
        S2 --> S3["Safari on iPhone blocks third-party cookies - login fails"]
    end
```

## Diagram: the two fixes

```mermaid
flowchart LR
    subgraph A["Option A - One parent domain"]
        A1["app.yourdomain.com"] --- A2["api.yourdomain.com"]
        A3["Same site - cookies sent"]
        A1 --> A3
    end

    subgraph B["Option B - Vercel rewrite proxy"]
        B1["Browser"] -->|"yourapp.com/api/..."| B2["Vercel"]
        B2 -->|"Rewrite to backend"| B3["Render backend"]
        B4["Browser sees one origin"]
        B1 --> B4
    end
```

---

> [← Previous: Rotation and Real Logout](./14-rotation-and-real-logout.md) | [Index](./README.md) | [Next: What I'd Actually Use →](./16-what-id-actually-use.md)
