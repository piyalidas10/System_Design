This lesson introduces the **design of a Rate Limiter** before writing any code.

Let's understand it as a fresher, using a banking application with Node.js services.

# **1. First, what is a Rate Limiter?**

A Rate Limiter controls **how many requests a service or resource can receive within a specific time period**.

Imagine your banking application has these services:

- Profile Service
- SMS / OTP Service
- Payment Service

Suppose somebody tries to send 1,000 OTP messages in one second.

Without a rate limiter, your SMS provider might become overloaded, your costs may increase, or attackers may abuse the service.

A rate limiter controls this traffic.

## **Without a Rate Limiter**

# **1,000 requests/sec**

Too much traffic reaches the service

**SMS Service overloaded**

## **With a Rate Limiter**

# **10 requests/sec**

Configured maximum

**SMS Service protected**

The rate limiter accepts requests within the configured limit and rejects or delays requests that exceed it.

# **2. Rate Limiter configuration**

The lesson says a configuration needs four important things:

1. Service
2. Key
3. Time unit
4. Allowed amount

Let's understand each.

## **A. Service**

A service is the application component that wants to control its traffic.

For example:

- Profile Service
- SMS Service
- Payment Service

## **B. Key**

This is an important concept.

Why does the lesson use the word **key** instead of request?

Because we may want to limit more than HTTP requests.

For example:

| Resource    | What we want to limit    |
| ----------- | ------------------------ |
| OTP         | Number of OTP messages   |
| API         | Number of API calls      |
| SMS         | Number of SMS messages   |
| Login       | Number of login attempts |
| File upload | Number of uploaded files |

The word `key` gives us flexibility to represent different resources.

For example, the SMS Service might have two keys:

- `otp`
- `marketing`

Both are SMS messages, but they have different limits.

## **C. Time unit**

How frequently should the limit reset?

Examples:

- Per second
- Per minute
- Per hour
- Per day

## **D. Allowed amount**

How many operations are permitted within that time period?

For example:

| Service | Key           | Time unit | Allowed amount |
| ------- | ------------- | --------- | -------------- |
| Profile | registration  | Second    | 100            |
| SMS     | otp           | Second    | 10             |
| SMS     | marketing     | Hour      | 5,000          |
| Payment | transaction   | Minute    | 60             |
| Login   | login-attempt | Minute    | 5              |

This is the configuration that tells the Rate Limiter what to enforce.

# **3. How does a service configure itself?**

The lesson says a service configures itself through the Rate Limiter server.

Imagine you have three independent services.

**Application services**

**Profile**

100/sec

**SMS**

10 OTP/sec

**Payment**

60/min

**Rate Limiter Server**

Stores configurations and evaluates usage

For example, when the SMS Service starts, it registers its configuration with the Rate Limiter.

A conceptual configuration could look like this:

```
{
  "service": "sms-service",
  "key": "otp",
  "timeUnit": "second",
  "allowedAmount": 10
}
```

The same service can register another configuration:

```
{
  "service": "sms-service",
  "key": "marketing",
  "timeUnit": "hour",
  "allowedAmount": 5000
}
```

Notice that one service can have multiple rate limits.

# **4. Why do we need a shared count across multiple instances?**

This is probably the most important architectural concept in this lesson.

Imagine your SMS Service runs on three instances.

## **SMS Service: 3 instances**

**Instance 1**

# **8**

Requests

**Instance 2**

# **7**

Requests

**Instance 3**

# **6**

Requests

Total requests received

# **21 requests**

Limit exceeded: 10 requests/sec

Suppose the configured limit is 10 OTP messages per second.

Each instance independently sees only its own count:

- Instance 1 sees 8.
- Instance 2 sees 7.
- Instance 3 sees 6.

If every instance checks its local counter independently, all might believe they are within the limit.

But the actual total is 21!

**The problem:** each instance has only a partial view of the total traffic.

## **Solution: shared state**

All instances need to share a common count.

A typical production design uses Redis as a shared counter store.

Instance 1

Instance 2

Instance 3

**Shared Rate Limiter / Redis**

# **Global count = 21**

