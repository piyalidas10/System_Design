# Jenkins CI/CD Pipeline: DEV → ST → AIT → SIT → Canary → PROD

A real-life banking example using an Angular + Node.js + PostgreSQL architecture.

Your development team has built a new feature:

**Fund Transfer – transfer money between two bank accounts.**

Your organization uses Jenkins to automate building, testing, security scanning and deploying this application across different environments.

The main idea:

**A developer pushes code once. Jenkins automates the journey of that code through multiple environments, with quality gates and approvals before production.**

## 1. High-Level Enterprise CI/CD Architecture

```mermaid
flowchart TD
    A[Developer<br/>Angular / Node.js code changes] --> B[Git Repository<br/>GitHub / Bitbucket · Pull Request · Merge]
    B -->|Webhook| C[Jenkins CI/CD Server<br/>Build → Unit Test → SonarQube → Security Scan → Docker Image]
    C --> D[Artifact Repository<br/>Nexus / JFrog / Container Registry<br/>banking-app:v1.5.0]
    D --> E[ST<br/>Automated system testing]
    E --> F[AIT<br/>Application integration testing]
    F --> G[SIT<br/>End-to-end testing]
    G --> H[CANARY<br/>Small percentage of production traffic]
    H --> I[PROD<br/>Full production rollout]
```

One important distinction: Jenkins orchestrates these steps, but it doesn't necessarily execute every test itself. It invokes testing tools and deployment mechanisms.

## 2. Step-by-Step: What Happens Inside Jenkins?

### Step 1: Developer pushes code to Git

As an Angular developer you implement:

```ts
transferMoney() {
  this.http.post('/api/transfers', {
    fromAccount: '10001',
    toAccount: '10002',
    amount: 5000
  }).subscribe();
}
```

You push your changes:

```bash
git add .
git commit -m "Implement fund transfer"
git push origin feature/fund-transfer
```

The team creates a Pull Request. After code review and merging into the development branch, Git sends a webhook notification to Jenkins.

### Step 2: Jenkins starts the CI pipeline

Jenkins checks out the source code and performs:

1. Install dependencies.
2. Compile Angular.
3. Build the Node.js application.
4. Execute unit tests.
5. Run SonarQube code quality analysis.
6. Run security scanning.

For example:

```bash
npm ci
npm run build
npm test
```

If a critical quality gate fails, Jenkins stops the pipeline.

### Step 3: Docker image creation

Once the CI checks pass, Jenkins creates a Docker image:

```bash
docker build -t banking-app:v1.5.0 .
```

Then pushes it to the organization's container registry:

```bash
docker push registry.example.com/banking-app:v1.5.0
```

This image becomes the release artifact.

> **Important:** The same image is promoted across environments. Environment-specific configuration, secrets and endpoints are supplied separately.

## 3. How Jenkins Deploys the Same Artifact Across Environments

After image creation, Jenkins promotes the image through the environments. Assume the image is:

```
registry.example.com/banking-app:v1.5.0
```

| Stage  | Jenkins action                        | Validation                      |
| ------ | ------------------------------------- | ------------------------------- |
| DEV    | Deploy image to DEV                   | Developer smoke tests           |
| ST     | Deploy to ST                          | Functional and regression tests |
| AIT    | Deploy to AIT                         | API and application integration |
| SIT    | Deploy to SIT                         | End-to-end banking workflows    |
| Canary | Deploy to limited production capacity | Real traffic monitoring         |
| PROD   | Expand rollout                        | Full production availability    |

### What actually happens at each deployment?

**A. DEV environment**

Jenkins deploys the image to the development environment, for example:

```bash
docker compose pull
docker compose up -d
```

Developers verify the new feature.

**B. ST environment**

Jenkins deploys the same image to ST. QA tests:

- Does the transfer button work?
- Does the API return the correct response?
- Are invalid account numbers rejected?
- Does the application display appropriate error messages?

**C. AIT environment**

Jenkins deploys to AIT, where integrated applications are tested.

```
Angular
   |
Node.js Banking API
   |
   +---- Customer Service
   |
   +---- Account Service
   |
   +---- Payment Service
   |
   +---- PostgreSQL
```

The test verifies that all required applications communicate correctly.

**D. SIT environment**

The focus is the complete business journey.

```
Customer Login
      |
Account Selection
      |
Enter Transfer Amount
      |
Validate Available Balance
      |
Execute Transfer
      |
Update Account Records
      |
Generate Transaction Reference
      |
Display Success
```

The QA team checks whether the entire banking workflow behaves correctly across integrated systems.

**E. Canary deployment**

Suppose your production application has 10 application instances. You deploy the new version to one canary instance first.

| Instance | Version | Role   |
| -------- | ------- | ------ |
| 1        | v1.5.0  | Canary |
| 2–10     | v1.4.0  | Stable |

*Illustrative deployment: 1 new instance and 9 existing instances. Traffic is routed separately by the load balancer.*

The load balancer initially routes a small percentage of traffic to the new version:

| Application version | Traffic |
| ------------------- | ------- |
| v1.4.0              | 95%     |
| v1.5.0              | 5%      |

Monitor:

- HTTP 5xx errors
- API latency
- CPU and memory
- Failed fund transfers
- Database errors

If the new version is healthy, gradually increase traffic:

```
5% → 10% → 25% → 50% → 100%
```

If problems occur, route traffic back to v1.4.0.

> **Important:** Canary deployment is not simply deploying to a separate test environment. It is a controlled release using production infrastructure and carefully managed production traffic.

**F. PROD deployment**

After successful canary validation and required approval, Jenkins completes the rollout:

```
v1.4.0 → v1.5.0
```

