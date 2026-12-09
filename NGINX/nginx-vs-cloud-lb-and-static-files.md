# NGINX vs AWS/Azure Load Balancers, and Static File Serving in Production

Two related questions:

1. Do enterprise applications use NGINX or the AWS/Azure load balancer?
2. In production, should static files be served by S3 + CloudFront or by NGINX? Which files go where?

---

# Part 1 – NGINX or AWS/Azure Load Balancer?

**Short answer:** Enterprise applications can use **both** together. They are not necessarily alternatives; they often work at different layers. Depending on the architecture, an enterprise may use only the cloud load balancer, only NGINX, or both.

## 1. Responsibilities compared

| Responsibility            | AWS service            | NGINX   |
| ------------------------- | ---------------------- | ------- |
| Load balancing            | ALB / NLB              | Yes     |
| Reverse proxy             | ALB / API Gateway      | Yes     |
| Rate limiting             | AWS WAF / API Gateway  | Yes     |
| SSL termination           | ALB                    | Yes     |
| URL routing               | ALB                    | Yes     |
| Static file serving       | S3 / CloudFront        | Yes     |
| Caching                   | CloudFront             | Yes     |
| API Gateway capabilities  | API Gateway            | Limited |

AWS/Azure provide **managed infrastructure services**, whereas NGINX is **software you deploy and configure yourself**.

## 2. Architecture 1 – AWS Load Balancer only

```mermaid
flowchart TD
    U[Users / Browser] --> ALB["AWS Application Load Balancer<br/>SSL termination, routing, load balancing"]
    ALB --> FE[Angular - frontend hosting]
    ALB --> API[Node.js API - backend service]
    API --> DB[(PostgreSQL)]
```

ALB handles incoming HTTP/HTTPS traffic and distributes requests across healthy backend targets. NGINX is not strictly needed.

Suitable when:

- Standard web applications.
- Microservices on ECS or EC2.
- Cloud-managed routing is sufficient.
- The team wants less infrastructure maintenance.

## 3. Architecture 2 – AWS Load Balancer + NGINX

Useful for multi-microservice enterprise applications that need:

- Centralized reverse proxy.
- Custom routing rules.
- Application-level rate limiting.
- Request/response manipulation.
- Internal traffic management.

```mermaid
flowchart TD
    U[Users / Browser] --> ALB["AWS ALB<br/>SSL, WAF integration, routing, health checks"]
    ALB --> N["NGINX Reverse Proxy<br/>custom routing, rate limiting, headers, proxy rules"]
    N --> A[Auth API]
    N --> US[User API]
    N --> P[Payment API]
    A --> D[(Databases / other services)]
    US --> D
    P --> D
```

| Component  | Main responsibility                                   |
| ---------- | ----------------------------------------------------- |
| AWS ALB    | Distributes external traffic                          |
| NGINX      | Application-level proxying and traffic rules          |
| Node.js    | Executes business logic                               |
| PostgreSQL | Stores application data                               |

Example request: `GET /api/users/101`

1. AWS ALB receives the request.
2. ALB forwards it to an NGINX instance.
3. NGINX identifies `/api/users`.
4. NGINX forwards the request to the User API.
5. Node.js processes the request.
6. The response travels back to the browser.

**Important:** Adding NGINX doesn't automatically make the architecture better. It adds another component to deploy, monitor, scale and maintain.

## 4. Azure equivalents

| AWS                      | Azure               | Purpose                                           |
| ------------------------ | ------------------- | ------------------------------------------------- |
| Application Load Balancer | Application Gateway | Layer 7 HTTP/HTTPS routing                        |
| Network Load Balancer    | Azure Load Balancer | Layer 4 load balancing                            |
| AWS WAF                  | Azure WAF           | Web application protection                        |
| API Gateway              | Azure API Management | API management                                  |
| CloudFront               | Azure Front Door    | Global entry point, acceleration and routing      |

NGINX can also be deployed behind Azure Application Gateway or used as an ingress controller in Kubernetes.

## 5. Kubernetes (e.g. AWS EKS)

```mermaid
flowchart TD
    I[Internet Users] --> ALB["AWS ALB<br/>external entry point"]
    ALB --> NI["NGINX Ingress Controller<br/>Kubernetes ingress routing"]
    NI --> FE[Angular Pod]
    NI --> U[User API Pod]
    NI --> P[Payment API Pod]
```

- AWS ALB can also route **directly** to Kubernetes services using the **AWS Load Balancer Controller**, without NGINX Ingress.
- Likewise, NGINX Ingress can be the primary ingress solution without an ALB in front, depending on how the cluster is exposed.

## 6. What does a real enterprise choose?

| Application architecture          | Typical choice                                    |
| --------------------------------- | ------------------------------------------------- |
| Simple Angular + Node.js          | Cloud ALB                                         |
| Enterprise monolithic application | Cloud ALB, optionally NGINX                       |
| Microservices on ECS              | ALB + service discovery                           |
| Microservices on Kubernetes       | ALB + NGINX Ingress, or ALB directly              |
| Complex API management            | ALB + API Gateway / API Management                |
| On-premises enterprise application | NGINX / HAProxy / hardware load balancer         |

