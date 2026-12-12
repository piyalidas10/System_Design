# Docker Compose – Complete Practical Guide

A 10-chapter walkthrough of Docker Compose, using an **Enterprise AI Data Assistant** (Angular + Node.js + PostgreSQL + Ollama + NGINX) as the real-world example.

The objective is to understand not just the commands, but **why** each feature is needed in an enterprise application.

---

## 1. Application Architecture

```
USER / BROWSER
      |
NGINX (port 80)  -- reverse proxy, single entry point
      |
      +--> Angular frontend   :4200
      +--> Node.js backend    :3000
                |
                +--> PostgreSQL :5432   (database)
                +--> Ollama     :11434  (LLM)
```

NGINX routes requests to Angular and Node; Node communicates with PostgreSQL and Ollama. Each service runs in its own container.

Why?

- Restart Node.js without restarting PostgreSQL.
- Upgrade Ollama independently.
- Replace Angular without deleting database records.

**Key concept:** one main application component per container.

---

## 2. Chapters 1–2: Docker Networking – Why `localhost` Fails

```js
const db = new Pool({
  host: "localhost",
  port: 5432
});
```

Even with PostgreSQL running, Node.js reports `Connection refused`.

- `localhost` inside the Node.js container = the Node.js container itself.
- `localhost` inside the PostgreSQL container = the PostgreSQL container itself.

They are two different network environments.

**Solution:** create a Docker network and attach both containers.

```bash
docker network create textsql-network

docker run -d --name postgres --network textsql-network postgres:17
docker run -d --name backend  --network textsql-network my-backend
```

Node.js can now use the container name as hostname:

```js
host: "postgres",
port: 5432
```

| Address          | Meaning                                  |
| ---------------- | ---------------------------------------- |
| `localhost`      | Current container                        |
| `postgres`       | PostgreSQL service/container on network  |
| `ollama`         | Ollama service/container on network      |
| `localhost:80`   | Your computer's published application port |

Docker provides DNS-based service discovery on user-defined networks, so you never hardcode container IP addresses.

---

## 3. Chapter 3: Docker Compose – One File Instead of Many Commands

Project structure:

```
Enterprise-AI-Data-Assistant/
├── compose.yaml
├── .env
├── .gitignore
├── frontend/
│   └── Dockerfile
├── backend/
│   └── Dockerfile
└── nginx/
    ├── Dockerfile
    └── nginx.conf
```

Simplified example:

```yaml
services:

  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: text_to_sql_demo
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data

  ollama:
    image: ollama/ollama
    volumes:
      - ollama-data:/root/.ollama

  backend:
    build: ./backend
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      OLLAMA_URL: http://ollama:11434
    depends_on:
      - postgres
      - ollama

  frontend:
    build: ./frontend

  nginx:
    build: ./nginx
    ports:
      - "80:80"

volumes:
  postgres-data:
  ollama-data:
```

> This is an illustrative starting point, not a production-ready configuration. It still needs health checks, proper secrets, and other security settings.

```bash
docker compose up -d   # start everything
docker compose down    # stop everything
```

Compose reads the YAML and creates the containers, network and declared volumes.

**Remember:** Docker = container platform. Docker Compose = tool to define and manage multiple containers together.

---

## 4. Chapter 4: Container-to-Container Communication

Backend `.env`:

```env
DB_HOST=postgres
DB_PORT=5432

OLLAMA_URL=http://ollama:11434
OLLAMA_MODEL=phi3
```

Node.js:

```js
const pool = new Pool({
  host: process.env.DB_HOST,
  port: process.env.DB_PORT
});
```

Do **not** use `DB_HOST=localhost` or `OLLAMA_URL=http://localhost:11434`, because Node.js runs inside a container.

### Internal port vs published port

```yaml
postgres:
  ports:
    - "5433:5432"
```

| Port | Used by                              |
| ---- | ------------------------------------ |
| 5433 | Your Windows host machine            |
| 5432 | Containers communicating internally  |

The backend still connects to `postgres:5432`, **not** `postgres:5433`.

`5433:5432` means `Host:5433 → PostgreSQL container:5432`.

**Enterprise recommendation:** don't publish PostgreSQL or Ollama ports unless there is a specific operational requirement.

---

## 5. Chapter 5: `depends_on` vs Health Checks

Docker starts all services, but PostgreSQL needs a few more seconds to initialize. Node.js connects immediately and gets `ECONNREFUSED`.

