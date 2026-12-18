# Kubernetes
Kubernetes is an open-source platform designed to automate the deployment, scaling, and management of containerized applications, eliminating the need for manual operational management. It solves the nightmare of manual scaling and monitoring by providing automated health checks, rapid auto-scaling, and built-in load balancing. You can find detailed, official documentation and tutorials on the Kubernetes website.

## Tutorials
1. Docker and Kubernetes Explained in 4 minutes : https://www.youtube.com/watch?v=nwDGURcwSNw
2. What is Kubernetes? : https://www.youtube.com/watch?v=a-nWPre5QYI&t=2s
3. Kubernetes Services : https://www.kerno.io/blog/kubernetes-services
4. Kubernetes Architecture: The Ultimate Guide : https://devtron.ai/blog/kubernetes-architecture-the-ultimate-guide/
5. kubernetes-architecture-explained : https://devopscube.com/kubernetes-architecture-explained/
6. Kubernetes Tutorials (Playlists) : https://www.youtube.com/playlist?list=PLiMWaCMwGJXnHmccp2xlBENZ1xr4FpjXF
7. 
Do You Really Need Kubernetes? (Docker Compose vs Kubernetes) : https://www.youtube.com/watch?v=sE2N0bieOq0
8. How Docker, Kubernetes, Redis, Kafka & Prometheus Fit Together in One Application : https://www.youtube.com/watch?v=h3St8AXYwCs

## Kubernetes Components
𝗜𝗳 𝘆𝗼𝘂 𝗰𝗮𝗻 𝗲𝘅𝗽𝗹𝗮𝗶𝗻 𝘁𝗵𝗲𝘀𝗲 𝟮𝟱 𝗞𝘂𝗯𝗲𝗿𝗻𝗲𝘁𝗲𝘀 𝗰𝗼𝗺𝗽𝗼𝗻𝗲𝗻𝘁𝘀 𝘄𝗶𝘁𝗵𝗼𝘂𝘁 𝗹𝗼𝗼𝗸𝗶𝗻𝗴 𝘁𝗵𝗲𝗺 𝘂𝗽, 𝘆𝗼𝘂'𝗿𝗲 𝗮𝗹𝗿𝗲𝗮𝗱𝘆 𝗮𝗵𝗲𝗮𝗱 𝗼𝗳 𝗺𝗼𝘀𝘁 𝗗𝗲𝘃𝗢𝗽𝘀 𝗲𝗻𝗴𝗶𝗻𝗲𝗲𝗿𝘀.

Many people can deploy a Pod.

Far fewer understand what happens behind the scenes after running:
```
𝗸𝘂𝗯𝗲𝗰𝘁𝗹 𝗮𝗽𝗽𝗹𝘆 -𝗳 𝗱𝗲𝗽𝗹𝗼𝘆𝗺𝗲𝗻𝘁.𝘆𝗮𝗺𝗹
```
That's why I created this Kubernetes Components Explained cheat sheet—a quick reference covering the building blocks you'll encounter in real-world clusters and technical interviews.

**𝗪𝗵𝗮𝘁'𝘀 𝗶𝗻𝘀𝗶𝗱𝗲?**

**📦 Workloads**
- Pod
- Deployment
- ReplicaSet
- StatefulSet
- DaemonSet
- Job
- CronJob

**🌐 Networking**
- Service
- ClusterIP
- NodePort
- LoadBalancer
- Ingress

**💾 Storage**
- Volume
- PersistentVolume (PV)
- PersistentVolumeClaim (PVC)

**⚙️ Configuration**
- ConfigMap
- Secret
- Namespace

**🏗️ Cluster Architecture**
- Node
- Cluster
- Kubelet
- Kube-Proxy
- API Server
- Controller Manager
- Scheduler

## Modern Kubernetes Architecture

In Kubernetes, NGINX is often replaced by an ingress controller or service proxy:
```
Internet
     │
     ▼
Cloudflare
     │
     ▼
Kubernetes Ingress
(NGINX / Envoy / Traefik)
     │
     ▼
Services
     │
     ▼
Pods
```

## How Kubernetes helps with container orchestration
Kubernetes orchestration allows you to build application services that span multiple containers, schedule containers across a cluster, scale those containers, and manage their health over time.

Kubernetes eliminates many of the manual processes involved in deploying and scaling containerized applications. You can cluster together groups of hosts, either physical or virtual machines, running Linux containers, and Kubernetes gives you the platform to easily and efficiently manage those clusters. 

More broadly, it helps you fully implement and rely on a container-based infrastructure in production environments. These clusters can span hosts across public, private, or hybrid clouds. For this reason, Kubernetes is an ideal platform for hosting cloud-native apps that require rapid scaling.

Kubernetes also assists with workload portability and load balancing by letting you move applications without redesigning them. 

**Main components of Kubernetes:**
- Cluster: A control plane and one or more compute machines, or nodes.
- Control plane: The collection of processes that control Kubernetes nodes. This is where all task assignments originate.
- Kubelet: This service runs on nodes and reads the container manifests and ensures the defined containers are started and running.
- Pod: A group of one or more containers deployed to a single node. All containers in a pod share an IP address, IPC, hostname, and other resources.