## 7. Recommendation for the Text-to-SQL project

For the Enterprise AI Data Assistant (Angular + Node.js + Ollama + PostgreSQL + Docker Compose), the local architecture:

```
Browser
   |
NGINX :80  (reverse proxy, routing, rate limiting)
   |-- Angular (frontend)
   |-- Node.js (backend API)
          |-- Ollama + PostgreSQL
```

When deployed to AWS:

- AWS ALB handles external traffic.
- NGINX can remain if you need its custom proxy functionality.
- AWS WAF can provide additional security.
- AWS API Gateway can be introduced if you need API management.

You don't have to use all of them.

## Key concept

Cloud Load Balancer vs NGINX is **not always either/or**.

- **Cloud Load Balancer:** manages traffic entering your cloud infrastructure.
- **NGINX:** configurable reverse proxy and traffic management.
- **API Gateway:** manages APIs, authentication policies, quotas, subscriptions and API lifecycle.
- **WAF:** protects against common web attacks.

They are different building blocks. An enterprise chooses only the components its architecture actually needs.

---

# Part 2 – Static File Serving: S3 + CloudFront vs NGINX

**Default recommendation:** use **Amazon S3 + CloudFront** for static files in a typical AWS production application. Use **NGINX** primarily as a reverse proxy/routing layer and for specific server-local assets.

## 1. Why prefer S3 + CloudFront?

| Reason                          | Explanation                                                                                                                               |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Global low latency              | CloudFront caches assets at edge locations close to users, faster than a single-region NGINX server.                                      |
| No load on app servers, scales  | Serving heavy assets (videos, large JS bundles) through NGINX consumes CPU, RAM and network I/O. S3 + CloudFront absorbs traffic spikes without affecting backend APIs. |
| Lower bandwidth cost            | S3 → CloudFront transfer is free, and CloudFront egress is typically cheaper than EC2/VPS transfer at scale.                              |
| Zero maintenance                | No web servers to patch, scale or monitor for static asset delivery.                                                                      |

## 2. When to choose NGINX instead

- **On-premise or non-AWS infrastructure:** avoids cross-cloud egress fees and complexity.
- **Ultra-low budget / internal tools:** small, low-traffic internal dashboards can be served from the existing NGINX reverse proxy.
- **Custom auth before file access:** complex server-side session validation or dynamic routing logic before a user can download a local file.

## 3. Quick comparison

| Feature               | S3 + CloudFront                          | NGINX (on EC2/VPS)                       |
| --------------------- | ---------------------------------------- | ---------------------------------------- |
| Scaling               | Automatic, serverless                    | Manual / Auto Scaling groups             |
| Latency               | Global edge caching                      | Single region (unless paired with a CDN) |
| Server resource usage | Zero backend load                        | Uses instance CPU, RAM, network I/O      |
| Best use case         | Frontend builds, media, public downloads | Reverse proxying APIs, auth-gated files  |

## 4. Recommended production architecture

Static files and API requests follow **different paths**.

```mermaid
flowchart TD
    U[Users / Browser] --> CF["AWS CloudFront<br/>CDN, global caching, HTTPS"]
    CF -->|"/ , JS, CSS, assets"| S3["S3 Bucket (private)<br/>Angular HTML, JS, CSS, images, fonts"]
    CF -->|"/api/*"| ALB[AWS ALB]
    ALB --> N["NGINX (optional)<br/>internal reverse proxy / custom routing"]
    N --> B[Node.js Backend API]
    B --> DB[(PostgreSQL / other services)]
```

| Browser request       | Destination                |
| --------------------- | -------------------------- |
| `/`                   | CloudFront → S3            |
| `/main.abc123.js`     | CloudFront → S3            |
| `/styles.abc123.css`  | CloudFront → S3            |
| `/assets/logo.svg`    | CloudFront → S3            |
| `/api/customers`      | CloudFront → ALB → Backend |
| `/api/transactions`   | CloudFront → ALB → Backend |

Configure CloudFront with **multiple origins and behaviors** to achieve this.

## 5. Files for S3 + CloudFront

Angular project before the production build:

```
enterprise-ai-assistant/
├── src/
│   ├── app/
│   ├── assets/
│   │   ├── images/
│   │   ├── icons/
│   │   └── documents/
│   ├── styles.css
│   └── index.html
├── public/
│   ├── favicon.ico
│   ├── robots.txt
│   └── manifest.webmanifest
├── angular.json
└── package.json
```

After `ng build --configuration production`, upload the generated artifacts to S3:

```
angular-build/
├── index.html
├── main-ABC123.js
├── styles-ABC123.css
├── polyfills-ABC123.js
├── assets/
│   ├── logo.svg
│   ├── dashboard-banner.webp
│   └── icons.svg
├── fonts/*.woff2
├── favicon.ico
├── robots.txt
└── manifest.webmanifest
```