All instances use the same counter

Now all instances see the global count.

However, simply reading and incrementing a Redis counter separately can create race conditions. A production implementation should perform the check-and-increment atomically, for example with a Redis Lua script.

# **5. Heartbeat / Ping: how does the client know the server state?**

The lesson introduces a heartbeat or ping mechanism.

Imagine the Rate Limiter Server has the following state:

```
{
  "service": "sms-service",
  "key": "otp",
  "allowedAmount": 10,
  "currentCount": 7,
  "remaining": 3
}
```

The client needs to know whether more requests are allowed.

It sends a ping to the Rate Limiter Server.

The server responds with its latest state.

**SMS Service Client**

Sends heartbeat / ping

Ping request

**Rate Limiter Server**

Checks current usage

Response: 7 used, 3 remaining

**SMS Service Client**

3 requests remaining

## **What happens if a ping is missed?**

Suppose the Rate Limiter Server is temporarily unreachable.

The client has two broad choices:

**Option A: Use the last known state**

The client remembers the last successful response.

For example, the last response said 3 requests remained. The client can continue using that information.

But this is potentially unsafe: other instances may have consumed those 3 requests since the last ping.

**Option B: Fail open or fail closed**

| Strategy    | Meaning                                       | Result                                                       |
| ----------- | --------------------------------------------- | ------------------------------------------------------------ |
| Fail open   | Allow requests if the limiter is unavailable  | Better availability, but limit may be exceeded               |
| Fail closed | Reject requests if the limiter is unavailable | Better limit enforcement, but service may become unavailable |

For example, a marketing notification service may choose fail open, while a sensitive financial operation may choose fail closed.

The correct choice depends on the business requirement.

# **6. What does one-way communication mean here?**

The lesson says it chooses one-way communication.

This means the client does not need to continuously maintain a two-way conversation with the server.

A simple flow could be:

1. Client sends a heartbeat request.
2. Server responds with the latest state.
3. Client stores the response.
4. Client continues using that information until the next heartbeat.

This is simpler than maintaining a continuous WebSocket connection.

**One important distinction:** a heartbeat response is not necessarily an authorization for every request. A cached state can become stale. For strict global rate enforcement, each request should still be checked atomically against shared state, or the system must carefully allocate request quotas to instances.

# **7. Why shouldn't we overcomplicate the rate-limiting algorithm?**

The lesson gives an important design principle: don't introduce unnecessary complexity.

There are several common algorithms:

| Algorithm      | Basic idea                                             |
| -------------- | ------------------------------------------------------ |
| Fixed Window   | Count requests within a fixed time window              |
| Sliding Window | Track requests over a moving time window               |
| Token Bucket   | Tokens refill over time; each request consumes a token |
| Leaky Bucket   | Process requests at a controlled rate                  |

For example, if the SMS Service allows 10 OTP messages per second:

- Fixed Window: up to 10 in each one-second window.
- Token Bucket: allows controlled bursts if tokens have accumulated.
- Sliding Window: limits requests over the most recent one-second period.

