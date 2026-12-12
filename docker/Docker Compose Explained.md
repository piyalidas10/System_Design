# Docker Compose Explained – Complete Tutorial Summary

## Table of Contents

1. [Three commands and a refused connection](#1-three-commands-and-a-refused-connection)
2. [Doing it by hand – Docker Network](#2-doing-it-by-hand--docker-network)
3. [One file that describes the whole application – Docker Compose](#3-one-file-that-describes-the-whole-application--docker-compose)
4. [How containers find each other – Docker DNS](#4-how-containers-find-each-other--docker-dns)
5. [Started is not the same as ready – Health Checks](#5-started-is-not-the-same-as-ready--health-checks)
6. [Data that survives – Docker Volumes](#6-data-that-survives--docker-volumes)
7. [Settings and Secrets](#7-settings-and-secrets)
8. [A day with Docker Compose – Everyday Commands](#8-a-day-with-docker-compose--everyday-commands)
9. [One application, several setups – Development vs Production](#9-one-application-several-setups--development-vs-production)
10. [Where Docker Compose stops – Kubernetes](#10-where-docker-compose-stops--kubernetes)
11. [The 10 most important lessons](#the-10-most-important-lessons-from-the-tutorial)
12. [Applying this to the Enterprise AI Data Assistant](#how-these-concepts-apply-to-your-enterprise-ai-data-assistant)

---

## 1. Three commands and a refused connection

The tutorial starts with an application made of three components:

| Component | Role |
|---|---|
| **Go Web Server** | Creates short URLs |
| **PostgreSQL** | Permanent database |
| **Redis** | In-memory cache |

Three separate containers run three separate services, started with three separate `docker run` commands.

The Go application then fails with:

```
Connection refused
```

**Why?** The application tries to connect to PostgreSQL using `localhost`, but PostgreSQL runs inside *another* container.

This introduces the first important Docker concept: **container networking**.

---

## 2. Doing it by hand – Docker Network

Each application component should run in its own container.

| Container | Responsibility |
|---|---|
| Go Web Server | Application logic |
| PostgreSQL | Persistent data |
| Redis | Fast caching |

To let containers communicate, create a Docker network:

```bash
docker network create app-network
```

Start PostgreSQL:

```bash
docker run -d \
  --name database \
  --network app-network \
  -e POSTGRES_PASSWORD=secret \
  -v postgres-data:/var/lib/postgresql/data \
  postgres
```

Start Redis:

```bash
docker run -d \
  --name cache \
  --network app-network \
  redis
```

Start the application:

```bash
docker run -d \
  --name web \
  --network app-network \
  -p 8080:8080 \
  web-app
```

Concepts introduced:

- **Docker Network** – allows containers to communicate.
- **Environment Variables** – provide configuration such as passwords.
- **Named Volumes** – preserve database data.
- **Port Publishing** – lets users reach the application from their computer.

**The problem:** running all these commands manually is hard to maintain and hard to share with teammates.

---

## 3. One file that describes the whole application – Docker Compose

Instead of running multiple commands, define everything in one file: `compose.yaml`.

```yaml
services:
  database:
    image: postgres
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres-data:/var/lib/postgresql/data

  cache:
    image: redis

  web:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_HOST: database
      REDIS_HOST: cache

volumes:
  postgres-data:
```

Run:

```bash
docker compose up
```

Docker Compose automatically:

1. Creates a Docker network.
2. Creates the required volumes.
3. Creates containers for each service.
4. Starts the services.

> **Important:** Docker Compose is a tool built on top of Docker. It reads the YAML description and instructs Docker to create and manage the resources.

> The `version` field in modern Compose files is **obsolete** and can be omitted.

---

## 4. How containers find each other – Docker DNS

Inside a container:

```
localhost = that same container
```

```mermaid
flowchart LR
    subgraph Wrong["Incorrect"]
        W1["Web container"] -->|"localhost:5432"| W2["Looks for PostgreSQL<br/>inside the web container ❌"]
    end
    subgraph Right["Correct"]
        R1["Web"] -->|"database:5432"| R2["Database<br/>(port 5432) ✅"]
    end
```

Docker DNS resolves the **service name** to the container's IP. Compose creates a default network and registers each service under its service name. Therefore:

```env
DB_HOST=database
DB_PORT=5432

REDIS_HOST=cache
REDIS_PORT=6379
```

### Two rules

- **Rule 1:** Containers communicate using **service names**, not container IP addresses.
- **Rule 2:** Containers on the same Docker network communicate using their **internal ports**. They do not need published host ports.

Example:

```yaml
database:
  ports:
    - "5433:5432"
```

Your computer connects using port `5433`, but the web container still connects using `database:5432`.

---

## 5. Started is not the same as ready – Health Checks

If PostgreSQL starts before the web application, Docker reports it as *running*, but PostgreSQL may still be initializing its database files. The application connects too early and fails.

### A. `depends_on`

```yaml
web:
  depends_on:
    - database
```

Controls startup order, but the short syntax only waits for the dependency container to **start**.

### B. Health Check

```yaml
database:
  image: postgres
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U postgres"]
    interval: 5s
    timeout: 3s
    retries: 5
```

Then:

```yaml
web:
  depends_on:
    database:
      condition: service_healthy
```

Compose now waits until PostgreSQL passes its health check before starting the web application.

The tutorial also mentions **restart policies** and **application-level connection retries**.

> **Key lesson:** A container being started does not mean its application is ready to accept requests.

---

## 6. Data that survives – Docker Volumes

What happens on:

```bash
docker compose down
```

Containers are stopped and removed. If PostgreSQL stores its files only inside its container, the data can disappear with it. The solution is **Docker Volumes**.

### Named Volume

- Managed by Docker.
- Suitable for database storage.
- Survives container removal.

```yaml
volumes:
  - postgres-data:/var/lib/postgresql/data
```

### Bind Mount

- Maps a folder from your computer into the container.
- Useful during development.
- Changes on your computer are visible inside the container.

```yaml
volumes:
  - ./app:/app
```

### Command distinction

| Command | Effect |
|---|---|
| `docker compose down` | Removes containers and network, **preserves** named volumes |
| `docker compose down -v` | Also **removes** named volumes |

> ⚠️ **Be careful:** `down -v` can delete your persistent database data.

---

## 7. Settings and Secrets

Storing database passwords directly in `compose.yaml` is bad practice.

### A. `.env` file

`.env`:

```env
POSTGRES_PASSWORD=my-secret-password
```

`compose.yaml`:

```yaml
services:
  database:
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

Add `.env` to `.gitignore` so it is not committed to Git.

### B. `env_file`

```yaml
services:
  web:
    env_file:
      - .env
```

| Feature | Purpose |
|---|---|
| `${VARIABLE}` | Substitutes values into the Compose file |
| `env_file` | Passes environment variables into the container |

### C. Docker Secrets

For sensitive credentials:

```yaml
services:
  database:
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

The secret is mounted inside the container at:

```
/run/secrets/db_password
```

The official PostgreSQL image supports reading its password via `POSTGRES_PASSWORD_FILE`.

> Environment variables can still be inspected by processes and users with sufficient container access.

---

## 8. A day with Docker Compose – Everyday Commands

| Command | Purpose |
|---|---|
| `docker compose up -d` | Start services in the background |
| `docker compose ps` | List services and their status |
| `docker compose logs` | View logs from all services |
| `docker compose logs web` | View logs of a particular service |
| `docker compose exec database bash` | Execute a command inside a running container |
| `docker compose up -d` | Apply configuration changes and recreate affected services when needed |

### Docker Compose Watch

Automatically synchronizes or rebuilds containers when source files change.

```yaml
services:
  web:
    build: .
    develop:
      watch:
        - action: rebuild
          path: ./src
```

Two actions:

- **sync** – synchronizes changed files into the running container.
- **rebuild** – rebuilds and replaces the container when required.

---

## 9. One application, several setups – Development vs Production

| Development | Production |
|---|---|
| Bind mounts | Built application images |
| Compose Watch | No Compose Watch |
| Development ports | Controlled port exposure |
| Convenient debugging | Stricter restart settings |

Instead of maintaining two separate Compose files, Docker supports **merging multiple files**:

```
project/
│
├── compose.yaml
├── compose.override.yaml
└── compose.production.yaml
```

Development (`compose.override.yaml` is merged automatically):

```bash
docker compose up -d
```

Production:

```bash
docker compose \
  -f compose.yaml \
  -f compose.production.yaml \
  up -d
```

### Compose Profiles

Profiles let optional services run only when explicitly requested – e.g. a database admin tool needed locally but not in production.

---

## 10. Where Docker Compose stops – Kubernetes

Docker Compose manages containers on a **single machine**. It can run multiple copies of a service on that machine, but it cannot distribute them across machines or move them to another server if the machine fails. For that you need a **container orchestrator**.

| Docker Compose | Kubernetes |
|---|---|
| Runs containers on one machine | Runs workloads across multiple machines |
| Manages services, networks and volumes | Supports scaling and workload scheduling |
| Suited to local development and single-server deployments | Provides orchestration and recovery capabilities |

Docker Compose is sufficient for:

- Local development.
- Integration testing with real databases.
- Applications that fit on one server.

Kubernetes or Docker Swarm is more appropriate when workloads need orchestration across multiple machines.

---

## The 10 most important lessons from the tutorial

| # | Concept | What you should remember |
|---|---|---|
| 1 | One program per container | Separate application, database and cache. |
| 2 | Docker Network | Containers communicate over a shared network. |
| 3 | Docker Compose | Manage multiple services using one YAML file. |
| 4 | Docker DNS | Use service names instead of container IPs. |
| 5 | Internal ports | Container-to-container communication uses internal ports. |
| 6 | Health Checks | Started does not mean ready. |
| 7 | Volumes | Containers are disposable; persistent data needs volumes. |
| 8 | Secrets | Avoid committing passwords to Git. |
| 9 | Compose Overrides | Use different configurations for development and production. |
| 10 | Kubernetes | Use orchestration when applications need multiple machines. |

---

## How these concepts apply to your Enterprise AI Data Assistant

The project uses **Angular, Node.js, PostgreSQL, Ollama and NGINX**. The same Docker Compose principles apply directly.

### Docker Compose architecture

```mermaid
flowchart TB
    Browser --> NGINX["NGINX – Port 80<br/>Reverse proxy"]
    NGINX --> Angular["Angular<br/>Frontend :4200"]
    NGINX --> Node["Node.js<br/>Backend :3000"]

    subgraph Net["Internal Docker Network"]
        Node --> PG["PostgreSQL<br/>5432"]
        Node --> Ollama["Ollama<br/>11434"]
    end

    PG --- V1[("postgres-data volume")]
    Ollama --- V2[("ollama-models volume")]
```

The Node.js backend should use:

```env
DB_HOST=postgres
DB_PORT=5432

OLLAMA_URL=http://ollama:11434
```

**Not** `localhost`.

### Checklist for the project

- PostgreSQL health checks.
- `depends_on` with `condition: service_healthy`.
- Named volumes for PostgreSQL and Ollama.
- `.env` for configuration.
- Restricted port publishing.
- Separate production and development Compose configurations.
