# Canary Deployment – Feature Flags

How **Feature Flags implement Canary deployment** for an enterprise banking application (Angular + Node.js + PostgreSQL).

This approach is slightly different from AWS ALB weighted routing and Kubernetes Ingress. With Feature Flags, you deploy the new application code, but **control which users can access the new functionality through a configuration switch.**

The main idea:

**Deploy once, enable selectively, monitor, and gradually release the feature to more users without deploying the application again.**

## 1. First, Understand What a Feature Flag Is

Imagine your banking application currently has an existing money-transfer feature. You develop a new version with:

- Improved fund-transfer API.
- New transaction validation.
- Improved transaction history UI.

You deploy the new code to production, but initially keep the new feature disabled. A Feature Flag controls whether the new functionality is enabled or disabled.

**Banking application – Feature Flag configuration**

**Feature: New Fund Transfer** (enabled for pilot)

| Audience                   | Flag |
| -------------------------- | ---- |
| Bank employees             | ON   |
| Selected pilot customers   | ON   |
| Other customers            | OFF  |

The code is deployed to production, but only selected users can access the new feature.

## 2. How Does It Work in Your Banking Application?

Suppose you have two versions of a fund-transfer implementation:

- Existing implementation: v1.0.
- New implementation: v2.0.

You add a feature flag called:

```
NEW_FUND_TRANSFER
```

Your application checks this flag before deciding which implementation to execute.

```mermaid
flowchart TD
    A[Banking customer<br/>Login to banking application] --> B[Feature Flag evaluation<br/>Check user eligibility for NEW_FUND_TRANSFER]
    B -->|Flag ON| C[New implementation<br/>v2.0]
    B -->|Flag OFF| D[Existing implementation<br/>v1.0]
```

Notice that both implementations can be available in the same deployed application. The feature flag decides which implementation a particular user can access.
