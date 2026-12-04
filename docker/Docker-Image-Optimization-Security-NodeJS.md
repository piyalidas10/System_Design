# Docker Image Optimization & Security – Node.js Version

This tutorial covers 11 Docker optimization and security practices using a Node.js application.

The main difference from a Go application: Go can compile into a standalone binary, whereas Node.js applications need the Node.js runtime to execute JavaScript. Therefore, we use a **Node.js multi-stage Docker build** rather than a Go binary with a `scratch` image.

Docker Image BEST Practices - From 1.1GB to 8MB : https://www.youtube.com/watch?v=4EeDdXNdP-A

---

## 1. A large Docker image for a small Node.js application

Imagine a simple Node.js Express application:

```js
const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Hello from Node.js!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

The source code is very small, but the Docker image can become hundreds of megabytes.

Why?

- Node.js runtime.
- Operating system packages.
- `node_modules` dependencies.
- Development dependencies.
- Build tools.
- Debugging utilities.
- Unnecessary files.
- Potentially exposed passwords and API keys.

**Objective:** Reduce unnecessary image contents, speed up Docker builds, and improve container security.

---

## 2. Understand Docker image layers

A Docker image consists of multiple layers. For example:

| Layer | Contents |
|---|---|
| Layer 5 – Application source code | `src/`, `dist/`, configuration |
| Layer 4 – `node_modules` | Installed dependencies |
| Layer 3 – Node.js runtime | Node.js and npm |
| Layer 2 – Linux packages | Operating system libraries |
| Layer 1 – Base image | Debian / Alpine |

*Conceptual illustration; actual layers depend on Dockerfile instructions.*

Two important rules:

1. **Docker layers are immutable.** Deleting a file in a later layer does not remove it from an earlier layer.
2. **Docker uses build cache.** When an instruction changes, subsequent layers may need rebuilding.

For example:

```dockerfile
COPY . .
RUN npm install
```

Every time the source code changes, Docker may execute `npm install` again. We fix this in Chapter 4.

---

## 3. `.dockerignore` – Exclude unnecessary files

When we execute:

```bash
docker build -t node-app .
```

Docker sends the **build context** (the current directory and its contents) to the builder.

Suppose our project structure looks like this:

```
node-app/
│
├── node_modules/
├── .git/
├── logs/
├── coverage/
├── .env
├── package.json
├── package-lock.json
├── Dockerfile
├── src/
└── .dockerignore
```

We don't want all these files inside our Docker build context.

Create `.dockerignore`:

```
node_modules
.git
.env
.env.*
logs
coverage
.npm
.vscode
.idea
*.log
.DS_Store
```

Why?

| File/folder | Reason to exclude |
|---|---|
| `node_modules` | Reinstall dependencies inside Docker |
| `.git` | Git history is unnecessary |
| `.env` | Prevent accidental secret exposure |
| `logs` | Unnecessary application logs |
| `coverage` | Testing reports aren't needed |
| `.vscode` | Editor configuration isn't needed |

> **Important:** `.dockerignore` prevents files from entering the build context. It does **not** replace proper secret management.

---

## 4. Put slow steps first – Improve Docker build caching

Consider this Dockerfile:

```dockerfile
FROM node:22

WORKDIR /app

COPY . .

RUN npm install

CMD ["node", "server.js"]
```

**Problem:** Every time we modify `server.js`, Docker may invalidate the `COPY . .` layer and rebuild the dependency installation layer. This is inefficient.

Improved Dockerfile:

```dockerfile
FROM node:22-bookworm-slim

WORKDIR /app

# Step 1: Copy dependency definitions first
COPY package.json package-lock.json ./

# Step 2: Install dependencies
RUN npm ci

# Step 3: Copy application source code
COPY . .

