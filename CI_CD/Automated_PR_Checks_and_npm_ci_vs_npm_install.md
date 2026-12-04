# Automated PR Checks & `npm ci` vs. `npm install` in Enterprise CI/CD

> **Core Principle:** Developers can move fast and forget manual steps; automated CI/CD pipelines and branch protection rules must be the impartial source of truth that enforces dependency consistency and code quality.

<img src="./Automated CI_CD Dependency Defence Chain.png" />

---

## 📌 Table of Contents
1. [Deep Dive: `npm ci` vs. `npm install`](#-deep-dive-npm-ci-vs-npm-install)
   - [Behavioral Comparison Table](#behavioral-comparison-table)
   - [Why `npm ci` Failure is a Critical CI Feature](#why-npm-ci-failure-is-a-critical-ci-feature)
2. [Recommended Development Workflow](#-recommended-development-workflow)
   - [Day-to-Day Development (`npm install`)](#1-day-to-day-development-npm-install)
   - [Clean Reproducible Installation (`npm ci`)](#2-clean-reproducible-installation-npm-ci)
   - [Enterprise Pre-Push Hygiene](#3-enterprise-pre-push-hygiene)
3. [What is an Automated PR Check?](#-what-is-an-automated-pr-check)
   - [Without Automated PR Checks vs. With Automated PR Checks](#without-automated-pr-checks-vs-with-automated-pr-checks)
4. [Step-by-Step Walkthrough: Catching a Missing Lockfile in an Enterprise App](#-step-by-step-walkthrough-catching-a-missing-lockfile-in-an-enterprise-app)
   - [Step 1: Developer Creates Branch & Adds Dependency](#step-1-developer-creates-branch--adds-dependency)
   - [Step 2: Developer Opens a Pull Request](#step-2-developer-opens-a-pull-request)
   - [Step 3: GitHub Actions Automatically Triggers](#step-3-github-actions-automatically-triggers)
   - [Step 4: `npm ci` Detects Inconsistency and Fails](#step-4-npm-ci-detects-inconsistency-and-fails)
   - [Step 5: Developer Fixes & Synchronizes Locally](#step-5-developer-fixes--synchronizes-locally)
   - [Step 6: Green Pipeline & Merge Approval](#step-6-green-pipeline--merge-approval)
5. [GitHub Actions Workflow Configuration (`pr-validation.yml`)](#-github-actions-workflow-configuration-pr-validationyml)
6. [Enforcing Gating with GitHub Branch Protection](#-enforcing-gating-with-github-branch-protection)
7. [The 4-Layer Defense Strategy for Dependencies](#-the-4-layer-defense-strategy-for-dependencies)
8. [Important Distinctions: Checklist vs. CI vs. Branch Protection](#-important-distinctions-checklist-vs-ci-vs-branch-protection)
9. [Knowledge Check & Scenario Review](#-knowledge-check--scenario-review)

---

## 🔬 Deep Dive: `npm ci` vs. `npm install`

Understanding how `npm ci` (Clean Install) differs from `npm install` is fundamental to maintaining reproducible environments between local developer machines and remote CI runners.

### Behavioral Comparison Table

| Behavior / Capability | `npm install` | `npm ci` |
| :--- | :--- | :--- |
| **Reads `package.json`** | ✅ Yes | ✅ Yes |
| **Reads `package-lock.json`** | ✅ Yes | ✅ Yes (Strictly required) |
| **Consistency Validation** | ⚠️ Reconciles & auto-fixes differences | 🔒 **Strict validation** (Fails if out of sync) |
| **Updates `package-lock.json`** | ✅ Yes (Writes new versions/hashes) | ❌ **No** (Never writes to lockfile) |
| **Deletes `node_modules/`** | ❌ No (Overwrites/merges in-place) | ✅ **Yes** (Wipes `node_modules` before install) |
| **Fails on Lockfile Mismatch** | ❌ No (Attempts to resolve & update) | 🚨 **Yes** (Throws fatal exit code) |
| **Speed in Clean Runners** | 🟡 Slower (Computes dependency tree) | 🚀 **Significantly Faster** (Direct unpack from lockfile) |
| **Recommended Environment** | 💻 **Local Development** | 🤖 **CI/CD Pipelines & Clean Installs** |

---

### Why `npm ci` Failure is a Critical CI Feature

When `npm ci` executes in a CI/CD pipeline, it validates that `package.json` and `package-lock.json` describe the **exact same dependency tree**:

```
Suppose package.json contains:
{
  "dependencies": {
    "axios": "^1.7.0"
  }
}

But package-lock.json does NOT contain axios (developer forgot to commit it).
```

* **If CI ran `npm install`:** npm would silently resolve Axios, download it, create a temporary lockfile on the runner, and proceed. Tests would pass on CI, but **other developers pulling `main` would fail to get the dependency or install differing versions**.
* **When CI runs `npm ci`:** npm detects the mismatch, **fails immediately**, and blocks the Pull Request from merging.

> 💡 **Key Takeaway:** The failure of `npm ci` is **not a bug—it is an intentional safety feature** designed to stop dependency drift before it pollutes the production repository.

---

## 🛠️ Recommended Development Workflow

```
┌────────────────────────────────────────────────────────────────────────┐
│                          Mental Model                                  │
├────────────────────────────────────────────────────────────────────────┤
│ • npm install ──► Manage dependencies (add, update, remove, resolve)   │
│ • npm ci      ──► Reproduce dependencies exactly as committed in Git   │
└────────────────────────────────────────────────────────────────────────┘
```

### 1. Day-to-Day Development (`npm install`)
Use `npm install` when actively modifying dependencies:
```bash
# Adding a new package
npm install axios

# Installing dev dependencies
npm install -D @types/jest

# Removing an unused package
npm uninstall lodash
```
This updates:
1. `package.json`
2. `package-lock.json`
3. `node_modules/`

---

### 2. Clean Reproducible Installation (`npm ci`)
Use `npm ci` when you want a guaranteed clean state matching the repository lockfile:
* When switching between feature branches where dependencies differ.
* When verifying that tests pass against clean committed dependencies.
* Inside all automated CI/CD runners.

```bash
# Clean install (macOS / Linux / Bash)
npm ci

# Clean install on Windows PowerShell
npm ci
```
*(Note: `npm ci` automatically deletes `node_modules/` internally before installing, so manual `rm -rf node_modules` is not required).*

---

### 3. Enterprise Pre-Push Hygiene

Before pushing code to remote branches, follow this enterprise verification sequence:

```bash
# Step 1: Install dependency
npm install axios

# Step 2: Run unit tests locally
npm test

# Step 3: Verify clean reproducible install
npm ci

# Step 4: Verify tests still pass after clean install
npm test

# Step 5: Check git status to ensure BOTH files are staged
git status
git diff -- package.json package-lock.json

# Step 6: Commit and push both files together
git add package.json package-lock.json
git commit -m "feat: add axios dependency"
git push origin feature/customer-dashboard
```

---

## 🤖 What is an Automated PR Check?

An **Automated PR Check** (Pull Request check) is a continuous integration mechanism where automated scripts validate code changes whenever a developer creates or updates a Pull Request.

### Without Automated PR Checks vs. With Automated PR Checks

```mermaid
flowchart TD
    subgraph Without_Automated_Checks [❌ Without Automated PR Checks]
        Dev1[Developer adds package.json<br/>Forgets package-lock.json] --> Push1[Pushes to Branch & Creates PR]
        Push1 --> Review1[Manual Reviewer misses missing lockfile]
        Review1 --> Merge1[Merged into main]
        Merge1 --> Broken1[💥 Broken Builds on other team machines & production!]
    end

    subgraph With_Automated_Checks [✅ With Automated PR Checks]
        Dev2[Developer adds package.json<br/>Forgets package-lock.json] --> Push2[Pushes to Branch & Creates PR]
        Push2 --> Trigger2[GitHub Actions triggers automatically]
        Trigger2 --> CI2[Runs: npm ci]
        CI2 -->|Mismatch Detected| Fail2[🚨 CI Fails & Merge is Blocked!]
        Fail2 --> Fix2[Developer runs npm install & pushes lockfile]
        Fix2 --> Pass2[npm ci Passes ✅ -> PR Approved & Merged]
    end
```

---

## 🏦 Step-by-Step Walkthrough: Catching a Missing Lockfile in an Enterprise App

Consider an enterprise **Angular 19 + Node.js Banking Application**:

```
banking-application/
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   └── src/
├── backend/
│   ├── package.json
│   └── package-lock.json
└── README.md
```

---

### Step 1: Developer Creates Branch & Adds Dependency
A developer creates a feature branch for a new Customer Dashboard:
```bash
git checkout -b feature/customer-dashboard
```

They install Axios without generating/updating the lockfile (or forget to stage `package-lock.json`):
```bash
npm install axios --package-lock=false
```

Resulting state:
* `package.json` contains `"axios": "^1.7.0"`
* `package-lock.json` **does not contain Axios**

The developer commits only `package.json` and pushes:
```bash
git add package.json
git commit -m "feat: add customer dashboard"
git push origin feature/customer-dashboard
```

---

### Step 2: Developer Opens a Pull Request
On GitHub, the developer clicks **"Compare & pull request"** from `feature/customer-dashboard` into `main`.

GitHub immediately detects the PR event and triggers the workflow.

---

### Step 3: GitHub Actions Automatically Triggers

The runner executes the predefined pipeline stages:

```
Runner Environment: Ubuntu-Latest
1. Checkout code           -> [Passed ✅]
2. Setup Node.js (v20)     -> [Passed ✅]
3. Run: npm ci             -> [Executing ⏳]
```

---

### Step 4: `npm ci` Detects Inconsistency and Fails

Because `package.json` has Axios but `package-lock.json` does not, `npm ci` throws an error:

```
npm ERR! code EUSAGE
npm ERR! `npm ci` can only install packages when your package.json and package-lock.json are in sync.
npm ERR! Please update your lock file with `npm install` before running `npm ci`.

Error: Process completed with exit code 1.
```

**Job Execution Status:**
* `Checkout code` ──► ✅ Passed
* `Setup Node.js` ──► ✅ Passed
* `npm ci` ──► ❌ **Failed**
* `Run unit tests` ──► ⏭️ Skipped
* `Build application` ──► ⏭️ Skipped

> **Result:** GitHub marks the check as ❌ **Failed**. Because Branch Protection is enabled, the **"Merge Pull Request"** button is disabled.

---

### Step 5: Developer Fixes & Synchronizes Locally

The developer inspects the CI log, returns to their local terminal, and synchronizes the lockfile:

```bash
# 1. Update the lockfile
npm install

# 2. Verify git status
git status
# Output:
# modified: package.json
# modified: package-lock.json

# 3. Commit and push the lockfile
git add package.json package-lock.json
git commit -m "fix: synchronize package-lock.json with package.json"
git push origin feature/customer-dashboard
```

---

### Step 6: Green Pipeline & Merge Approval

GitHub Actions automatically triggers a new run:

```
Runner Environment: Ubuntu-Latest
1. Checkout code           -> [Passed ✅]
2. Setup Node.js (v20)     -> [Passed ✅]
3. Run: npm ci             -> [Passed ✅]
4. Run unit tests          -> [Passed ✅]
5. Build application       -> [Passed ✅]
```

Status turns 🟢 **"All checks have passed"**. The PR is now eligible for code review and merging into `main`. 🎉

---

### Step 7 : Can the developer merge the PR?

<img src="./merge_pull_request.jpg" />

**If you have configured branch protection:**
- Failed checks → Merge blocked.
- Successful required checks → Merge allowed, subject to other requirements.
This is how an enterprise team ensures that broken dependency configurations don't enter the main branch.

**There are three different things working together:**
- GitHub Pull Request: Where developers propose code changes.
- GitHub Actions: The automation engine that executes your validation scripts.
- Branch Protection: The rule that prevents merging until required checks pass.

---

### When `npm ci` detects that `package.json` and `package-lock.json` are out of sync:

1. `npm ci` fails.
2. GitHub Actions marks the PR check as **Failed**.
3. The developer sees the error in GitHub Actions logs.
4. The developer runs `npm install` locally to synchronize the files.
5. The developer commits and pushes both updated files.
6. GitHub Actions automatically runs again.
7. If all required checks pass, the PR becomes eligible for merging.

**Remember:** GitHub Actions detects the problem; the developer fixes it.

That's the fundamental idea behind automated PR checks: **Catch problems before they reach the main branch.**

---

## Exactly! You've understood it correctly. 👍
npm ci compare package.json vs package-lock.json but not npm install obviously.

`npm ci`**&#x20;strictly validates consistency between&#x20;**`package.json`**&#x20;and&#x20;**`package-lock.json`**.&#x20;**`npm install`**&#x20;behaves differently.**

| Behaviour                      | `npm install`                      | `npm ci`      |
| ------------------------------ | ---------------------------------- | ------------- |
| Reads package.json             | Yes                                | Yes           |
| Reads package-lock.json        | Yes                                | Yes           |
| Checks consistency             | Yes, but can reconcile differences | Yes, strictly |
| Automatically updates lockfile | Yes, when needed                   | No            |
| Deletes existing node_modules  | No                                 | Yes           |
| Fails on lockfile mismatch     | Generally no; attempts to fix it   | Yes           |
| Best for CI/CD                 | Not preferred                      | Recommended   |

### **Example**

Suppose `package.json` contains:

```
{
  "dependencies": {
    "axios": "^1.7.0"
  }
}
```

But `package-lock.json` doesn't contain Axios.

**If you execute&#x20;**`npm install`**:**

- npm attempts to resolve the dependency.
- Installs Axios.
- Updates `package-lock.json` if necessary.
- Generally succeeds.

**If you execute&#x20;**`npm ci`**:**

- npm checks the lockfile against package.json.
- Detects the inconsistency.
- Fails the installation.
- Does not automatically repair the lockfile.

### **Remember this simple rule**

- `npm install` → Resolve and manage dependencies.
- `npm ci` → Install dependencies from the committed lockfile with strict consistency validation.

**One technical clarification:** `npm install` also considers the lockfile and tries to keep it synchronized. It just doesn't enforce the same strict failure behaviour as `npm ci`.

---

## ⚙️ GitHub Actions Workflow Configuration (`pr-validation.yml`)

Create `.github/workflows/pr-validation.yml` in your repository:

```yaml
name: PR Validation

on:
  pull_request:
    branches:
      - main

jobs:
  validate:
    name: Lint, Test & Build Verification
    runs-on: ubuntu-latest

    steps:
      - name: Checkout PR Code
        uses: actions/checkout@v4

      - name: Setup Node.js Environment
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Strict Dependency Installation (npm ci)
        run: npm ci

      - name: Run Unit Tests
        run: npm test -- --watch=false --browsers=ChromeHeadless

      - name: Build Angular Application
        run: npm run build -- --configuration=production
```

---

## 🔒 Enforcing Gating with GitHub Branch Protection

Automated checks only protect the repository if GitHub is configured to block merges on failure.

### Configuration Steps:
1. Open your repository on GitHub.
2. Go to **Settings** $\rightarrow$ **Branches** (or **Rules** $\rightarrow$ **Rulesets**).
3. Add or edit a branch protection rule targeting `main`.
4. Enable **"Require status checks to pass before merging"**.
5. Search for and select the required CI validation job (e.g., `validate` or `testing-phase`).
6. Enable **"Require branches to be up to date before merging"**.
7. Click **Save Changes**.

```
GitHub Status Check Gating:
┌────────────────────────────────────────────────────────────────────────┐
│  ❌ validate / Lint, Test & Build Verification (pull_request) — Failed │
├────────────────────────────────────────────────────────────────────────┤
│  Required checks must pass before merging.                             │
│  [ Merge Pull Request ] (Disabled / Blocked)                           │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 🛡️ The 4-Layer Defense Strategy for Dependencies

To guarantee complete reliability, enterprise teams implement multiple layers of defense:

```
 Layer 1: Developer Local Check
 └── git status & git diff -- package.json package-lock.json

 Layer 2: Pull Request Template Checklist
 └── Markdown checklist reminding authors to commit lockfiles

 Layer 3: Automated CI Validation in GitHub Actions
 └── npm ci halts on lockfile desynchronization

 Layer 4: GitHub Repository Branch Protection
 └── Blocks PR merge button until CI reports 100% success
```

---

## 📋 Important Distinctions: Checklist vs. CI vs. Branch Protection

| Component | Nature | Primary Role |
| :--- | :--- | :--- |
| **PR Checklist** | Manual / Process | Reminds developers of necessary manual verification steps. |
| **`npm ci`** | Package Command | Strictly verifies lockfile consistency against `package.json`. |
| **GitHub Actions** | Automation Engine | Automatically runs `npm ci`, test suites, and builds on every PR event. |
| **Branch Protection** | Security Gatekeeper | Enforces rules that physically prevent merges when CI jobs fail. |

---

## 🧠 Knowledge Check & Scenario Review

### Scenario:
> A developer opens a Pull Request. GitHub Actions runs `npm ci` and fails because `package.json` and `package-lock.json` are out of sync. What happens next?

* [ ] **A.** GitHub automatically edits and commits the updated `package-lock.json`.
* [x] **B.** GitHub reports the failure, blocks merging via branch protection, and requires the developer to fix the lockfile locally and push the change.
* [ ] **C.** GitHub merges the PR anyway and warns the team via email.
* [ ] **D.** GitHub deletes the developer's feature branch.

**Correct Answer:** **B** — GitHub Actions is an impartial verification engine. It never mutates your source code; it reports the status so the author can synchronize dependencies locally and push the resolution.