```yaml
backend:
  depends_on:
    - postgres
```

This only ensures PostgreSQL **starts** before the backend.

> A container being started does not mean the application is ready.

### Solution: health check

```yaml
services:

  postgres:
    image: postgres:17
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U postgres -d text_to_sql_demo
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

  backend:
    build: ./backend
    depends_on:
      postgres:
        condition: service_healthy
```

Flow:

1. Docker starts PostgreSQL.
2. Docker runs `pg_isready` periodically.
3. PostgreSQL responds successfully → marked healthy.
4. Docker starts the backend.

### What about Ollama?

A running Ollama container doesn't mean the Phi-3 model has been downloaded. Consider separate readiness checks for:

- Ollama API availability.
- Phi-3 model availability.

The backend should also implement connection retries and controlled error handling.

| Feature       | Responsibility                                                     |
| ------------- | ------------------------------------------------------------------ |
| `depends_on`  | Controls startup order                                             |
| `healthcheck` | Checks application readiness                                       |
| `restart`     | Restarts a container when its process exits (per restart policy)   |

---

## 6. Chapter 6: Docker Volumes – Persistent Data

After `docker compose down` and a fresh start, will customer records disappear? It depends on where PostgreSQL stores its data. Containers are replaceable; important data must live outside the container's writable layer.

### Named volume

```yaml
services:
  postgres:
    image: postgres:17
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

- `docker compose down` removes containers, but the named volume remains.
- `docker compose up -d` re-attaches the existing volume.

### Named volume vs bind mount

| Feature              | Named volume                 | Bind mount                         |
| -------------------- | ---------------------------- | ---------------------------------- |
| Storage location     | Docker managed               | Host filesystem                    |
| Main purpose         | Persistent application data  | Source code and development files  |
| Example              | PostgreSQL data              | Angular source code                |
| Container recreation | Data survives                | Host files survive                 |

For this project:

```yaml
volumes:
  postgres-data:   # database information
  ollama-data:     # downloaded LLM models
```

For development, share source code with a bind mount:

```yaml
volumes:
  - ./backend:/app
```

### Dangerous command

```bash
docker compose down -v
```

This also removes the Compose-managed named volumes. PostgreSQL data and downloaded Ollama models can be deleted. Never run it casually.

---

## 7. Chapter 7: Environment Variables vs Secrets

Never hardcode credentials such as `DB_PASSWORD` or `JWT_SECRET` in `compose.yaml`.

### Method 1: `.env` file

`.env`:

```env
DB_PASSWORD=your_password
JWT_SECRET=your_secret
```

`compose.yaml`:

```yaml
services:
  postgres:
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

Add `.env` to `.gitignore`.

### Method 2: `env_file`

```yaml
services:
  backend:
    env_file:
      - ./backend/.env
```

| Feature  | `.env` interpolation             | `env_file`                                 |
| -------- | -------------------------------- | ------------------------------------------ |
| Purpose  | Supplies values to Compose       | Supplies environment variables to a container |
| Syntax   | `${DB_PASSWORD}`                 | File path                                  |
| Used by  | Compose configuration            | Application process                        |

### Method 3: Docker secrets

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

The password is mounted as a file inside the container.

> Compose secrets are not equivalent to a managed enterprise secrets vault. For a production banking deployment, consider AWS Secrets Manager or another centralized secret-management solution.

---

## 8. Chapter 8: Everyday Docker Compose Commands

| Command                            | Purpose                                  |
| ---------------------------------- | ---------------------------------------- |
| `docker compose up -d`             | Start all services in background         |
| `docker compose down`              | Stop and remove containers and network   |
| `docker compose ps`                | View service status                      |
| `docker compose logs`              | View logs from all services              |
| `docker compose logs backend`      | View backend logs                        |
| `docker compose restart backend`   | Restart backend                          |
| `docker compose exec backend sh`   | Open shell inside backend                |
| `docker compose build`             | Build service images                     |
| `docker compose up -d --build`     | Rebuild and start                        |
| `docker compose config`            | Validate and render Compose configuration|

### Debugging example: "Database connection failed"

```bash
# Step 1 – check containers
docker compose ps

# Step 2 – PostgreSQL logs
docker compose logs postgres

# Step 3 – backend logs
docker compose logs backend

# Step 4 – enter the backend container
docker compose exec backend sh

# Step 5 – check environment variables (expected output: postgres)
printenv DB_HOST
```

The tutorial also covers `docker compose watch`, which synchronizes changed files or rebuilds images during development.

