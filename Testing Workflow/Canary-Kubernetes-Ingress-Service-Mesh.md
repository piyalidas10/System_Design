# Canary Deployment – Kubernetes / Ingress / Service Mesh

How **Kubernetes implements Canary deployment** for an enterprise banking application (Angular + Node.js + PostgreSQL).

The concept is similar to AWS ALB weighted routing, but instead of relying only on AWS target groups, we use Kubernetes resources and traffic-management tools to control which application version receives production requests.

The main idea:

**Run two versions of the application inside Kubernetes and gradually route a small percentage of production traffic to the new version.**

## 1. First, Understand the Kubernetes Architecture

Suppose your banking application currently runs Version 1.0. You want to release Version 2.0 with an improved money-transfer API.

Inside your Kubernetes cluster, you create two Deployments:

- Deployment A – Node.js v1.0 (Baseline).
- Deployment B – Node.js v2.0 (Canary).

Each Deployment manages its own Pods.

### Kubernetes Canary architecture

```mermaid
flowchart TD
    A[Banking customers<br/>https://banking.example.com] --> B[Ingress Controller<br/>Receives external HTTP/HTTPS traffic<br/>Traffic routing]
    B -->|95%| C[Service A<br/>Banking API v1.0]
    B -->|5%| D[Service B<br/>Banking API v2.0]
    C --> E[Deployment A - Baseline<br/>Pod A1 v1.0 · Pod A2 v1.0]
    D --> F[Deployment B - Canary<br/>Pod B1 v2.0 · Pod B2 v2.0]
    E --> G[(PostgreSQL Database<br/>Shared compatible database)]
    F --> G
```

What each Kubernetes resource does:

| Kubernetes resource | Responsibility                                          |
| ------------------- | ------------------------------------------------------- |
| Deployment A        | Manages v1.0 Pods                                       |
| Deployment B        | Manages v2.0 Pods                                       |
| Service A           | Provides stable access to v1.0 Pods                     |
| Service B           | Provides stable access to v2.0 Pods                     |
| Ingress Controller  | Routes incoming HTTP/HTTPS traffic                      |
| Service Mesh        | Can provide advanced traffic splitting between versions |

> **Important:** A Kubernetes Deployment creates and manages Pods. A Kubernetes Service provides a stable network endpoint for accessing selected Pods. Neither one automatically provides a 95% / 5% traffic split between versions.
>
> You need an appropriate traffic-routing mechanism for that.

## 2. Understand the Three Components

### A. Kubernetes Deployment – Where application versions run

A Deployment defines which application version should run and how many replicas should be maintained.

```yaml
# deployment-v1.yaml

apiVersion: apps/v1
kind: Deployment

metadata:
  name: banking-api-v1

spec:
  replicas: 3

  selector:
    matchLabels:
      app: banking-api
      version: v1

  template:
    metadata:
      labels:
        app: banking-api
        version: v1

    spec:
      containers:
        - name: banking-api
          image: banking-api:v1.0
          ports:
            - containerPort: 3000
```

This creates three Pods running Version 1.0.

Your second Deployment will run Version 2.0 with its own labels and image:

```yaml
image: banking-api:v2.0
```

Now both versions can run simultaneously.

### B. Kubernetes Service – Connects to the correct Pods

You create separate Services for the two versions. For example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: banking-api-v1

spec:
  selector:
    app: banking-api
    version: v1

  ports:
    - port: 80
      targetPort: 3000
```

The Service selects only Pods with:

```yaml
app: banking-api
version: v1
```

Similarly, Service B selects the v2 Pods. This means:

- Service A → v1 Pods.
- Service B → v2 Pods.

But remember: a Kubernetes Service does not natively distribute traffic using percentages between two Services. This is where Ingress or Service Mesh becomes important.
