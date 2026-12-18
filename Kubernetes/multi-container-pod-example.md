# Multi-Container Pod Example: Init + Sidecar + Main App + Ephemeral

A complete, runnable YAML manifest showing how a **Standard Init Container**, a **Native Sidecar Container**, and a **Main Application Container** work together inside a single Pod, followed by the command to inject the 4th type (**Ephemeral Container**) while the Pod is running.

See [container-types-in-a-pod.md](container-types-in-a-pod.md) for the concepts behind each type.

## 1. Declarative Pod Manifest (Init + Sidecar + Main App)

Save this file as `multi-container-pod.yaml` and apply it with `kubectl apply -f multi-container-pod.yaml` (requires Kubernetes v1.29+ for native sidecar support):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle-demo-pod
  labels:
    app: demo
spec:
  restartPolicy: Never   # Lets the Pod reach Completed once main-app exits (default Always would restart it)
  # ------------------------------------------------------------------
  # PHASE 1: INIT & SIDECAR CONTAINERS (Executed in order)
  # ------------------------------------------------------------------
  initContainers:
    # 1. STANDARD INIT CONTAINER
    # Runs first, prepares the environment, and MUST exit (code 0) before moving on.
    - name: setup-init
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "[Init] Initializing config and log files..." > /shared/app.log
          sleep 2
          echo "[Init] Setup complete!" >> /shared/app.log
      volumeMounts:
        - name: shared-data
          mountPath: /shared

    # 2. NATIVE SIDECAR CONTAINER
    # Starts after 'setup-init' finishes, stays running alongside the main app,
    # and automatically shuts down when the main app finishes.
    - name: log-shipper-sidecar
      image: busybox:1.36
      restartPolicy: Always  # <--- This flag turns an initContainer into a Sidecar
      command:
        - sh
        - -c
        - |
          echo "[Sidecar] Watching logs..."
          tail -n +1 -F /shared/app.log
      startupProbe:
        exec:
          command: ["test", "-f", "/shared/app.log"]
        initialDelaySeconds: 1
        periodSeconds: 2
      volumeMounts:
        - name: shared-data
          mountPath: /shared

  # ------------------------------------------------------------------
  # PHASE 2: MAIN APPLICATION CONTAINERS
  # Starts ONLY after 'setup-init' exits AND 'log-shipper-sidecar' passes its startupProbe.
  # ------------------------------------------------------------------
  containers:
    # 3. MAIN APPLICATION CONTAINER
    - name: main-app
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "[Main App] Application started." >> /shared/app.log
          for i in 1 2 3 4 5; do
            echo "[Main App] Processing request #$i at $(date)" >> /shared/app.log
            sleep 3
          done
          echo "[Main App] Work complete. Exiting..." >> /shared/app.log
      volumeMounts:
        - name: shared-data
          mountPath: /shared

  # Shared volume accessible by Init, Sidecar, and Main containers
  volumes:
    - name: shared-data
      emptyDir: {}
```

## 2. Adding the 4th Type: Ephemeral Container (Live Debugging)

Because Ephemeral Containers cannot be defined in the static YAML above, you inject one into the running Pod using `kubectl debug`:

```bash
kubectl debug -it lifecycle-demo-pod \
  --image=alpine:latest \
  --target=main-app
```

- `--target=main-app`: Targets the process namespace of `main-app`, so the ephemeral container can inspect its running processes (requires container runtime support).
- Once you type `exit` inside that shell, the ephemeral container stops and is never restarted.

> The pasted source also used `--share-processes`; that flag is only valid together with `--copy-to` (debugging a copy of the Pod), so it is omitted here.

## How to Observe the Execution Order

If you run this manifest, you can watch the exact lifecycle in action:

1. **Check startup order:** Run `kubectl describe pod lifecycle-demo-pod` and look at the Events section at the bottom — you will see `setup-init` finish first, followed by `log-shipper-sidecar` starting, and finally `main-app` starting.
2. **Read the sidecar output:** Run `kubectl logs lifecycle-demo-pod -c log-shipper-sidecar` to see the sidecar streaming logs written by both the init container and the main app.
3. **Watch clean termination:** After ~15 seconds, `main-app` finishes its 5 loops and exits. Kubernetes terminates `log-shipper-sidecar` and marks the entire Pod as `Completed`.