---

## 9. Chapter 9: Development vs Production Configurations

| Configuration | Development            | Production                                   |
| ------------- | ---------------------- | -------------------------------------------- |
| Angular       | Development server     | Optimized static build                       |
| Node.js       | Development reload     | Production process                           |
| PostgreSQL    | Local container        | Managed database or secured database cluster |
| Ollama        | Local model            | Approved model infrastructure                |
| Source code   | Bind mount             | Built image                                  |
| Debugging     | Detailed logs          | Centralized monitoring                       |
| Secrets       | Local `.env`           | Secrets manager                              |

Use multiple Compose files:

```
Enterprise-AI-Data-Assistant/
├── compose.yaml
├── compose.override.yaml
├── compose.prod.yaml
├── frontend/
├── backend/
└── nginx/
```

Development (automatically merges `compose.override.yaml`):

```bash
docker compose up -d
```

Production:

```bash
docker compose \
  -f compose.yaml \
  -f compose.prod.yaml \
  up -d
```

Common configuration is reused; only differing settings are overridden. For example, production might remove source-code bind mounts and use stricter restart policies.

The tutorial also introduces **Compose profiles**, which let optional services (e.g. a database admin tool) run only when explicitly requested.

---

## 10. Chapter 10: Docker Compose vs Kubernetes

Docker Compose primarily manages containers on a **single Docker host**. If the server is overloaded or goes offline, Compose cannot automatically move the application to another machine.

Kubernetes solves multi-machine orchestration:

- Scheduling containers across multiple worker nodes.
- Scaling application replicas.
- Restarting failed containers.
- Service discovery and networking.
- Managing persistent storage.
- Rolling deployments.

| Feature           | Docker Compose                       | Kubernetes                      |
| ----------------- | ------------------------------------ | ------------------------------- |
| Main purpose      | Multi-container management           | Container orchestration         |
| Typical env       | Local development, single host       | Multi-node clusters             |
| Scaling           | Multiple instances on one host       | Distributed replicas            |
| Self-healing      | Restart policies                     | Controllers and probes          |
| Load balancing    | Limited to configured infrastructure | Built-in service abstractions   |
| Complexity        | Low                                  | Higher                          |

Compose is often sufficient for local development, testing and applications that fit on one server. Kubernetes is useful when workloads need orchestration across multiple machines.

---

## 11. Learning Checklist

- [ ] 1. **Docker networking** – understand `localhost`, service names and internal DNS.
- [ ] 2. **Docker Compose** – define Angular, Node, PostgreSQL, Ollama and NGINX.
- [ ] 3. **Port mapping** – expose only the required browser-facing port.
- [ ] 4. **`depends_on` and health checks** – control startup order and readiness.
- [ ] 5. **Named volumes** – persist PostgreSQL data and Ollama models.
- [ ] 6. **Bind mounts** – share source code during development.
- [ ] 7. **Environment variables** – configure database and LLM connections.
- [ ] 8. **Docker secrets** – protect sensitive credentials.
- [ ] 9. **Logs and debugging** – inspect and troubleshoot individual services.
- [ ] 10. **Development and production** – maintain separate configurations.
- [ ] 11. **Kubernetes** – understand when single-host Compose is no longer sufficient.

---

## 12. Test Your Understanding

1. Why does `localhost` fail when Node.js tries to connect to PostgreSQL in another container?
   - A. Because PostgreSQL requires a public IP
   - B. Because `localhost` refers to the current container
   - C. Because Docker blocks database connections
2. What does `depends_on` guarantee in its short form?
   - A. The database is fully ready
   - B. The database has started before the dependent service
   - C. The database will never restart
3. Which storage should you use for PostgreSQL persistent data?
   - A. Container writable layer
   - B. Named volume
   - C. Container IP
4. What does `5433:5432` mean?
   - A. Host port 5433 maps to container port 5432
   - B. Container port 5433 maps to host port 5432
   - C. Both ports are internal only
5. When should you consider Kubernetes instead of Compose?
   - A. When starting a small local project
   - B. When you need multi-node orchestration and distributed scaling
   - C. Whenever you use PostgreSQL

<details>
<summary>Answers</summary>

1. B
2. B
3. B
4. A
5. B

</details>

---

**Recommendation:** before moving to Kubernetes, make sure you can independently configure networking, health checks, volumes, secrets and environment-specific Compose files in your existing project. These are foundational containerization skills.
