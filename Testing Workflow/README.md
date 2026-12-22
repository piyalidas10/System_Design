# Testing & Deployment Workflow

This pipeline represents a progressive software deployment and testing workflow that moves code from initial development to live production through increasingly realistic environments.

<img src="./imgs/Enterprise Banking CI_CD Pipeline Infographic.png" />

Each stage isolates specific types of bugs before reaching end users.

```mermaid
flowchart LR
    dev --> ST --> AIT --> SIT --> Canary --> Prod
```

| Stage | Full Name | Primary Purpose | Who Owns It | Key Activities |
|-------|-----------|-----------------|-------------|----------------|
| dev | Development | Building features and initial code validation. | Developers | Writing code, running unit tests, and local debugging. |
| ST | System Testing | Validating the complete, standalone application against requirements. | QA Engineers | Functional testing, UI/UX checks, and verifying business logic in an isolated environment. |
| AIT | Application Integration Testing | Testing how different modules or microservices within the same app interact. | Developers / QA | API contract testing, database interactions, and internal service communication. |
| SIT | System Integration Testing | Testing how the entire system interacts with external apps and third-party services. | QA / Integration Teams | End-to-end data flow, third-party APIs (e.g., payment gateways), and hardware/network dependencies. |
| Canary | Canary Server | Gradual rollout to catch live environment issues with minimal blast radius. | DevOps / SRE | Routing a small percentage of live traffic (e.g., 1–5%) to the new version while monitoring error rates and latency. |
| Prod | Production | Full release to all end users. | DevOps / Support | Real-world usage, continuous monitoring, and alerting. |

## Key Takeaways on the Flow

- **Shift-Left Quality (dev to ST):** Focuses on catching logic and code-level bugs early while they are cheap to fix.
- **Integration Focus (AIT to SIT):** Shifts from testing the app in isolation to verifying how it talks to internal services first, and external ecosystems second.
- **Risk Mitigation (Canary to Prod):** Bridges the gap between testing and live traffic, ensuring infrastructure, scale, and real user behavior do not break the system before a 100% rollout.

## Enterprise Release & Deployment Pipeline (Banking Example)

`DEV → ST → AIT → SIT → Canary Server → PROD`

Each stage validates the application before it moves to the next environment.

### 1. Understanding Each Environment

1. **DEV – Development Environment** (Developers)
   Developers write code, implement features, fix bugs and perform initial unit testing.
   *Example:* An Angular developer implements a new banking customer search API integration.

2. **ST – System Testing** (QA Team)
   Test the complete application against functional and technical requirements.
   - Functional testing
   - API testing
   - UI testing
   - Regression testing

3. **AIT – Application Integration Testing** (Integration Team)
   Validate whether different applications and services communicate correctly.
   - Angular ↔ Node.js
   - Node.js ↔ Banking APIs
   - Banking API ↔ PostgreSQL
   - Authentication ↔ Application

4. **SIT – System Integration Testing** (Cross-system QA)
   Validate end-to-end integration across multiple enterprise systems.
   *Example:* A banking customer transaction involves:
   - Customer Management System
   - Account Management System
   - Payment Gateway
   - Core Banking System
   - Notification Service

5. **Canary Server – Controlled Production Release** (Limited production traffic)
   Deploy the new version to a small subset of production infrastructure, or route a small percentage of production traffic to it.

   Monitor:
   - Application errors
   - API response time
   - CPU and memory
   - Transaction failures
   - Business metrics

   If everything looks healthy, gradually increase traffic.

6. **PROD – Production Environment** (Real customers)
   Release the validated application to production. Real banking customers use it to check balances, transfer money and view transactions.

### 2. Complete Enterprise Deployment Flow

| Stage | Validation / Purpose |
|-------|----------------------|
| DEV | Code development & unit testing |
| ST | System testing |
| AIT | Application integration testing |
| SIT | End-to-end system integration |
| CANARY | Controlled rollout: limited production traffic & monitoring |
| PROD | Live: full production rollout |

### 3. Real-Life Banking Example

Feature: **Fund Transfer – Angular + Node.js + PostgreSQL**

| Environment | What happens |
|-------------|--------------|
| DEV | Developer implements fund transfer |
| ST | QA checks transfer functionality |
| AIT | Validate integration with account and payment APIs |
| SIT | Test complete transfer journey across banking systems |
| Canary | Release to a small production traffic segment |
| PROD | Release to all intended customers |

### 4. Where Do CI/CD Tools Fit?

A typical enterprise pipeline might use:

| Activity | Tools |
|----------|-------|
| Source code | Git / GitHub / Bitbucket |
| Build | Jenkins / GitHub Actions |
| Code quality | SonarQube |
| Security scanning | Veracode / Snyk |
| Containerization | Docker |
| Artifact storage | Nexus / JFrog |
| Deployment | Jenkins / Argo CD |
| Infrastructure | AWS / Kubernetes |
| Monitoring | Prometheus / Grafana / Splunk |

**Important distinction:** ST, AIT and SIT are testing stages, whereas Canary is a deployment strategy. The exact meaning and order of AIT and SIT can vary between organizations.

### 5. Build Once, Promote the Same Artifact

The same tested application artifact should ideally move through DEV, ST, AIT, SIT, Canary and PROD without being rebuilt at every stage.

For example: `banking-app:v1.5.0`

Build once → test repeatedly → promote the same artifact → deploy.

This improves release consistency and reduces environment-related deployment risks.


## Open Items

If you're setting up or documenting this pipeline, consider specifying:

- Your tech stack or CI/CD tools (e.g., Jenkins, GitHub Actions, Kubernetes)
- Whether you need entry/exit criteria for each gate
- Whether you also incorporate UAT (User Acceptance Testing) or Performance Testing
