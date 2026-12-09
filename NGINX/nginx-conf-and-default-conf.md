# NGINX Configuration Files: `nginx.conf` and `conf.d/default.conf`

There are two different configuration files to understand:

1. `/etc/nginx/nginx.conf` – the **main** NGINX configuration.
2. `/etc/nginx/conf.d/default.conf` – the **application-specific** reverse proxy configuration.

View the main file with:

```sh
cat /etc/nginx/nginx.conf
```

---

## 1. Main configuration: `/etc/nginx/nginx.conf`

Standard default configuration:

```nginx
user nginx;
worker_processes auto;

error_log /var/log/nginx/error.log notice;
pid /var/run/nginx.pid;


events {
    worker_connections 1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;

    #tcp_nopush on;

    keepalive_timeout 65;

    #gzip on;

    include /etc/nginx/conf.d/*.conf;
}
```

### Explanation of each directive

| Configuration              | Purpose                                         |
| -------------------------- | ----------------------------------------------- |
| `user nginx`               | Runs NGINX worker processes as the `nginx` user |
| `worker_processes auto`    | Automatically determines the worker process count |
| `error_log`                | Stores NGINX error logs                         |
| `pid`                      | Stores the NGINX master process ID              |
| `events`                   | Configures connection handling                  |
| `worker_connections 1024`  | Maximum connections per worker                  |
| `http`                     | Contains the HTTP server configuration          |
| `mime.types`               | Maps file extensions to MIME types              |
| `default_type`             | Default response content type                   |
| `log_format`               | Defines the access-log format                   |
| `access_log`               | Stores HTTP access logs                         |
| `sendfile on`              | Enables efficient file transfer                 |
| `keepalive_timeout`        | Keeps client connections alive                  |
| `include`                  | Loads additional configuration files            |

The main `nginx.conf` loads additional configuration using:

```nginx
include /etc/nginx/conf.d/*.conf;
```

This is how NGINX loads the application's reverse proxy configuration separately.

---

## 2. Application config: `nginx/conf.d/default.conf`

For the Enterprise AI Data Assistant (Angular + Node.js + PostgreSQL + Ollama), `default.conf` configures NGINX as a reverse proxy between the browser, the Angular frontend and the Node.js backend.

A minimal example:

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://frontend:4200;
    }

    location /api/ {
        proxy_pass http://backend:3000/;
    }
}
```

Complete version:

```nginx
server {
    listen 80;
    server_name localhost;

    # Angular Frontend
    location / {
        proxy_pass http://frontend:4200;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Node.js Backend API
    location /api/ {
        proxy_pass http://backend:3000/;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Health Check
    location /nginx-health {
        access_log off;
        default_type text/plain;
        return 200 "Nginx is running";
    }
}
```

---

## 3. How it works

```mermaid
flowchart TD
    B["Browser<br/>http://localhost"] --> N["NGINX :80<br/>Reverse Proxy"]
    N -->|"/"| A["Angular<br/>frontend:4200"]
    N -->|"/api/"| J["Node.js<br/>backend:3000"]
```

**Example 1 – Angular request**

- Browser requests `GET http://localhost/`
- NGINX forwards it to `http://frontend:4200/`
- The Angular frontend responds with the application.

**Example 2 – Node.js API request**

- Angular makes an HTTP request: `this.http.get('/api/customers');`
- Browser requests `GET http://localhost/api/customers`
- NGINX forwards it to `http://backend:3000/customers`

**Important:** Because `proxy_pass` ends with `/`, NGINX removes the matching `/api/` prefix when forwarding the request. Without the trailing slash (`proxy_pass http://backend:3000;`), the full `/api/customers` path would be forwarded.

---

## 4. Important directives

| Directive          | Meaning                                       |
| ------------------ | --------------------------------------------- |
| `server`           | Defines a virtual HTTP server                 |
| `listen 80`        | Listens on port 80                            |
| `server_name`      | Defines the server hostname                   |
| `location /`       | Matches frontend routes                       |
| `location /api/`   | Matches backend API routes                    |
| `proxy_pass`       | Forwards requests to another service          |
| `proxy_set_header` | Passes request information to the destination |
| `return 200`       | Returns an HTTP success response              |

---

## 5. Where to create these files

Recommended project structure:

```
Enterprise-AI-Data-Assistant/
├── nginx/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── conf.d/
│       └── default.conf
├── frontend/
│   └── Angular application
├── backend/
│   └── Node.js application
└── docker-compose.yml
```

---

## 6. How to test NGINX

Inside the running NGINX container, validate the configuration:

```sh
nginx -t
```

Expected output:

```
syntax is ok
test is successful
```

Reload the configuration:

```sh
nginx -s reload
```

Test the health endpoint in the browser:

```
http://localhost/nginx-health
```

Expected response:

```
Nginx is running
```

---

## Key concept

The browser communicates with NGINX on port 80. Angular and Node.js communicate through Docker's internal network, so ports 4200 and 3000 don't need to be exposed to the host machine.
