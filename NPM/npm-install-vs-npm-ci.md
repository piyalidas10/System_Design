# `npm install` vs `npm ci`

Let's understand the difference between `npm install` and `npm ci` using a real-world **Angular 19 + Node.js** project.

Imagine you are developing an **Enterprise Banking Application** with Angular and Node.js.

<img src="./imgs/npm Install vs npm ci Workflows.png" />

## Project structure

```
banking-app/
├── package.json         # Dependency requirements
├── package-lock.json    # Exact resolved versions
└── node_modules/        # Installed packages
```

---

## 1. First, understand the example

Suppose your `package.json` contains:

```json
{
  "dependencies": {
    "express": "^4.18.0",
    "lodash": "^4.17.0"
  }
}
```

Your `package-lock.json` contains:

```json
{
  "packages": {
    "node_modules/express": {
      "version": "4.18.2"
    },
    "node_modules/lodash": {
      "version": "4.17.21"
    }
  }
}
```

Notice something important:

- `package.json` specifies **acceptable version ranges**.
- `package-lock.json` records the **exact resolved versions**.

For example, `"express": "^4.18.0"` means npm can install compatible Express 4.x versions starting from `4.18.0`, subject to semantic versioning rules.

But your lockfile records the exact version `4.18.2`.

---

## 2. How `npm install` works

Imagine you want to upgrade Express.

Initially:

```json
"express": "^4.18.0"
```

You change it to:

```json
"express": "^4.21.0"
```

Now execute:

```bash
npm install
```

### `npm install` workflow

1. **Read `package.json`**
   Finds the new Express version requirement: `^4.21.0`.
2. **Check `package-lock.json`**
   Existing Express version is `4.18.2`, which doesn't satisfy the new requirement.
3. **Resolve a compatible version**
   Resolves a compatible Express 4.x version, for example `4.21.2`.
4. **Update `package-lock.json`**
   Records the newly resolved version.
5. **Install/update `node_modules`**
   Installs the required dependency tree.

| | Express version |
|---|---|
| Before | 4.18.2 |
| After | 4.21.2 |

> **Important:** `npm install` does not always update the lockfile. If the existing lockfile is valid and satisfies the dependency requirements, npm normally uses it.

### When do you use it?

When you:

- Add a new npm package.
- Remove an existing package.
- Upgrade a dependency.
- Change dependency version requirements.

Example:

```bash
npm install axios
npm install express@latest
npm uninstall lodash
```

---

## 3. How `npm ci` works (Clean Install)

Now imagine you have completed development and pushed your banking application to GitHub.

Your CI/CD pipeline (GitHub Actions, Jenkins, etc.) needs to build and test your application.

The repository contains:

- `package.json`
- `package-lock.json`

The CI/CD server executes:

```bash
npm ci
```

### `npm ci` workflow

1. **Read `package.json` and `package-lock.json`**
   Checks whether dependency requirements and lockfile are synchronized.
2. **Validate versions**
   If they don't match, npm exits with an error.
3. **Delete existing `node_modules`**
   Removes the previous installation completely.
4. **Install exact locked versions**
   Installs the dependency tree recorded in `package-lock.json`.
5. **Complete CI/CD installation**
   Provides a clean, repeatable dependency installation.

| Source | Express version |
|---|---|
| `package-lock.json` | 4.18.2 |
| Installed version | 4.18.2 |

The lockfile is **not modified**.

### What happens if the files don't match?

Suppose `package.json` has:

```json
"express": "^4.21.0"
```

But `package-lock.json` still contains:

```json
"version": "4.18.2"
```

Now execute:

```bash
npm ci
```

**Installation fails with an error.**

Why? Because the lockfile does not satisfy the dependency requirement in `package.json`.

You must first execute:

```bash
npm install
```

This updates the lockfile. Then commit both files to Git.

Now your CI/CD pipeline can successfully execute:

```bash
npm ci
```

---

## 4. Compare both commands with a practical scenario

Imagine three developers working on the same banking application.

| Scenario | `npm install` | `npm ci` |
|---|---|---|
| Developer adds Axios | Updates dependencies and lockfile | Not intended for adding packages |
| Developer upgrades Express | Resolves compatible version and updates lockfile | Fails if lockfile is out of sync |
| Existing `node_modules` | Updates in place | Deletes and reinstalls |
| CI/CD pipeline | Possible, but less suitable | **Recommended** |
| Lockfile modification | Possible | Never |

---

## 5. How they work together in a real CI/CD pipeline

This is the recommended workflow for Angular + Node.js projects.

```mermaid
flowchart TD
    A["Developer's machine<br/>Add or upgrade dependencies<br/><code>npm install</code>"]
    B["Git repository<br/>Commit package.json and package-lock.json"]
    C["CI/CD pipeline<br/><code>npm ci</code><br/>Clean, exact dependency installation"]
    D["Build"]
    E["Test"]
    F["Security scan"]
    G["Deployment<br/>Deploy the validated application"]

    A --> B --> C --> D --> E --> F --> G
```

<img src="./imgs/CICD Pipeline execution.webp" />

---

## 6. Try this yourself

You can experiment in a small Node.js project.

```bash
# Create a project
mkdir npm-demo
cd npm-demo

# Generate package.json
npm init -y

# Install Express
npm install express

# Inspect package files (package.json and package-lock.json)
```

Now try:

```bash
# Clean installation
npm ci
```

You will notice that npm removes the existing `node_modules` and installs dependencies again using the lockfile.

> **Enterprise note:** For maximum reproducibility, use the same Node.js/npm versions and relevant npm configuration in local and CI environments. Also, `npm ci` guarantees lockfile-based dependency installation, not identical application builds across every operating system.

---

## Simple rule to remember

- `npm install` = *I want to change or resolve my dependencies.*
- `npm ci` = *I want to install exactly what my project lockfile specifies.*

For your **Angular 19 + Node.js + Docker + GitHub Actions** projects, use `npm install` during dependency development and `npm ci` in your Docker build and CI/CD pipeline.