All intended production instances now run the new version.

## 4. Jenkins Pipeline Code – Jenkinsfile

A simplified enterprise-style Declarative Pipeline:

```groovy
pipeline {
    agent any

    environment {
        IMAGE = "registry.example.com/banking-app"
        VERSION = "1.5.0"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Unit Testing') {
            steps {
                sh 'npm test'
            }
        }

        stage('Code Quality') {
            steps {
                echo 'Run SonarQube analysis'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Run Veracode / container security scan'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                  docker build \
                    -t ${IMAGE}:${VERSION} .
                """
            }
        }

        stage('Push Artifact') {
            steps {
                echo 'Push image to container registry'
            }
        }

        stage('Deploy DEV') {
            steps {
                echo 'Deploy image to DEV'
            }
        }

        stage('Deploy ST') {
            steps {
                echo 'Deploy image to ST'
            }
        }

        stage('Deploy AIT') {
            steps {
                echo 'Deploy image to AIT'
            }
        }

        stage('Deploy SIT') {
            steps {
                echo 'Deploy image to SIT'
            }
        }

        stage('Canary Deployment') {
            steps {
                echo 'Deploy canary and monitor metrics'
            }
        }

        stage('Production Approval') {
            steps {
                input message: 'Approve production rollout?'
            }
        }

        stage('Production Deployment') {
            steps {
                echo 'Complete production rollout'
            }
        }
    }
}
```

This is an illustrative pipeline, not a ready-to-run production Jenkinsfile. The deployment, test execution, registry authentication, security gates and canary traffic-shifting logic must be implemented using your organization's actual infrastructure and tools.

## 5. What If Testing Fails in Any Environment?

This is where CI/CD quality gates become important.

Imagine the new fund transfer feature passes ST but fails AIT because the Payment Service integration is returning errors.

| Stage  | Result                                                                                          |
| ------ | ----------------------------------------------------------------------------------------------- |
| DEV    | Passed                                                                                          |
| ST     | Passed                                                                                          |
| AIT    | **Failed** – Payment Service integration test failed. Pipeline stopped; Canary and PROD blocked |
| SIT    | Not started                                                                                     |
| Canary | Not started                                                                                     |
| PROD   | Not started                                                                                     |

The developer fixes the issue, pushes the corrected code and the pipeline runs again.

## 6. Who Is Responsible for Each Stage?

| Team / Role         | Main responsibility                      |
| ------------------- | ---------------------------------------- |
| Developer           | Code development and unit testing        |
| DevOps Engineer     | Jenkins, CI/CD and deployment automation |
| QA Engineer         | Functional and regression testing        |
| Integration Team    | AIT and service integration              |
| System Testing Team | SIT and end-to-end validation            |
| SRE / Operations    | Canary monitoring and production health  |
| Release Manager     | Release coordination and approvals       |

In some organizations, these responsibilities overlap.

## 7. Where Does AWS Fit into This Architecture?

Suppose your banking application runs on AWS. A possible deployment architecture:

```mermaid
flowchart TD
    A[Developer → GitHub / Bitbucket] --> B[Jenkins CI/CD<br/>Build · Test · Scan · Deploy]
    B --> C[Amazon ECR<br/>Stores Docker images]
    C --> D[AWS deployment environments<br/>DEV → ST → AIT → SIT → CANARY → PROD]
    D --> E[AWS ALB + Application<br/>Angular · Node.js · PostgreSQL RDS]
```

Typical AWS services:

- **ECR:** Docker image repository.
- **ECS / EKS:** Runs application containers.
- **RDS:** Managed PostgreSQL database.
- **ALB:** Distributes application traffic.
- **CloudWatch:** Monitoring and logs.
- **Secrets Manager:** Secure credentials.
- **IAM:** Deployment permissions.

Jenkins can deploy to ECS or EKS using appropriate deployment scripts and AWS permissions.

## 8. Five Important Concepts to Remember

| Concept      | Meaning                                               |
| ------------ | ----------------------------------------------------- |
| CI           | Automatically build and test code changes             |
| CD           | Automate delivery or deployment of validated software |
| Pipeline     | Sequence of automated stages                          |
| Quality Gate | Condition that must pass before proceeding            |
| Rollback     | Return to a previous healthy application version      |

Also remember:

- **Blue-Green:** Maintain two production environments and switch traffic between them.
- **Canary:** Gradually expose a new version to a small percentage of production traffic.
- **Rolling Deployment:** Replace old application instances gradually with new ones.

## 9. Test Your Understanding

**Jenkins CI/CD knowledge check (answers marked ✅)**

**1. A developer pushes Angular code to GitHub. What triggers Jenkins?**

- AWS ALB
- ✅ Git webhook
- PostgreSQL trigger

Git sends a webhook notification to Jenkins when the configured repository event occurs.

**2. The application passes ST but fails AIT. What happens?**

- Deploy directly to PROD
- Continue to Canary
- ✅ Pipeline stops at the failed quality gate

A failed integration test should block progression until the issue is fixed and validated.

**3. Why use the same Docker image across environments?**

- ✅ To maintain artifact consistency
- To avoid writing unit tests
- To share one IP address

The same immutable image avoids differences introduced by rebuilding separately for each environment.

**4. What is the main purpose of Canary deployment?**

- Run developer unit tests
- ✅ Gradually release to production traffic
- Build Docker images

Canary exposes the new version to a limited portion of production traffic before expanding.

## Suggested Next Learning Step

Understand the difference between Jenkins Pipeline, Jenkins Agent, Jenkins Controller, Jenkinsfile, Docker Registry and Kubernetes Deployment. These are the building blocks you'll encounter when implementing this pipeline in an enterprise banking project.