CMD ["node", "server.js"]
```

Now the build works like this:

**First build**

1. Copy `package.json` and `package-lock.json`
2. Install dependencies using `npm ci`
3. Copy application source code
4. Start Node.js application

**Second build – only `server.js` changes**

- **Cached:** Dependency installation reused
- **Rebuilt:** Application source copied again

> **Important difference:**
> - `npm install` can update the lockfile in certain situations.
> - `npm ci` installs dependencies strictly from the existing lockfile and is preferred for reproducible CI/CD builds.

---

## 5. Install less – Clean up in the same Docker layer

Suppose we install debugging tools inside our container:

```dockerfile
RUN apt-get update
RUN apt-get install -y curl vim nano
RUN apt-get clean
```

Problems:

- Unnecessary tools increase image size.
- Package metadata can remain in earlier layers.
- Debugging tools increase the potential attack surface.

Instead:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

Only install packages that the application genuinely needs.

For Node.js production dependencies:

```bash
npm ci --omit=dev
```

This excludes development dependencies such as:

- Jest
- ESLint
- TypeScript compiler (if compilation is already completed)
- Development-only testing tools

> **Note:** Don't remove runtime dependencies just because they are small or inconvenient. Native Node.js modules may also require operating-system libraries.

---

## 6. Choose the correct Node.js base image

The base image is specified using `FROM`. For example:

```dockerfile
FROM node:22
```

This provides Node.js, npm and an operating system environment.

Different image choices:

| Image | Purpose |
|---|---|
| `node:22` | General-purpose image |
| `node:22-bookworm-slim` | Smaller Debian-based image |
| `node:22-alpine` | Alpine Linux-based image |
| Distroless Node.js | Minimal runtime without a normal shell or package manager |

**Recommendation** for learning and most enterprise Node.js applications:

```dockerfile
FROM node:22-bookworm-slim
```

Alpine can be smaller, but some native Node.js modules have compatibility issues because Alpine uses **musl** rather than **glibc**.

Distroless is another option for production, but it requires more careful configuration and debugging practices.

---

## 7. Multi-stage Docker builds – Separate build and runtime

This is one of the most important concepts.

Imagine we have an Angular/Node.js application or a Node.js TypeScript application.

During development/building, we may need:

- TypeScript compiler
- Build tools
- Development dependencies
- Source code

But the production application may only need:

- Node.js runtime
- Compiled JavaScript
- Production dependencies

We don't want all development tools in the final production image.

Example Dockerfile:

```dockerfile
# =================================
# Stage 1: BUILD
# =================================
FROM node:22-bookworm-slim AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build


# =================================
# Stage 2: PRODUCTION DEPENDENCIES
# =================================
FROM node:22-bookworm-slim AS production-deps

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev \
    && npm cache clean --force


# =================================
# Stage 3: FINAL RUNTIME
# =================================
FROM node:22-bookworm-slim AS runtime

WORKDIR /app

ENV NODE_ENV=production

COPY --from=production-deps /app/node_modules ./node_modules

COPY --from=build /app/dist ./dist

USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

> This example assumes your build produces `dist/server.js`. Adjust it to match your application's actual build output.

### How multi-stage builds work

```mermaid
flowchart TD
    A["Stage 1 – Build<br/>Full dependencies + TypeScript compiler + source code"]
    B["Stage 2 – Production dependencies<br/>Only npm production dependencies"]
    C["Stage 3 – Runtime<br/>Node.js runtime + dist + production node_modules<br/>(Final production image)"]

    A -- "Copy compiled application (dist)" --> C
    B -- "Copy production dependencies (node_modules)" --> C
```

The build tools and development dependencies remain in earlier stages, not in the final image.

> **Important:** Unlike Go, Node.js cannot generally use an empty `scratch` image as its final stage because it needs the Node.js runtime and its supporting libraries.

---

## 8. Keep secrets out of the Docker image

Suppose your Node.js application connects to PostgreSQL:

```
DB_HOST=localhost
DB_USER=admin
DB_PASSWORD=MySecretPassword
JWT_SECRET=my-secret-key
```

**Never do this:**

```dockerfile
COPY .env .
```

**Also avoid:**

```dockerfile
ARG DB_PASSWORD
ENV DB_PASSWORD=$DB_PASSWORD
```

These approaches can expose secrets through image layers, metadata or build history.

For build-time secrets, Docker BuildKit supports **secret mounts**.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-bookworm-slim AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```

Build command:

```bash
docker build \
  --secret id=npmrc,src=.npmrc \
  -t node-app .
```

The `.npmrc` file is temporarily mounted during the installation command instead of being copied into an image layer.

For runtime secrets, use your deployment platform's secret-management mechanism, such as Docker Compose secrets or Kubernetes Secrets with appropriate access controls.

> **Important:** If a secret has already been committed or shipped in an image, removing the file is not sufficient. **Rotate or revoke that secret.**

---

## 9. Don't run the application as root

By default, containers may run as root. Root has extensive permissions inside the container.

For a production application, use a non-root user. The official Node.js image includes a `node` user.

Add:

```dockerfile
USER node
```

Example:

```dockerfile
FROM node:22-bookworm-slim

