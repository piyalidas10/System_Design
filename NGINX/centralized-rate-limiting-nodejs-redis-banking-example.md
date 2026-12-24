# Centralized Rate Limiting with Node.js + Redis (Banking Example)

Let's implement this using the **Enterprise AI Data Assistant / Banking Application architecture**:

- Angular 22 – frontend
- NGINX – reverse proxy
- Node.js + Express – backend API
- Redis – centralized rate-limit counter
- PostgreSQL – banking data
- AWS ALB – regional load balancing
- Cloudflare – global edge protection

The important architectural decision is:

**Let NGINX handle reverse proxying, and let Node.js + Redis enforce centralized, customer-aware rate limiting.**

This is a practical approach because standard NGINX rate-limit zones do not automatically share counters through Redis.

---

## 1. Production architecture

```mermaid
flowchart TB
    B[Customer browser<br/>Angular 22 · Banking application]
    CF[Cloudflare<br/>WAF · DDoS · Bot protection · Edge limits]
    ALB[AWS ALB<br/>Regional traffic distribution · Multi-AZ]
    N1[NGINX<br/>AZ-A · Reverse proxy · Routing]
    N2[NGINX<br/>AZ-B · Reverse proxy · Routing]
    A1[Node.js API 1<br/>AZ-A]
    A2[Node.js API 2<br/>AZ-B]
    R[(Amazon ElastiCache for Redis<br/>Shared rate-limit counters)]
    P[(PostgreSQL<br/>Banking data)]

    B --> CF --> ALB
    ALB --> N1
    ALB --> N2
    N1 --> A1
    N2 --> A2
    A1 --> R
    A2 --> R
    A1 --> P
    A2 --> P
```

Both Node.js instances connect to the **same logical Redis service**.

It doesn't matter whether ALB sends a request to AZ-A or AZ-B. Both instances consult the same counter.

---

## 2. How the request works in real life

Suppose customer `CUST1001` logs into your banking application.

Your security policy says:

- Maximum 5 login attempts per minute.
- The limit applies across all Node.js instances.
- Customer identity is obtained from a verified authentication context or a carefully designed pre-authentication identifier.

| Request | Backend   | Redis counter | Result  |
| ------- | --------- | ------------- | ------- |
| 1       | Node.js-1 | 1             | Allowed |
| 2       | Node.js-2 | 2             | Allowed |
| 3       | Node.js-1 | 3             | Allowed |
| 4       | Node.js-2 | 4             | Allowed |
| 5       | Node.js-1 | 5             | Allowed |
| 6       | Node.js-2 | 6             | Blocked |

Redis maintains one shared logical counter.

---

## 3. Implement it in Node.js + Redis

Two libraries are used:

- `express-rate-limit` – Express middleware for rate limiting.
- `rate-limit-redis` – Stores rate-limit counters in Redis instead of local memory.

The official documentation confirms that the Redis store synchronizes counters across multiple application servers.

### Step 1: Install dependencies

```bash
npm install express-rate-limit rate-limit-redis redis
```

### Step 2: Connect Node.js to Redis

Create `config/redis.js`:

```javascript
import { createClient } from "redis";

const redisClient = createClient({
  url: process.env.REDIS_URL
});

redisClient.on("error", (err) => {
  console.error("Redis error:", err);
});

await redisClient.connect();

export default redisClient;
```

For local Docker development:

```env
REDIS_URL=redis://redis:6379
```

For AWS, use your managed Redis endpoint and the appropriate TLS/authentication configuration. The Node.js Redis client supports Redis connection URLs.

### Step 3: Create the centralized rate limiter

Create `middleware/loginRateLimiter.js`:

```javascript
import { rateLimit } from "express-rate-limit";
import { RedisStore } from "rate-limit-redis";
import redisClient from "../config/redis.js";

const loginRateLimiter = rateLimit({

  windowMs: 60 * 1000,

  limit: 5,

  standardHeaders: true,

  legacyHeaders: false,

  store: new RedisStore({
    sendCommand: (...args) =>
      redisClient.sendCommand(args),
  }),

  keyGenerator: (req) => {

    // Use a trusted, verified customer identifier
    // when available. Otherwise, use the IP-based
    // default key generator.

    return req.auth?.customerId
      ? `customer:${req.auth.customerId}`
      : `ip:${req.ip}`;
  },

  handler: (req, res) => {

    res.status(429).json({
      message: "Too many login attempts. Try again later."
    });

  }

});

export default loginRateLimiter;
```

> **Important implementation correction:** The example above illustrates the keying strategy, but do not use this custom `keyGenerator` as-is with the default IPv6 handling. A production implementation should use the package's `ipKeyGenerator` for IP fallback, and must establish `req.auth` through trusted authentication middleware. For a pre-authentication login endpoint, use a carefully normalized account identifier plus an IP-based secondary limit.

You can maintain two independent controls:

- **Per-IP limit:** prevents distributed account targeting from one source.
- **Per-account limit:** prevents repeated attempts against one account.

Also, configure Express `trust proxy` only for the actual trusted proxy hops. Never blindly use `app.set("trust proxy", true)` behind arbitrary clients.

