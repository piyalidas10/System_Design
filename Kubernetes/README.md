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