WORKDIR /app

COPY --chown=node:node package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

Now the application runs using the non-root `node` user rather than root.

**Why does this matter?** If an attacker exploits a vulnerability in your application, the attacker's permissions are restricted compared with a root-running process.

---

## 10. Let the Node.js application shut down gracefully

When you execute:

```bash
docker stop node-container
```

Docker sends a `SIGTERM` signal to the container's main process.

The application should:

1. Stop accepting new requests.
2. Finish ongoing requests.
3. Close database connections.
4. Release resources.
5. Exit cleanly.

Example Node.js code:

```js
const express = require('express');

const app = express();

const server = app.listen(3000, () => {
    console.log('Server running on port 3000');
});

process.on('SIGTERM', () => {
    console.log('SIGTERM received');

    server.close(async () => {
        console.log('HTTP server closed');

        // Close database connections here.

        process.exit(0);
    });
});
```

Use the Docker **exec form**:

```dockerfile
CMD ["node", "server.js"]
```

Avoid:

```dockerfile
CMD node server.js
```

Why?

- The exec form starts Node.js directly as the main process (PID 1), allowing it to receive termination signals directly.
- The shell form can introduce an intermediate shell process and interfere with signal delivery.

For production, also implement a shutdown timeout and handle `SIGINT` where appropriate.

---

## 11. Keep the Docker image updated

Suppose we use:

```dockerfile
FROM node:22-bookworm-slim
```

The tag is a label. The image behind it may change as the publisher updates it.

For reproducible builds, pin the base image using its **digest**:

```dockerfile
FROM node:22-bookworm-slim@sha256:YOUR_VERIFIED_DIGEST
```

The digest must be obtained from the actual image you intend to use; never use a made-up digest.

However, pinning alone is not enough because security fixes will not automatically enter the pinned image.

Use:

- **Dependabot or Renovate** – Update dependencies and image references.
- **Docker Scout** – Scan container images.
- **Trivy** – Scan vulnerabilities and misconfigurations.
- **CI/CD pipeline** – Automatically rebuild and scan images.
- **Regular base-image updates** – Receive security fixes.

---

## Final comparison: Go vs Node.js Docker optimization

| Original Go tutorial | Node.js equivalent |
|---|---|
| `go.mod`, `go.sum` | `package.json`, `package-lock.json` |
| `go mod download` | `npm ci` |
| `go build` | `npm run build` |
| Compiled Go binary | Compiled JS / application source |
| `CGO_ENABLED=0` | No direct equivalent |
| `scratch` final image | Node.js slim or distroless image |
| Go runtime dependencies | Node.js runtime dependencies |
| `USER 65532` | `USER node` |
| `ENTRYPOINT ["./server"]` | `CMD ["node", "dist/server.js"]` |
| Docker BuildKit secrets | Docker BuildKit secrets |
| Docker Scout / Trivy | Docker Scout / Trivy |

---

## What should you remember?

### 11 Docker optimization practices

1. Understand Docker image layers and caching
2. Use `.dockerignore`
3. Copy package files before source code
4. Use `npm ci` for reproducible installation
5. Install only necessary packages
6. Choose an appropriate Node.js base image
7. Use multi-stage Docker builds
8. Keep secrets outside image layers
9. Run containers as non-root users
10. Handle `SIGTERM` gracefully
11. Pin, update and scan base images

---

## Practical commands to test

```bash
# Build Docker image
docker build -t node-app .

# Check image size
docker images node-app

# Run container
docker run -d -p 3000:3000 --name node-container node-app

# Check running container
docker ps

# Check application logs
docker logs node-container

# Inspect image layers
docker history node-app

# Stop container
docker stop node-container

# Remove container
docker rm node-container
```

---

**Recommendation for your learning:** Practise these concepts with a Node.js + Express + PostgreSQL application first. Then apply the same techniques to your Angular 19 + Node.js + Docker Compose projects.

The most important concept to understand deeply is that **multi-stage builds separate the build environment from the production runtime environment**. This improves image size, security and maintainability.