### Step 4: Apply the middleware to your API

```javascript
import express from "express";
import loginRateLimiter
  from "./middleware/loginRateLimiter.js";

const app = express();

app.use(express.json());

app.post(
  "/api/login",
  loginRateLimiter,
  async (req, res) => {

    // Validate credentials
    // Authenticate customer
    // Generate authentication token

    res.json({
      message: "Login successful"
    });

  }
);

app.listen(3000);
```

Now every Node.js instance uses the same Redis-backed rate-limit store.

---

## 4. Add Redis to your Docker Compose setup

For a local 16 GB RAM development environment, you can run Redis as another lightweight container.

Add this service to your existing `docker-compose.yml`:

```yaml
services:

  nginx:
    image: nginx:1.28-alpine
    ports:
      - "80:80"
    depends_on:
      - backend

  backend:
    build: ./backend
    environment:
      REDIS_URL: redis://redis:6379
    depends_on:
      - redis

  redis:
    image: redis:8-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    networks:
      - textsql-network

volumes:
  redis-data:

networks:
  textsql-network:
```

This is a simplified addition; merge it with your existing services and network configuration rather than replacing your entire Compose file.

**Important:** For a production banking deployment, configure Redis authentication, TLS, private networking, backups and high availability. Do not expose port 6379 publicly.

---

## 5. How to correct the login limiter for production

A login request happens before authentication, so `req.auth.customerId` generally does not exist yet.

A better design uses two separate limits:

| Limiter         | Key                                   | Purpose                                |
| --------------- | ------------------------------------- | -------------------------------------- |
| IP limiter      | Normalized client IP                  | Prevent excessive requests from one IP |
| Account limiter | HMAC of normalized account identifier | Protect an individual account          |

```javascript
import { rateLimit, ipKeyGenerator }
  from "express-rate-limit";

import { createHmac } from "node:crypto";

import { RedisStore } from "rate-limit-redis";
import redisClient from "../config/redis.js";

const redisStore = () => new RedisStore({
  sendCommand: (...args) =>
    redisClient.sendCommand(args)
});

const ipLimiter = rateLimit({
  windowMs: 60_000,
  limit: 20,
  store: redisStore(),
  keyGenerator: (req) => ipKeyGenerator(req.ip)
});

const accountLimiter = rateLimit({
  windowMs: 60_000,
  limit: 5,
  store: redisStore(),

  keyGenerator: (req) => {
    const account = String(req.body.accountId || "")
      .trim()
      .toLowerCase();

    const hash = createHmac(
      "sha256",
      process.env.RATE_LIMIT_SECRET
    ).update(account).digest("hex");

    return `account:${hash}`;
  }
});

export { ipLimiter, accountLimiter };
```

Apply both:

```javascript
app.post(
  "/api/login",
  ipLimiter,
  accountLimiter,
  loginController
);
```

This is a learning implementation. Production login protection also needs account-enumeration resistance, credential-stuffing detection, distributed attack controls, appropriate lockout policies and monitoring. Don't expose account identifiers through Redis keys.

---

## 6. What happens if Redis goes down?

This is an important enterprise architecture consideration.

Imagine both Node.js instances are running, but Redis becomes unavailable. Your application must have an explicit failure policy.

| Strategy    | Behaviour                                                  |
| ----------- | ---------------------------------------------------------- |
| Fail open   | Allow requests even though rate limiting cannot be checked |
| Fail closed | Reject protected requests until Redis recovers             |

For sensitive banking operations, the policy should be risk-based. For example, OTP issuance or authentication might fail closed or use an independent protective mechanism rather than silently allowing unlimited requests.

---

## 7. What you should remember

| Component  | Responsibility                           |
| ---------- | ---------------------------------------- |
| NGINX      | Reverse proxy, routing, local throttling |
| Node.js    | Customer identity and business rules     |
| Redis      | Shared rate-limit counters               |
| PostgreSQL | Persistent banking records               |

**Key takeaway:** Redis does not distribute HTTP requests. ALB does that. Redis synchronizes shared state between application instances.

### Documentation

- [Redis Store for Express Rate Limit](https://github.com/express-rate-limit/rate-limit-redis/blob/main/readme.md)
- [Redis Node.js Client](https://redis.io/docs/latest/develop/clients/node-redis/)
- [Express Rate Limit – Data Stores](https://github.com/express-rate-limit/express-rate-limit/blob/main/docs/reference/stores.mdx)

---

## Test your understanding

Suppose your banking application has:

- 2 NGINX instances.
- 3 Node.js backend instances.
- 1 shared Redis service.
- A rate limit of 5 requests per minute per customer.

A customer sends requests through different NGINX and Node.js instances.

**Which component ensures that the customer cannot bypass the global limit by switching between instances?**

- A. NGINX
- B. AWS ALB
- C. Redis-backed Node.js rate limiter
- D. PostgreSQL

### Correct: C

The **Redis-backed Node.js rate limiter** enforces the global limit. Every Node.js instance increments the same Redis counter, so switching NGINX or Node.js instances doesn't reset it. NGINX (local memory) and ALB (only distributes traffic) can't share counters, and PostgreSQL stores banking records, not rate-limit state.