[Rate Limiter Design: Why, What, How, and the Case for Distributed vs. Single Instance | by Archana Goyal | Medium](https://images.openai.com/static-rsc-4/sC3lG2wvIlI2HxoRlu813yN9a86kl563wBfP-ju-ymX2fxr840RXND3FirogPfnhvZFkhfEuHRG3fPfYR1sUQU4P-XXU4TzjsfMSyuapU-XFOKo5DPE5KTEIWNK9lUR1N9Rf7208xrcxLoUzuObBvYuf8o3UqVP7P1Pel217Cvw?purpose=inline)

[API Rate Limiting Strategies: Token Bucket vs. Leaky Bucket - Decision Node](https://images.openai.com/static-rsc-4/Q9eL8In2so6J8jimBRXVdEtC9168-Ygs6sVlSHou-0JRop9Yzki-4SH30fL666d14r74XzCacadl3P_k-pZvVayBKH6kEQ9GczDsBj3juqfdjlW2qoqErrzSq5_zUttxizNKnUWmk2Sl5O60dLmNw_xWSpSdbtJicXwgvSNqg2k?purpose=inline)

[Rate Limiting Algorithms - System Design - GeeksforGeeks](https://images.openai.com/static-rsc-4/rgc9kjO00H0INAKIIpYgIiTvkHqgC031WdNKY_2r-585agnLTCVElOo9w5k5vdKgRt32iIDt2mqp0rMOyOQfADcvMz_frOZ60zogz1TTtBVwzUeISUaII0u76kyWAnLxKSZYnQBf_p0fDIMnXvY1L6HrD64Jm9gpcCf4KcWcymI?purpose=inline)

9

You don't need all four algorithms in your first implementation.

Start with one algorithm that meets the requirements. Add complexity only when you have a real need.

# **8. Project file structure: Models, Services and Controllers**

The lesson now moves from architecture to code organization.

For a Node.js + Express implementation, you could structure the project like this:

```
rate-limiter/
│
├── src/
│   ├── models/
│   │   └── rateLimit.model.js
│   │
│   ├── services/
│   │   ├── rateLimit.service.js
│   │   ├── heartbeat.service.js
│   │   └── redis.service.js
│   │
│   ├── controllers/
│   │   ├── rateLimit.controller.js
│   │   └── heartbeat.controller.js
│   │
│   ├── routes/
│   │   └── rateLimit.routes.js
│   │
│   ├── config/
│   │   └── redis.config.js
│   │
│   └── app.js
│
├── package.json
└── Dockerfile
```

What does each folder do?

| Folder      | Responsibility                      | Example                  |
| ----------- | ----------------------------------- | ------------------------ |
| Models      | Defines data structures             | Rate limit configuration |
| Services    | Contains business logic             | Check request count      |
| Controllers | Handles HTTP requests/responses     | Register a rate limit    |
| Routes      | Defines API endpoints               | `POST /rate-limits`      |
| Config      | Stores infrastructure configuration | Redis connection         |

A simple example:

**Model —&#x20;**`rateLimit.model.js`

```
const rateLimitConfig = {
  service: "sms-service",
  key: "otp",
  timeUnit: "second",
  allowedAmount: 10
};

module.exports = rateLimitConfig;
```

**Service —&#x20;**`rateLimit.service.js`

```
async function checkLimit(service, key) {
  // Read shared counter from Redis
  // Atomically check and increment
  // Return whether request is allowed
}

module.exports = { checkLimit };
```

**Controller —&#x20;**`rateLimit.controller.js`

```
const { checkLimit } = require("../services/rateLimit.service");

async function checkRequest(req, res) {
  const { service, key } = req.body;

  const result = await checkLimit(service, key);

  res.json(result);
}

module.exports = { checkRequest };
```

This is just the initial separation of responsibilities; a real implementation needs validation, authentication, atomic Redis operations, error handling and a proper configuration store.

# **9. Summary: What you should understand from this lesson**

**Rate Limiter Configuration**

Service + Key + Time Unit + Allowed Amount

**Shared State**

Multiple service instances need a coordinated view of usage.

**Heartbeat**

Clients periodically learn the latest server state.

**Failure Strategy**

Choose whether to fail open, fail closed, or use a carefully bounded cached quota.

**Project Structure**

Models → Services → Controllers

## **Test your understanding**

**1. The SMS Service allows 10 OTPs per second and 5,000 marketing messages per hour. What makes this possible?**

One configuration for everything

Separate keys and time-based configurations

A separate server for every SMS

Correct!The same service can have different keys and limits.

**2. Three instances independently count requests. What is the main problem?**

They may not know the global total

They cannot receive HTTP requests

They automatically share memory

Correct!Each instance sees only its own local count unless state is coordinated.

**3. The Rate Limiter is unavailable. What does fail closed mean?**

Allow all requests

Reject requests when the limiter cannot verify them

Restart every client

Correct!Fail closed prioritizes enforcement over availability.

Check answers

**Your score: 3/3**

The next practical step is to build this using **Node.js + Redis + Docker Compose**, starting with a simple fixed-window rate limiter and then testing it with multiple service instances.