## Does Kubernetes use Docker ?
- Yes, Kubernetes can run Docker-built images — but modern Kubernetes does not normally use Docker Engine itself to run containers.
- No, Kubernetes no longer uses Docker as its internal container runtime, but it fully supports running Docker-built images.

✅ **Docker Engine** → runtime/tooling for building and running containers     
✅ **Docker image** → packaged application artifact     
✅ **containerd / CRI-O** → container runtimes commonly used by Kubernetes     
✅ **Kubernetes** → orchestrates containers across a cluster     

**The old model**

Historically:
```
Kubernetes
     ↓
Docker Engine
     ↓
Container
```
Kubernetes used a component called DockerShim to communicate with Docker Engine.

**The modern model**

Today, Kubernetes generally uses a CRI-compatible container runtime, such as containerd or CRI-O:
```
Kubernetes
     ↓
kubelet
     ↓
CRI
     ↓
containerd / CRI-O
     ↓
Container
```
So: Kubernetes doesn't need Docker Engine to run containers.

## 🚀 Understanding Kubernetes Architecture — Simplified!!!

<img src="imgs/kubernetes_architecture.gif" width="90%" />

If you're stepping into the world of DevOps, Cloud, or Container Orchestration, this visual guide (GIF) perfectly explains how Kubernetes works behind the scenes.

**🔍 What the GIF Shows:**  
 This animation breaks down the two major components of Kubernetes:

**🧠 1. Control Plane (The Brain of Kubernetes)**  

**The Control Plane manages the entire cluster and ensures everything runs smoothly. It includes:**
- ✔ API Server – The communication hub for all Kubernetes components.
- ✔ Etcd – A distributed key-value store that stores the cluster state.
- ✔ Scheduler – Decides which node should run a new Pod.
- ✔ Controller Manager – Handles node, replication, and endpoint management.
- ✔ Cloud Controller Manager – Connects Kubernetes with cloud provider APIs.

**🖥️ 2. Worker Nodes (Where Your Apps Run)**  

**Each worker node hosts your application Pods and contains:**
- ✔ Kubelet – Ensures containers are running as expected.
- ✔ Kube Proxy – Manages networking rules for service discovery.
- ✔ CRI (Container Runtime Interface) – Runs containerized applications (e.g., Docker, container ).

Pods are scheduled on these nodes by the Control Plane, and the nodes continuously communicate back with the API Server.

**💡 Why Kubernetes?**

**Kubernetes provides:**
- ⚡ Automated deployment
- ⚡ Self-healing applications
- ⚡ Scalability
- ⚡ Efficient resource usage
- ⚡ Declarative configuration

This GIF beautifully highlights how all these components interact to keep your applications running reliably and efficiently.


## **Kubernetes (K8s)** is a container orchestration platform. It manages containerized applications automatically across multiple servers (nodes).

### **What does Kubernetes do?**

1. **Container Orchestration** – Manages containers across multiple machines.
2. **Automated Deployment** – Deploys applications without manually starting containers.
3. **Scaling** – Increases or decreases application replicas based on demand.
4. **Load Balancing** – Distributes incoming traffic across application instances.
5. **Self-Healing** – Restarts failed containers and replaces unhealthy Pods.
6. **Auto Scheduling** – Decides which Worker Node should run a Pod.
7. **Service Discovery** – Allows applications to communicate with each other using service names.
8. **Rolling Updates** – Deploys new application versions without taking the entire application offline.
9. **Rollback** – Reverts to a previous working application version if deployment fails.
10. **Resource Management** – Controls CPU and memory usage through requests and limits.
11. **Configuration Management** – Manages application configurations using ConfigMaps.
12. **Secret Management** – Stores sensitive information using Secrets.
13. **Storage Management** – Manages persistent storage using PV, PVC and StorageClass.
14. **High Availability** – Helps keep applications running even when containers or nodes fail.
15. **Networking** – Enables communication between Pods, Services and external clients.

### **Real-world example**

Suppose you have a banking application:

**Banking Application**

Angular + Banking API + PostgreSQL

**Kubernetes Cluster**

**Worker Node 1**

Running

Angular Pod

API Pod

**Worker Node 2**

Running

API Pod

API Pod

**Worker Node 3**

Running

PostgreSQL Pod

Illustrative architecture, not a recommended production database deployment.

If one Banking API Pod crashes, Kubernetes can automatically create a replacement.

If 100 users suddenly become 10,000 users, Kubernetes can increase the number of API replicas (when autoscaling is configured).

### **In one sentence**

**Docker creates and runs containers; Kubernetes manages, scales, monitors and maintains containerized applications across a cluster of machines.**

## **Bottleneck** in Kubernetes means a component or resource that limits the overall performance of an application, even when other components have enough capacity.

### **Common Kubernetes bottlenecks**

