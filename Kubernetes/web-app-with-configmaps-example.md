# Multi-Container Deployment with ConfigMaps (Nginx + Fluent Bit Sidecar)

Using ConfigMaps lets you separate your configuration files (`nginx.conf` and `fluent-bit.conf`) from your container images and Deployment YAML. When you update a ConfigMap, you can change how your main app and sidecar behave without rebuilding images or hardcoding CLI arguments.

This file extends [web-app-deployment-example.md](web-app-deployment-example.md) by moving the Nginx and Fluent Bit configuration into two ConfigMaps. See also [container-types-in-a-pod.md](container-types-in-a-pod.md) for the container-type concepts.

## 1. Complete Manifest (`web-app-with-configmaps.yaml`)

Two ConfigMaps plus the multi-container Deployment that mounts both:

```yaml
# ==============================================================================
# 1. CONFIGMAP FOR NGINX (Main App)
# ==============================================================================
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  nginx.conf: |
    events {}
    http {
      # Custom JSON log format so Fluent Bit can parse fields easily
      log_format json_combined escape=json
        '{'
          '"time_local":"$time_local",'
          '"remote_addr":"$remote_addr",'
          '"request":"$request",'
          '"status": "$status",'
          '"body_bytes_sent":"$body_bytes_sent"'
        '}';

      server {
        listen 80;
        access_log /var/log/nginx/access.log json_combined;
        error_log /var/log/nginx/error.log warn;

        location / {
          root /usr/share/nginx/html;
          index index.html;
        }
      }
    }
---
# ==============================================================================
# 2. CONFIGMAP FOR FLUENT BIT (Sidecar Container)
# ==============================================================================
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         1
        Log_Level     info
        HTTP_Server   On
        HTTP_Listen   0.0.0.0
        HTTP_Port     2020
        Health_Check  On

    [INPUT]
        Name          tail
        Path          /var/log/nginx/access.log
        Tag           nginx.access

    [OUTPUT]
        Name          stdout
        Match         *
---
# ==============================================================================
# 3. MULTI-CONTAINER DEPLOYMENT MOUNTING BOTH CONFIGMAPS
# ==============================================================================
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app-deployment
  labels:
    app: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      initContainers:
        # 1. STANDARD INIT CONTAINER
        - name: init-content
          image: busybox:1.36
          command:
            - sh
            - -c
            - |
              echo "<h1>Hello from ConfigMap-driven Nginx!</h1>" > /usr/share/nginx/html/index.html
              mkdir -p /var/log/nginx
              touch /var/log/nginx/access.log /var/log/nginx/error.log
          volumeMounts:
            - name: web-content
              mountPath: /usr/share/nginx/html
            - name: nginx-logs
              mountPath: /var/log/nginx

        # 2. NATIVE SIDECAR CONTAINER (Configured via ConfigMap)
        - name: fluent-bit-sidecar
          image: fluent/fluent-bit:3.1
          restartPolicy: Always
          # Point Fluent Bit directly to the mounted ConfigMap file
          args: ["-c", "/fluent-bit/etc/fluent-bit.conf"]
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "100m"
              memory: "128Mi"
          startupProbe:
            httpGet:
              path: /api/v1/health
              port: 2020
            initialDelaySeconds: 2
            periodSeconds: 2
          volumeMounts:
            - name: nginx-logs
              mountPath: /var/log/nginx
              readOnly: true
            # Mount the Fluent Bit ConfigMap
            - name: fluent-bit-config-vol
              mountPath: /fluent-bit/etc/

      containers:
        # 3. MAIN APPLICATION CONTAINER (Configured via ConfigMap)
        - name: nginx-main
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 5 && /usr/sbin/nginx -s quit"]
          volumeMounts:
            - name: web-content
              mountPath: /usr/share/nginx/html
            - name: nginx-logs
              mountPath: /var/log/nginx
            # Mount only the specific nginx.conf file using subPath
            - name: nginx-config-vol
              mountPath: /etc/nginx/nginx.conf
              subPath: nginx.conf

      volumes:
        - name: web-content
          emptyDir: {}
        - name: nginx-logs
          emptyDir: {}
        # ConfigMap Volume Definitions
        - name: nginx-config-vol
          configMap:
            name: nginx-config
        - name: fluent-bit-config-vol
          configMap:
            name: fluent-bit-config
```

> **Note on `Health_Check On`:** The pasted source probed `/api/v1/health` but did not set `Health_Check On` in the Fluent Bit `[SERVICE]` block. That endpoint is only served when `Health_Check` is enabled, so the startup probe would fail and the Pod would not start. I added the line to the ConfigMap. I haven't tested this against a cluster.

## Important ConfigMap Gotchas to Know

- **Directory Mount vs. `subPath`:**
  - In `fluent-bit-sidecar`, mounting `/fluent-bit/etc/` without `subPath` replaces the entire directory with the ConfigMap's contents. Kubernetes automatically updates mounted ConfigMap files (~60 seconds) when you edit the ConfigMap. Note that the process still has to pick up the changed file; Fluent Bit does not reload its config automatically unless hot reload is enabled.
  - In `nginx-main`, we used `subPath: nginx.conf` so we only overwrite that single file without wiping out `/etc/nginx/mime.types` and other default files. **Caveat:** files mounted with `subPath` do **not** auto-update when the ConfigMap changes; you must restart the Pods (`kubectl rollout restart deployment/web-app-deployment`) to pick up changes.
- **ConfigMap Size Limit:** A single ConfigMap cannot exceed 1 MiB. Keep large static assets or binaries out of ConfigMaps.
