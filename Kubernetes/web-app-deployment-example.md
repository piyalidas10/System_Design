# Production-Style Deployment: Init + Native Sidecar + Main App

A production-style, long-running Deployment YAML combining an **Init Container** (to set up permissions and seed content), a **Native Sidecar Container** (Fluent Bit shipping logs), and a **Main Application Container** (Nginx web server).

See [container-types-in-a-pod.md](container-types-in-a-pod.md) for the concepts and [multi-container-pod-example.md](multi-container-pod-example.md) for the simpler standalone Pod version.

## Production Deployment Manifest (`web-app-deployment.yaml`)

Unlike a batch Job or standalone Pod, a Deployment runs indefinitely and manages rolling updates, replica counts, resource limits, and health checks.

```yaml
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
      # ------------------------------------------------------------------
      # PHASE 1: INIT & NATIVE SIDECAR CONTAINERS
      # ------------------------------------------------------------------
      initContainers:
        # 1. STANDARD INIT CONTAINER
        # Prepares the shared HTML directory before Nginx starts, then exits.
        - name: init-content
          image: busybox:1.36
          command:
            - sh
            - -c
            - |
              echo "<h1>Hello from Kubernetes Multi-Container Deployment!</h1>" > /usr/share/nginx/html/index.html
              mkdir -p /var/log/nginx
              touch /var/log/nginx/access.log /var/log/nginx/error.log
          volumeMounts:
            - name: web-content
              mountPath: /usr/share/nginx/html
            - name: nginx-logs
              mountPath: /var/log/nginx

        # 2. NATIVE SIDECAR CONTAINER (Log Shipper)
        # Starts before Nginx and stays alive for the Pod's entire lifetime.
        # Note: Resources here are summed with the main container for scheduling.
        - name: fluent-bit-sidecar
          image: fluent/fluent-bit:3.1
          restartPolicy: Always
          args:
            - -H                # Enable Fluent Bit's built-in HTTP server (port 2020) used by the probe below
            - -i
            - tail
            - -p
            - path=/var/log/nginx/access.log
            - -o
            - stdout
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "100m"
              memory: "128Mi"
          startupProbe:
            httpGet:
              path: /api/v1/metrics
              port: 2020
            initialDelaySeconds: 2
            periodSeconds: 2
          volumeMounts:
            - name: nginx-logs
              mountPath: /var/log/nginx
              readOnly: true  # Security best practice: sidecar only needs read access

      # ------------------------------------------------------------------
      # PHASE 2: MAIN APPLICATION CONTAINER
      # ------------------------------------------------------------------
      containers:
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
          # Ensures Nginx is ready to serve traffic before receiving Service requests
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
          # Graceful shutdown: gives existing connections time to finish before exit
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 5 && /usr/sbin/nginx -s quit"]
          volumeMounts:
            - name: web-content
              mountPath: /usr/share/nginx/html
            - name: nginx-logs
              mountPath: /var/log/nginx

      # ------------------------------------------------------------------
      # SHARED VOLUMES
      # ------------------------------------------------------------------
      volumes:
        - name: web-content
          emptyDir: {}
        - name: nginx-logs
          emptyDir: {}
```

> **Note on the Fluent Bit startup probe:** Fluent Bit's HTTP server is off by default, so a probe on port 2020 would fail and the Pod would never start. The pasted source also probed `/api/v1/health`, which only responds when `Health_Check On` is set in a Fluent Bit config file (not available with CLI args alone). This version adds the `-H` flag and probes `/api/v1/metrics` instead. I haven't tested it against a cluster.

## Key Differences in a Long-Running Deployment

- **Reverse Termination Order:** When Kubernetes scales down or updates the Deployment, it terminates `nginx-main` first (running its `preStop` hook). Because `fluent-bit-sidecar` stays alive until `nginx-main` completely shuts down, zero final log lines are lost during Pod termination.
- **Independent Restarts:** If `fluent-bit-sidecar` crashes due to a memory spike, Kubernetes restarts only the sidecar without interrupting active user traffic on `nginx-main`.
- **Resource Budgeting:** Because `fluent-bit-sidecar` and `nginx-main` run simultaneously, Kubernetes calculates the Pod's total resource request as the sum of both (**150m CPU and 192Mi memory** per replica).
- **Read-Only Mounts:** The sidecar mounts `/var/log/nginx` with `readOnly: true` so it can read logs without risking accidental modification or deletion of the main app's files.

## Quick Test Commands

Once applied (`kubectl apply -f web-app-deployment.yaml`):

1. **Generate traffic:** `kubectl port-forward deployment/web-app-deployment 8080:80` and visit `http://localhost:8080`.
2. **Verify sidecar log shipping:** `kubectl logs -l app=web-app -c fluent-bit-sidecar` to see Fluent Bit capturing your HTTP requests in real time.
