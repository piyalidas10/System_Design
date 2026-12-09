# Name-Based Virtual Hosting (Multiple Websites on a Single Server)

This practical demonstrates an important NGINX concept: **Name-Based Virtual Hosting**, i.e. hosting multiple websites on a single NGINX server. It also explains why we need `default_server`.

Commands for this practical are in [multi-websites.md](multi-websites.md).

## 1. What are we trying to achieve?

Imagine one Linux server with one NGINX installation and one IP address:

`127.0.0.1`

But you want to host two different websites:

- `kplabs.internal`
- `news.internal`

Instead of installing NGINX twice or creating two servers, NGINX can host both websites using **multiple server blocks**.

## 2. Step 1 – Configure multiple server blocks

```nginx
server {
    listen 80;
    server_name kplabs.internal;

    location / {
        root /usr/share/nginx/html/kplabs;
        index kplabs.html;
    }
}

server {
    listen 80;
    server_name news.internal;

    location / {
        root /usr/share/nginx/html/news;
        index news.html;
    }
}
```

| Directive     | Meaning                                              |
| ------------- | ---------------------------------------------------- |
| `server`      | Defines a virtual server (website configuration).    |
| `listen 80`   | Accepts HTTP traffic on port 80.                     |
| `server_name` | Defines which hostname this server block handles.    |
| `location /`  | Handles requests to the root URL and matching paths. |
| `root`        | Defines the website's document directory.            |
| `index`       | Defines the default file to serve.                   |

**Important:** Both websites use the same IP address and port 80. NGINX identifies which website to serve using the HTTP `Host` header.

## 3. Step 2 – Configure website contents

Two separate directories are created:

```
/usr/share/nginx/html/
├── kplabs/
│   └── kplabs.html
└── news/
    └── news.html
```

When someone accesses:

- `http://kplabs.internal` → NGINX serves `kplabs.html`.
- `http://news.internal` → NGINX serves `news.html`.

## 4. Step 3 – Why modify `/etc/hosts`?

Add:

```
127.0.0.1 kplabs.internal
127.0.0.1 news.internal
```

Normally, DNS resolves a domain name into an IP address. For this local experiment, `/etc/hosts` acts as a simple local hostname-resolution mechanism.

When you execute:

```sh
curl kplabs.internal
```

1. Linux resolves `kplabs.internal` to `127.0.0.1`.
2. The request reaches NGINX on port 80.
3. The HTTP `Host` header contains `kplabs.internal`.
4. NGINX selects the matching server block.
5. NGINX serves `kplabs.html`.

Output:

```
This is Kplabs Website
```

Similarly:

```sh
curl news.internal
```

Output:

```
This is News Website
```

## 5. Step 4 – What is `default_server`?

This is the most important concept. Consider:

```sh
curl 127.0.0.1
```

The request reaches NGINX, but the HTTP `Host` header contains:

```
Host: 127.0.0.1
```

The existing server blocks only recognize `kplabs.internal` and `news.internal`, so there is no matching hostname. **Which website should NGINX serve?**

NGINX needs a fallback server block. That's where `default_server` comes in:

```nginx
server {
    listen 80 default_server;
    server_name kplabs.internal;

    location / {
        root /usr/share/nginx/html/kplabs;
        index kplabs.html;
    }
}
```

Now NGINX understands:

- If the hostname matches `kplabs.internal`, serve Kplabs.
- If the hostname matches `news.internal`, serve News.
- If no hostname matches, use the default server block (Kplabs).

**Important:**

- `default_server` is a parameter of the `listen` directive, not of `server_name`.
- Retain the News server block when adding `default_server` to the Kplabs block.
- If no `default_server` is specified, NGINX uses the **first** server block defined for that address and port as the default.

## 6. Final configuration – Complete example

`/etc/nginx/conf.d/websites.conf`:

```nginx
server {
    listen 80 default_server;
    server_name kplabs.internal;

    location / {
        root /usr/share/nginx/html/kplabs;
        index kplabs.html;
    }
}

server {
    listen 80;
    server_name news.internal;

    location / {
        root /usr/share/nginx/html/news;
        index news.html;
    }
}
```

Only one default server can be configured for a given address and port combination.

Validate and reload:

```sh
nginx -t

systemctl reload nginx
```

## 7. Final testing

| Command                 | Expected output                                              |
| ----------------------- | ------------------------------------------------------------ |
| `curl kplabs.internal`  | This is Kplabs Website                                       |
| `curl news.internal`    | This is News Website                                         |
| `curl 127.0.0.1`        | This is Kplabs Website                                       |
| `curl unknown.internal` | This is Kplabs Website (assuming it resolves to this server) |

You can also explicitly test the Host header:

```sh
curl -H "Host: news.internal" http://127.0.0.1
```

Expected output:

```
This is News Website
```

## 8. What should you remember for production?

| Concept                | Real-world application                                  |
| ---------------------- | ------------------------------------------------------- |
| Multiple server blocks | Hosting multiple websites on one NGINX server           |
| `server_name`          | Routing requests based on domain names                  |
| `root`                 | Identifying website files                               |
| `location`             | Routing requests based on URL paths                     |
| `default_server`       | Handling requests that don't match another server block |

### Connecting this with the Enterprise AI Data Assistant project

The same NGINX concepts apply when configuring an application:

```
                         USER / BROWSER
                               |
                               v
                         NGINX :80
                               |
                  +------------+------------+
                  |                         |
                  v                         v
            Angular Frontend          Node.js Backend
               :4200                      :3000
                  |                         |
                  v                         v
             Angular App                /api/*
```

Here, NGINX uses `location` rules to route requests to different application services rather than using separate website folders.

## Key takeaway

`server_name` decides **which website**, while `default_server` decides **which website to serve when no hostname matches**.
