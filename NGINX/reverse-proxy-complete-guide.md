# **NGINX Reverse Proxy – Complete Beginner-to-Enterprise Guide**

Let's understand all five topics step by step, starting from the basics and gradually connecting everything to your **Enterprise AI Data Assistant project**.

Your technology stack:

- Angular 22 – Frontend
- Node.js + Express – Backend API
- Ollama + Phi-3 Mini – Local LLM
- PostgreSQL – Database
- NGINX – Reverse Proxy
- Docker Compose – Container orchestration

The most important concept to remember:

**NGINX acts as the entry point between the outside world (browser/users) and your internal application services.**

# **1. What is a Reverse Proxy? (Beginner explanation)**

## **First, understand a normal proxy**

Imagine you work in a large organization.

You want to access an external website, but your organization doesn't allow employees to connect directly to the internet.

Instead, you send your request to an IT gateway.

![what is a Forward Proxy](imgs/what%20is%20a%20Forward%20Proxy.jpg)

[miniorange.com](https://www.miniorange.com/blog/forward-proxy-vs-reverse-proxy/?utm_source=chatgpt.com)

The flow:

1. Employee sends a request to the proxy.
2. Proxy forwards the request to the internet.
3. External server responds to the proxy.
4. Proxy returns the response to the employee.

This is called a **Forward Proxy**.

The proxy represents the client.

## **Now, what is a Reverse Proxy?**

Imagine you visit a bank.

You don't walk directly into the bank's internal departments.

First, you meet the reception desk.

You tell the receptionist what you need.

The receptionist identifies the appropriate department and forwards your request.

The department processes your request and sends the result back through reception.

![what is a Reverse Proxy](imgs/what%20is%20a%20Reverse%20Proxy.jpg)

[linkedin.com](https://www.linkedin.com/pulse/nginx-high-performance-architecture-modern-devops-mohammed-ptcae?utm_source=chatgpt.com)

Here:

| Real-world example  | Technical equivalent |
| ------------------- | -------------------- |
| Customer            | Browser / Client     |
| Reception desk      | NGINX Reverse Proxy  |
| Bank department     | Backend application  |
| Department response | API response         |

The reverse proxy represents the server side.

### **Forward Proxy vs Reverse Proxy**

**Forward Proxy**

![Forward Proxy](imgs/Forward%20Proxy.jpg)

[blog.algomaster.io](https://blog.algomaster.io/p/proxy-vs-reverse-proxy-explained?utm_source=chatgpt.com)

Protects or controls clients accessing external servers.

**Reverse Proxy**

![Reverse Proxy](imgs/Reverse%20Proxy.jpg)

[tr.linkedin.com](https://tr.linkedin.com/pulse/kurumsal-yap%C4%B1larda-reverse-proxy-olarak-nginx-kullan%C4%B1m%C4%B1-ayd%C4%B1n-u%C3%A7kun-hlcmf?utm_source=chatgpt.com)

Protects and manages backend servers receiving client requests.

**Remember this interview point:**

- Forward Proxy = Client-side intermediary.
- Reverse Proxy = Server-side intermediary.

## **How does NGINX work as a Reverse Proxy?**

Suppose your application has:

- Angular frontend: port 4200
- Node.js backend: port 3000
- NGINX: port 80

The browser accesses:

`http://localhost`

NGINX receives the request and decides where to forward it.

For example:

- `/` → Angular frontend
- `/api/customers` → Node.js backend

The backend processes the request and returns the response through NGINX.

# **2. Complete request/response flow**

Let's understand exactly what happens when a user clicks a button in your Angular application.

![Complete request or response flow](imgs/Complete%20request%20or%20response%20flow.jpg)

[techjockey.com](https://www.techjockey.com/detail/nginx-plus?utm_source=chatgpt.com)

### **Step-by-step execution**

Suppose the user wants to retrieve customer details.

**Step 1 – Browser sends request**

The user opens:

`http://localhost/api/customers`

**Step 2 – NGINX receives the request**

NGINX listens on port 80.

It receives the incoming HTTP request.

**Step 3 – NGINX checks its routing configuration**

It sees `/api/` and understands that this request belongs to the backend.

**Step 4 – NGINX forwards the request**

It forwards the request to:

`http://backend:3000/api/customers`

Here, `backend` is the Docker Compose service name.

**Step 5 – Node.js processes the request**

Express receives the request.

It executes the appropriate API logic and communicates with PostgreSQL if required.

**Step 6 – Backend sends the response**

Node.js returns customer information to NGINX.

**Step 7 – NGINX returns the response**

NGINX forwards the response to the browser.

The browser displays the customer information.

**Complete request flow**

1. Browser sends HTTP request to NGINX.
2. NGINX identifies the requested route.
3. NGINX forwards the request to Angular or Node.js.
4. Backend processes the request and accesses PostgreSQL when necessary.
5. Backend returns the response to NGINX.
6. NGINX returns the response to the browser.

**Important:** NGINX does not need to understand your business logic. It primarily handles incoming traffic and routes requests to the appropriate service.

# **3. Four important benefits of Reverse Proxy**

Let's understand the four benefits mentioned in your video.

## **A. Security**

![Security](imgs/Security.jpg)

[vpncentral.com](https://vpncentral.com/reverse-proxy-security-concerns/?utm_source=chatgpt.com)

Imagine an attacker wants to access your banking application.

Without a reverse proxy:

`Internet → Backend Server`

The attacker can potentially connect directly to your backend.

With a reverse proxy:

`Internet → NGINX → Backend Server`

NGINX can provide an additional security layer.

Examples:

- Request filtering.
- IP-based access restrictions.
- Rate limiting.
- Request size limits.
- TLS/HTTPS handling.
- Integration with a Web Application Firewall (WAF).

**What is WAF?**

WAF stands for Web Application Firewall.

It helps inspect HTTP requests and block malicious web traffic, such as certain SQL injection and cross-site scripting attempts.

Important distinction: NGINX alone is not automatically a complete WAF. Additional modules, policies or a dedicated WAF may be needed.

### **Why should the backend be private?**

Suppose:

- NGINX IP = `172.17.0.2`
- Backend IP = `172.17.0.3`
- Client IP = `172.17.0.4`

The client should access only NGINX.

The backend should accept connections only from trusted internal services.

If the backend is publicly accessible, attackers may bypass NGINX security controls.

**Key principle: Protect the backend by preventing direct untrusted access.**

## **B. Load Balancing**

Imagine 10,000 users access your application simultaneously.

One backend server may struggle to process all requests.

Instead, you can run multiple backend instances.

![Load Balancing](imgs/Load%20Balancing.jpg)

[medium.com](https://medium.com/javarevisited/difference-between-forward-proxy-and-reverse-proxy-in-system-design-da05c1f5f6ad?utm_source=chatgpt.com)

NGINX distributes requests across the backend servers.

Example:

| Request | Backend   |
| ------- | --------- |
| User 1  | Backend 1 |
| User 2  | Backend 2 |
| User 3  | Backend 3 |
| User 4  | Backend 1 |
| User 5  | Backend 2 |

This is an example of round-robin load balancing.

NGINX also supports other balancing approaches, such as least connections and IP hash.

The benefit: Traffic is distributed instead of overloading one server.

## **C. Caching**

Imagine your application displays a company logo.

Every user requests the same logo.

Without caching:

Browser → NGINX → Backend → Response

The backend repeatedly serves the same static resource.

With caching:

![Caching](imgs/Caching.jpg)

[dzone.com](https://dzone.com/articles/web-project-caching-performance-optimization?utm_source=chatgpt.com)

NGINX can store eligible responses and serve subsequent requests from its cache.

Examples:

- Images
- CSS files
- JavaScript files
- Public static resources
- Certain public API responses

Benefits:

- Faster response.
- Reduced backend workload.
- Lower network traffic.

Important: Don't casually cache sensitive banking customer information. Personalized API responses need carefully designed cache policies, often with caching disabled.

## **D. SSL/TLS Termination**

First, understand HTTPS.

HTTP sends data without transport encryption.

HTTPS uses TLS to encrypt communication between the client and the server endpoint.

Normally, HTTPS communication requires encryption and decryption operations.

With SSL/TLS termination:

![SSL or TLS Termination](imgs/SSL%20or%20TLS%20Termination.png)

[securityzone.vn](https://securityzone.vn/t/bao-mat-traffic-http-bang-ssl-termination-va-reverse-proxy-nginx.11882/?utm_source=chatgpt.com)

Flow:

1. Browser sends an HTTPS request to NGINX.
2. NGINX decrypts the incoming request.
3. NGINX forwards the request to the backend.
4. Backend processes it.
5. NGINX sends an HTTPS response to the browser.

For example:

`Browser → HTTPS → NGINX → HTTP → Backend`

This is acceptable only when the internal network is appropriately trusted and protected. In higher-security environments, encryption can also be maintained between NGINX and the backend.

| Benefit             | Purpose                            |
| ------------------- | ---------------------------------- |
| Security            | Protect backend and filter traffic |
| Load balancing      | Distribute requests                |
| Caching             | Reduce repeated backend work       |
| SSL/TLS termination | Handle external HTTPS encryption   |

# **4. Practical NGINX Reverse Proxy configuration**

Now let's move from theory to actual implementation.

We will use a simple Docker environment with three containers:

- NGINX container
- Angular frontend container
- Node.js backend container

## **Step 1 – Understand the architecture**

![Understand the architecture](imgs/Understand%20the%20architecture.jpg)

[medium.com](https://medium.com/data-science/docker-compose-for-absolute-beginners-how-does-it-work-and-how-to-use-it-examples-733ca24c5e6c?utm_source=chatgpt.com)

Suppose these services are running:

| Service | Internal port | Purpose     |
| ------- | ------------- | ----------- |
| NGINX   | 80            | Entry point |
| Angular | 4200          | Frontend    |
| Node.js | 3000          | Backend API |

The user accesses only:

`http://localhost`

The user doesn't need to know the internal ports of Angular and Node.js.

## **Step 2 – Create NGINX configuration**

Create this file:

`nginx/default.conf`

```nginx

server {
    listen 80;
    server_name localhost;

    # Angular frontend
    location / {
        proxy_pass http://frontend:4200;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Node.js backend APIs
    location /api/ {
        proxy_pass http://backend:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

Let's understand every important line.

### **A. `listen 80`**

```nginx
listen 80;
```

NGINX listens for incoming HTTP requests on port 80.

When a browser opens `http://localhost`, the request reaches this listener.

### **B. `location /`**

```nginx
location / {
    proxy_pass http://frontend:4200;
}
```

This means:

Whenever a request comes for the frontend, forward it to the Angular container.

For example:

`http://localhost/`

NGINX forwards it to:

`http://frontend:4200/`

### **C. `location /api/`**

```nginx
location /api/ {
    proxy_pass http://backend:3000;
}
```

This means:

Whenever a request starts with `/api/`, forward it to the Node.js backend.

Example:

Browser requests:

`http://localhost/api/customers`

NGINX forwards:

`http://backend:3000/api/customers`

Notice that we haven't added a trailing slash after port 3000 in `proxy_pass`. This preserves the `/api/` path.

If your Express application expects `/customers` instead of `/api/customers`, the configuration needs to be adjusted.

### **D. What are these headers?**

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

These headers help the backend understand the original request.

| Header            | Meaning                                   |
| ----------------- | ----------------------------------------- |
| Host              | Original requested hostname               |
| X-Real-IP         | Client IP as seen by NGINX                |
| X-Forwarded-For   | Original and intermediary client IP chain |
| X-Forwarded-Proto | Original protocol, HTTP or HTTPS          |

Remember something important from your video:

When the backend receives a proxied request, the network-level source IP is usually NGINX's IP, not the original browser's IP.

These forwarded headers help preserve the original client information.

Your Express application can use trusted proxy configuration to interpret these headers. Only trust the actual proxy infrastructure, not arbitrary incoming forwarded headers.

## **Step 3 – Create NGINX Dockerfile**

Create:

`nginx/Dockerfile`

```dockerfile

FROM nginx:1.28-alpine

COPY default.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

```

Explanation:

- `FROM`: Uses the lightweight NGINX image.
- `COPY`: Copies our reverse proxy configuration.
- `EXPOSE`: Documents the container port.
- `CMD`: Starts NGINX in the foreground.

## **Step 4 – Docker Compose configuration**

Here is the simplified configuration for the three services.

```yaml

services:

  nginx:
    build:
      context: ./nginx
      dockerfile: Dockerfile
    container_name: nginx-proxy
    ports:
      - "80:80"
    depends_on:
      - frontend
      - backend
    networks:
      - textsql-network

  frontend:
    build:
      context: ./frontend
    container_name: angular-frontend
    expose:
      - "4200"
    networks:
      - textsql-network

  backend:
    build:
      context: ./backend
    container_name: node-backend
    expose:
      - "3000"
    networks:
      - textsql-network

networks:
  textsql-network:
    driver: bridge

```

This is an illustrative three-service Compose configuration; merge it with your existing PostgreSQL and Ollama services.

### **Very important: Understand `ports` vs `expose`**

This is one of the most important Docker concepts.

**For NGINX:**

```yaml
ports:
  - "80:80"
```

This publishes port 80 to the host machine.

Your browser can access NGINX through localhost.

**For Angular:**

```yaml
expose:
  - "4200"
```

This documents the internal container port.

Other services on the Docker network can communicate with it.

**For Node.js:**

```yaml
expose:
  - "3000"
```

Again, this documents the internal port.

The backend does not need to publish port 3000 to the host.

**The important security arrangement**

**Browser → NGINX**

Public entry

**NGINX → Angular**

Internal

**NGINX → Node.js**

Internal

**Browser → Node.js directly**

Not exposed

Note: `expose` is not a firewall rule. The actual protection comes from not publishing backend ports, controlling network access and configuring the host/firewall appropriately.

## **Step 5 – Test your reverse proxy**

Start your Docker containers:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

Check NGINX configuration:

```bash
docker exec nginx-proxy nginx -t
```

View NGINX logs:

```bash
docker logs nginx-proxy
```

Test frontend:

```bash
curl http://localhost/
```

Test backend through NGINX:

```bash
curl http://localhost/api/customers
```

Both requests enter through NGINX port 80.

You can also inspect backend logs:

```bash
docker logs node-backend
```

You should see the proxied request reaching the backend.

# **5. Connect Reverse Proxy to your Enterprise AI Data Assistant**

Now let's apply everything to your actual project.

Your application architecture contains:

- Angular 22
- Node.js + Express
- Ollama + Phi-3 Mini
- PostgreSQL
- NGINX
- Docker Compose

## **A. Your complete architecture**

![Your complete architecture](imgs/Your%20complete%20architecture.jpg)

[blog.kubesimplify.com](https://blog.kubesimplify.com/day-5-docker-compose-how-docker-actually-gets-used?utm_source=chatgpt.com)

Let's understand each connection.

| Component  | Responsibility                                |
| ---------- | --------------------------------------------- |
| Browser    | User interface                                |
| NGINX      | Single external entry point                   |
| Angular 22 | Dashboard and user interactions               |
| Node.js    | Authentication, orchestration, SQL validation |
| Ollama     | Local LLM inference                           |
| PostgreSQL | Banking demo database                         |

## **B. What happens when a bank help desk executive asks a question?**

Suppose the executive enters:

"Show the top 10 Kolkata customers having account balance above ₹50,000."

Let's follow the request.

## **Real-world request flow**

1. **Angular 22**

   User enters the natural-language question and clicks Submit.

   POST /api/query
2. **NGINX Reverse Proxy**

   Receives the request on port 80 and forwards `/api/query` to Node.js.

   backend:3000/api/query
3. **Node.js + Express**

   Authenticates the user, checks RBAC permissions and prepares the schema context.
4. **Ollama + Phi-3 Mini**

   Generates a candidate SQL query based on the supplied schema and instructions.
5. **Node.js SQL Security Layer**

   Parses and validates SQL, enforces read-only policies, row limits and query restrictions.
6. **PostgreSQL**

   Executes the approved query using the restricted database user.
7. **Node.js → NGINX → Angular**

   Returns the result to the dashboard, where the customer data is displayed.

One important security point: NGINX does not validate generated SQL. Your Node.js backend must perform that validation before database execution.

## **C. Your actual Docker networking design**

Your planned Docker services:

| Container  | Internal port | Host published port |
| ---------- | ------------- | ------------------- |
| NGINX      | 80            | 80                  |
| Angular    | 4200          | None                |
| Node.js    | 3000          | None                |
| PostgreSQL | 5432          | None                |
| Ollama     | 11434         | None                |

All services communicate through the internal Docker network.

The browser communicates with NGINX only.

Recommended learning architecture

For your 16 GB RAM laptop, this is a reasonable starting architecture. You don't need Redis, Kafka, Qdrant or separate agent workers just to implement the reverse proxy.

## **D. Important Angular configuration**

Your Angular application should call:

```typescript
this.http.post('/api/query', {
  question: 'Show top 10 Kolkata customers'
});
```

Notice that we use:

`/api/query`

We do NOT use:

`http://localhost:3000/api/query`

Why?

Because Angular sends the request to the same origin from which the application was loaded. NGINX then routes it to Node.js.

This also avoids exposing your backend port to the browser.

## **E. What about PostgreSQL and Ollama?**

These services should also remain internal.

Node.js communicates with PostgreSQL:

```
postgres:5432
```

Node.js communicates with Ollama:

```
http://ollama:11434
```

These are Docker Compose service names, assuming your services are named `postgres` and `ollama`.

The browser should never directly communicate with PostgreSQL or Ollama.

NGINX is the external entry point; Node.js is the application orchestration layer.

# **6. Production-level concepts you should remember**

There are a few additional concepts that will help you understand how organizations use NGINX.

### **1. Why shouldn't we expose all backend ports?**

Suppose your Docker Compose file contains:

```yaml
ports:
  - "80:80"
```

for NGINX, but also:

```yaml
ports:
  - "3000:3000"
```

for Node.js.

Now an external user can potentially access both:

- `http://your-server/`
- `http://your-server:3000/`

This defeats the purpose of having a single controlled entry point.

For your architecture, publish only the NGINX port.

### **2. Does NGINX replace Node.js?**

No.

| NGINX                        | Node.js                                  |
| ---------------------------- | ---------------------------------------- |
| Receives incoming requests   | Implements business logic                |
| Routes requests              | Processes API requests                   |
| Can handle TLS termination   | Handles authentication and authorization |
| Can load balance             | Generates and validates SQL              |
| Can cache eligible responses | Communicates with databases              |

They have different responsibilities.

### **3. Does NGINX replace Docker networking?**

No.

Docker networking allows containers to communicate.

NGINX decides where incoming application requests should go.

For example:

```
NGINX
  |
  |-- frontend:4200
  |
  |-- backend:3000
```

Docker provides the network connection. NGINX uses that connection to proxy requests.

### **4. Is your development configuration production-ready?**

Your current architecture is an excellent enterprise-style learning implementation.

For an actual production deployment, you would additionally consider:

- HTTPS certificates and TLS configuration.
- Web Application Firewall.
- Request rate limiting.
- Strict network segmentation.
- Health checks and upstream failure handling.
- Security headers.
- Access and error log monitoring.
- Production Angular build served as static files rather than relying on the Angular development server.
- Secure secrets management.

# **7. Interview preparation – Test your understanding**

Let's check whether you've understood the concepts.

**NGINX knowledge check**

5/5 answered

**1. What is the primary responsibility of a reverse proxy?**

- Connects clients to external websites
- Receives client requests and forwards them to backend servers ✅
- Stores database records
- Generates SQL queries

**Correct**

A reverse proxy sits in front of backend servers and forwards incoming client requests.

**2. In your Docker architecture, which service should be publicly accessible?**

- PostgreSQL
- Ollama
- NGINX ✅
- Node.js

**Correct**

NGINX is the single external entry point. Other services communicate over the internal Docker network.

**3. Which reverse proxy feature distributes traffic across multiple backend instances?**

- Caching
- Load balancing ✅
- SSL termination
- Compression

**Correct**

Load balancing distributes incoming requests across multiple backend servers.

**4. What happens during TLS termination at NGINX?**

- NGINX generates SQL
- NGINX handles incoming TLS encryption/decryption ✅
- NGINX deletes database records
- NGINX replaces the backend

**Correct**

NGINX terminates the incoming TLS connection and can forward the request internally.

**5. Why should your backend not be directly accessible from the internet?**

- To prevent users bypassing reverse proxy security controls ✅
- To make Angular faster
- To reduce database size
- To avoid Docker networking

**Correct**

Direct backend access could bypass security controls implemented at the reverse proxy.

# **5/5 correct**

Try again

## **Final revision – Remember this architecture**

## **Your Enterprise AI Data Assistant**

**USER / BROWSER**

Only public-facing application entry

**NGINX – REVERSE PROXY**

Port 80

Routing · TLS · Rate limiting · Security integration

**Angular 22**

Port 4200

**Node.js**

Port 3000

Node.js communicates internally with

**Ollama**

Port 11434

**PostgreSQL**

Port 5432

All containers communicate through the internal Docker network.

**My recommendation:** Before moving to WAF or advanced NGINX topics, implement this reverse proxy in your existing Text-to-SQL project and verify that Angular can call Node.js through `/api/` while the Node.js port is not published to your host.

That practical exercise will make the reverse proxy concept much easier to remember.

## Final Revision – Architecture to Remember

```
USER / BROWSER          (only public-facing entry)
      |
NGINX – REVERSE PROXY   (port 80: routing · TLS · rate limiting · security integration)
      |
      |-- Angular 22    (port 4200)
      |-- Node.js       (port 3000)
              |-- Ollama       (port 11434)
              |-- PostgreSQL   (port 5432)
```