| File type       | Examples                                              |
| --------------- | ----------------------------------------------------- |
| Build artifacts | `main.[hash].js`, `styles.[hash].css`, `polyfills`    |
| SPA entry point | `index.html` (short or no-cache headers)              |
| Images          | `.png`, `.jpg`, `.webp`, `.svg`                       |
| Fonts           | `.woff`, `.woff2`, `.ttf`                             |
| Videos / audio  | `.mp4`, `.webm`                                       |
| Documents       | Public `.pdf`, `.csv`                                 |
| JavaScript      | `.js`, `.mjs`                                         |
| Stylesheets     | `.css`                                                |
| Web manifests   | `.webmanifest`                                        |
| Misc            | `favicon.ico`, `robots.txt`, `sitemap.xml`            |

Production recommendations:

- Keep the S3 bucket **private**.
- Use CloudFront **Origin Access Control (OAC)** to access S3.
- Use **long cache lifetimes** for fingerprinted JS/CSS files.
- Give `index.html` a **short cache lifetime or no-cache** so new deployments are reflected.
- Do **not** upload source maps publicly unless you intentionally want to expose them.

## 6. Files for NGINX

NGINX is not a static-file storage location. It is primarily a web server and reverse proxy. The NGINX container holds mainly **configuration**:

```
nginx/
├── nginx.conf
├── Dockerfile
├── conf.d/
│   └── default.conf
└── errors/
    ├── 502.html
    └── 503.html
```

| File           | Purpose                              |
| -------------- | ------------------------------------ |
| `nginx.conf`   | Main NGINX configuration             |
| `default.conf` | Reverse proxy and routing rules      |
| `Dockerfile`   | Builds the NGINX container           |
| `502.html`     | Custom Bad Gateway error page        |
| `503.html`     | Custom Service Unavailable page      |

NGINX can also serve, if needed:

- **Reverse proxy traffic** (not static files): `/api/*` routed to Node.js, Python, Go, Java backends.
- **Dynamic server-generated files:** temporary reports, invoices or CSV exports on server disk, deleted shortly after download.
- **Legacy monolith templates:** server-side rendered views (PHP, Blade, ERB).
- **Private / auth-gated local assets:** sensitive documents on an encrypted local volume, served via `X-Accel-Redirect` (internal redirect) after the backend verifies permissions.
- **Custom maintenance pages:** local `502.html` / `maintenance.html` served when upstream services are down.

**Do not duplicate** Angular's production JS, CSS and image bundles in NGINX if S3 + CloudFront already serves them.

## 7. Uploaded customer files (banking Text-to-SQL application)

Examples: profile picture, KYC document, bank statement, transaction report.

Do **not** put these in the public Angular static-assets bucket. Use a **separate private S3 bucket**.

```mermaid
flowchart TD
    C[Customer Browser] --> B["Node.js Backend<br/>JWT, RBAC, authorization checks"]
    B --> S["Private S3 Bucket (not public)<br/>KYC, statements, reports, documents"]
```

The backend verifies authorization before issuing a **short-lived presigned URL** or streaming the file. For sensitive banking documents, never expose unrestricted public CloudFront or S3 URLs.

## 8. Which technology serves which files?

| File / responsibility         | S3 + CloudFront | NGINX         |
| ----------------------------- | --------------- | ------------- |
| Angular `index.html`          | Preferred       | Optional      |
| Angular JS bundles            | Preferred       | Optional      |
| CSS bundles                   | Preferred       | Optional      |
| Images and icons              | Preferred       | Optional      |
| Fonts                         | Preferred       | Optional      |
| Public PDFs                   | Preferred       | Optional      |
| Large videos                  | Preferred       | Not preferred |
| NGINX configuration           | No              | Required      |
| API reverse proxy             | No              | Yes           |
| Custom error pages            | Possible        | Yes           |
| Temporary local files         | Not ideal       | Yes           |
| Private customer documents    | Private S3      | Possible      |

## 9. Angular SPA routing gotcha

If a user opens `https://bank.example.com/dashboard`, Angular handles `/dashboard` via its client-side router. But CloudFront requests that path from S3, which looks for an object named `dashboard` and returns 403/404.

Configure an SPA fallback so **application routes return `index.html`**, while missing JS/CSS/assets still return genuine errors.

For an Angular **SSR** application, the HTML is rendered dynamically by the SSR server and cannot simply be treated as a static S3 object.

## 10. Local vs AWS production

| Local Docker Compose          | AWS Production                                  |
| ----------------------------- | ----------------------------------------------- |
| NGINX serves Angular build    | S3 + CloudFront serves Angular build            |
| NGINX proxies `/api`          | ALB routes `/api`                               |
| Node.js backend               | Node.js backend on ECS/EKS/EC2                  |
| PostgreSQL container          | Managed PostgreSQL such as RDS                  |
| Ollama container              | Ollama on suitable compute infrastructure       |

## Key principles

- **S3** = store static files.
- **CloudFront** = deliver static files globally.
- **NGINX** = reverse proxy and configurable web server.
- **ALB** = distribute incoming application traffic.
- **Node.js** = execute business logic.

For a typical AWS-hosted Angular enterprise application, don't deploy NGINX just to serve static frontend files when S3 + CloudFront already does that job.