1. **CPU Bottleneck** – Application needs more CPU than the available CPU resources.
2. **Memory Bottleneck** – Insufficient RAM causes containers to slow down or get OOMKilled.
3. **Disk I/O Bottleneck** – Slow disk read/write operations affect application performance.
4. **Network Bottleneck** – Network latency or limited bandwidth slows communication between Pods.
5. **Database Bottleneck** – Too many application requests overload the database.
6. **Node Bottleneck** – Worker Node doesn't have enough CPU or memory to schedule additional Pods.
7. **Pod Bottleneck** – Application has too few replicas to handle incoming requests.
8. **Load Balancer Bottleneck** – Traffic distribution or load-balancer capacity becomes a limitation.
9. **Storage Bottleneck** – Slow Persistent Volumes affect database and file operations.
10. **API Server Bottleneck** – Too many Kubernetes API requests affect cluster management operations.

### **Real-world banking application example**

**10,000 incoming requests**

**Angular + Banking API Pods**

Enough capacity

**PostgreSQL Database**

Bottleneck

Database can process only a limited number of queries concurrently.

Even if Kubernetes scales your Banking API from 3 Pods to 20 Pods, the database may still struggle to handle the increased traffic.

### **How to identify bottlenecks?**

| Tool                | Purpose                                 |
| ------------------- | --------------------------------------- |
| `kubectl top nodes` | Check Node CPU and memory               |
| `kubectl top pods`  | Check Pod CPU and memory                |
| Prometheus          | Collect performance metrics             |
| Grafana             | Visualize performance dashboards        |
| Kubernetes Events   | Identify scheduling and resource issues |

**Remember:** Scaling Kubernetes Pods does not automatically solve every bottleneck. You must identify which component is limiting the application first.


## Sidecar Container in Kubernetes

A Kubernetes sidecar container is a secondary container that runs alongside your main application container within the same Pod. It extends or enhances the primary application's functionality—such as handling logging, monitoring, networking, or security—without requiring you to modify the main application's code.

### How It Works

Because the main container and the sidecar live inside the same Pod, they share core resources:
- **Shared Network.** Both containers share the same IP address and port space, allowing them to communicate directly over `localhost`.
- **Shared Storage.** They can mount the same Kubernetes volumes (such as `emptyDir`) to read and write shared files.
- **Independent Lifecycles (Native Sidecars).** Since Kubernetes v1.29 (and stable since v1.33), native sidecar containers are defined inside `spec.initContainers` with `restartPolicy: Always`. They start before the main app container, run concurrently throughout the Pod's life, restart independently if they crash, and do not block the Pod from terminating cleanly (which is especially useful for batch Jobs).

### Common Use Cases

- **Logging and Monitoring.** Forwarding logs written to a local file by a legacy app to a central aggregator (e.g., Fluent Bit).
- **Service Mesh Proxies.** Intercepting incoming and outgoing network traffic to handle mTLS encryption, routing, and retries (e.g., Istio Envoy proxies).
- **Configuration & Secret Syncing.** Fetching secrets or dynamic configs from external vaults and writing them to a shared volume for the main app to read.

### Example Configuration (Native Sidecar)

Full specification: [Sidecar Containers | Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  initContainers:
    - name: log-shipper-sidecar
      image: busybox:1.36
      restartPolicy: Always # Makes this init container a native sidecar
      command: ['sh', '-c', 'tail -F /var/log/app/output.log']
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/app
  containers:
    - name: main-app
      image: busybox:1.36
      command: ['sh', '-c', 'while true; do date >> /var/log/app/output.log; sleep 5; done']
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/app
  volumes:
    - name: shared-logs
      emptyDir: {}
```

## How many containers can a Pod hold?

Kubernetes does not enforce a hard limit on the number of containers inside a single Pod. Technically, you can run dozens of containers in one Pod, though in practice, the count is constrained by node resources, cluster-wide scalability limits, and architectural best practices.

### Practical & Cluster-Wide Constraints

While a single Pod has no fixed container cap, you will eventually hit these boundaries:
- **Node Resources (CPU & Memory).** Every container in a Pod runs on the exact same worker node. The combined resource requests of all containers in the Pod cannot exceed what a single node has available.
- **Cluster-Wide Container Limit.** According to the official Kubernetes large cluster guidelines, a cluster is designed to support a maximum of 300,000 total containers (and 150,000 total Pods across 5,000 nodes).
- **etcd Object Size.** Because a Pod's entire manifest is stored as a single object in etcd, adding hundreds of containers with large configurations can eventually hit the default 1.5 MB etcd request size limit.

### Best Practices: How Many Should You Run?

- **1 Container (Standard).** Most Pods run just a single container. This allows you to scale and restart services independently.
- **2 to 4 Containers (Multi-Container Pattern).** Additional containers are typically reserved for tightly coupled helper processes—such as a main app paired with a logging sidecar, a service mesh proxy, and an init container.
- **Avoid Overloading.** If two services do not strictly need to share `localhost` networking or local storage volumes, put them in separate Pods so Kubernetes can schedule and scale them independently.
