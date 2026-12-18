# Mapping the Docker Compose Architecture to Kubernetes

The local Ollama + Angular + Node.js + PostgreSQL Docker Compose architecture is already a multi-container application, but it does not necessarily use all four Kubernetes container types.

**The important distinction is that Docker containers and Kubernetes container types are two different concepts.**

The Docker Compose setup defines separate containers for separate application services. Kubernetes introduces additional lifecycle concepts inside each Pod.

This document maps the existing Text-to-SQL architecture to Kubernetes. For the four container types themselves, see [`Kubernetes_Pod_Container_Types.md`](Kubernetes_Pod_Container_Types.md).

---

## 1. Existing Local Docker Compose Architecture

Based on the Text-to-SQL project:

```mermaid
flowchart TD
    subgraph DC["Local Docker Compose Environment"]
        N["NGINX<br/>Reverse proxy - port 80"]
        A["Angular Frontend<br/>Port 4200"]
        B["Node.js Backend<br/>Port 3000"]
        P[("PostgreSQL<br/>Port 5432")]
        O["Ollama<br/>Port 11434"]
        I["Ollama Model Initialization<br/>Pulls the Phi-3 model into Ollama's<br/>persistent model storage"]
        N --> A
        N --> B
        B --> P
        B --> O
        I -.-> O
    end
```

These are six separate containers/services in the Compose architecture.

But notice something:

- NGINX is a separate service.
- Angular is a separate service.
- Node.js is a separate service.
- PostgreSQL is a separate service.
- Ollama is a separate service.
- Model initialization is a separate task.

They are not six containers inside one Pod.

---

## 2. How Would Kubernetes Represent This Architecture?

Kubernetes generally uses separate Pods for independently deployable services.

Here is one possible mapping:

```mermaid
flowchart TD
    subgraph K["Kubernetes Cluster"]
        P1["Pod 1 - NGINX<br/>NGINX container"]
        P2["Pod 2 - Angular<br/>Angular container"]
        P3["Pod 3 - Node.js<br/>Node.js container"]
        P4["Pod 4 - PostgreSQL<br/>PostgreSQL container"]
        P5["Pod 5 - Ollama<br/>Ollama container"]
        P6["Pod 6 - Model Initialization Job<br/>Ollama model-pull container<br/>Completes and exits"]
        PVC1[("PersistentVolumeClaim<br/>database storage")]
        PVC2[("PersistentVolumeClaim<br/>model storage")]
        P4 --- PVC1
        P5 --- PVC2
        P6 --- PVC2
    end
```

This is a conceptual mapping, not a requirement that every service must have exactly one Pod.

For example, Angular and NGINX could be combined in one Pod if they genuinely need to share a lifecycle. However, keeping them independently deployable is often preferable.

---

## 3. Where Do the Four Kubernetes Container Types Fit?

Now let's connect the actual project to the four container types.

| Kubernetes container type | Example in this project                                  | Required?                 |
| ------------------------- | -------------------------------------------------------- | ------------------------- |
| Main application          | NGINX, Angular, Node.js, PostgreSQL, Ollama              | Yes, for each workload    |
| Standard init             | Wait for PostgreSQL or prepare application configuration | Optional                  |
| Native sidecar            | Fluent Bit for logs, Envoy proxy                         | Optional                  |
| Ephemeral                 | Temporary debugging container for Node.js or Ollama Pod  | Only when troubleshooting |

### What About Ollama Model Initialization?

This is particularly interesting.

The existing Compose setup has a model initialization container that pulls Phi-3.

```yaml
ollama-init:
  image: ollama/ollama
  command: >
    sh -c "ollama pull phi3"
  depends_on:
    - ollama
```

In Kubernetes, this is usually better represented as a **Kubernetes Job**, not necessarily an init container.

Why? Because pulling a model is a separate task that:

1. Starts Ollama model initialization.
2. Downloads Phi-3.
3. Saves it into persistent model storage.
4. Exits successfully.

A Kubernetes Job is designed for tasks that run to completion.

The Ollama server can then run independently using the same persistent model storage.

**Implementation note:** Ensure the Job and the Ollama Pod use the same storage and coordinate startup, so the server doesn't attempt to use the model before initialization finishes.

---

## 4. When Would You Actually Need a Sidecar in This Project?

Suppose the Node.js backend runs in its own Pod.

**Initially:**

```mermaid
flowchart TD
    subgraph POD["Node.js Pod"]
        B["Node.js Backend<br/>Handles SQL generation,<br/>validation and execution"]
    end
```

Later, you want centralized logging. You could introduce Fluent Bit:

```mermaid
flowchart LR
    subgraph POD["Node.js Pod"]
        B["Node.js<br/>Application logs"]
        V[("Shared log volume or another<br/>suitable log collection mechanism")]
        F["Fluent Bit<br/>Log collection"]
        B --> V --> F
    end
```

Now the Node.js Pod contains two containers:

- Main application container.
- Native sidecar container.

That's where the sidecar pattern becomes useful.

---

## 5. Recommendation for the Local Kubernetes Learning Project

Don't introduce all four container types just to demonstrate them.

Start by migrating the existing Docker Compose services into Kubernetes workloads.

| Service                     | Kubernetes resource         |
| --------------------------- | --------------------------- |
| NGINX                       | Deployment + Service        |
| Angular                     | Deployment + Service        |
| Node.js                     | Deployment + Service        |
| PostgreSQL                  | StatefulSet + Service + PVC |
| Ollama                      | Deployment + Service + PVC  |
| Ollama model initialization | Job                         |
| Database readiness check    | Optional Init Container     |
| Fluent Bit                  | Optional Sidecar            |
| Debugging Node.js           | Ephemeral Container         |

### Recommended learning approach

**Keep the original architecture first.** Then progressively introduce init containers, native sidecars and ephemeral containers.

This helps you understand Kubernetes by translating something you already built rather than learning unrelated examples.

---

## Next Step

Convert the existing [`docker-compose.yml`](../docker-compose.yml) into a complete Kubernetes architecture, including Deployments, a StatefulSet, Services, PVCs, a Job and an optional sidecar.
