# CI/CD and GitHub Actions — Generic Reference Guide

This document is **not tied to a single repository or stack**. Use it as **context** when designing pipelines for **any** language, cloud, or deployment target. It explains concepts, GitHub Actions mechanics, security patterns, and how to assemble a complete workflow.

**How to use it**

1. Read [§1–3](#1-glossary) for vocabulary and mental models.
2. Skim [§4](#4-github-actions-mechanics) for how workflows actually execute.
3. Pick patterns from [§5–12](#5-triggers-when-your-pipeline-runs) that match your branching and hosting choices.
4. Copy/adapt templates in [§15](#15-copy-paste-starter-templates).
5. Use [§24](#24-interview-questions-quick-reference) for interview-style Q&A and flashcards.

---

## Table of contents

1. [Glossary](#1-glossary)
2. [What “CI/CD” really means](#2-what-cicd-really-means)
3. [A typical pipeline in stages](#3-a-typical-pipeline-in-stages)
4. [GitHub Actions mechanics](#4-github-actions-mechanics)
5. [Triggers: when your pipeline runs](#5-triggers-when-your-pipeline-runs)
6. [Jobs: parallelism, dependencies, matrices](#6-jobs-parallelism-dependencies-matrices)
7. [Steps: shell vs actions, working directory, services](#7-steps-shell-vs-actions-working-directory-services)
8. [Contexts and expressions](#8-contexts-and-expressions)
9. [Permissions and the `GITHUB_TOKEN`](#9-permissions-and-the-github_token)
10. [Variables and secrets](#10-variables-and-secrets)
11. [OpenID Connect (OIDC): deploy without long-lived cloud secrets](#11-openid-connect-oidc-deploy-without-long-lived-cloud-secrets)
12. [Caching dependencies](#12-caching-dependencies)
13. [Build artifacts](#13-build-artifacts)
14. [Container images: build, tag, scan, push](#14-container-images-build-tag-scan-push)
15. [Copy-paste starter templates](#15-copy-paste-starter-templates)
16. [Deployment patterns (conceptual)](#16-deployment-patterns-conceptual)
17. [Databases and migrations](#17-databases-and-migrations)
18. [Branch protection and required checks](#18-branch-protection-and-required-checks)
19. [Security and hygiene](#19-security-and-hygiene)
20. [Common mistakes](#20-common-mistakes)
21. [Troubleshooting](#21-troubleshooting)
22. [Reusable workflows and composite actions](#22-reusable-workflows-and-composite-actions)
23. [Further reading](#23-further-reading)
24. [Interview questions (quick reference)](#24-interview-questions-quick-reference)

---

## 1. Glossary

| Term | Meaning |
|------|---------|
| **Workflow** | One YAML file describing automation (e.g. `ci.yml`). |
| **Job** | A named unit of work that runs on **one** runner (unless using a matrix, which fans out to multiple jobs). |
| **Step** | A single task inside a job (run a script, or `uses` an action). Steps in one job share the runner filesystem. |
| **Runner** | A machine that executes jobs. GitHub-hosted (`ubuntu-latest`, `windows-latest`, `macos-latest`) or self-hosted. |
| **Action** | A reusable unit (often a repo under `actions/` or a published package) invoked with `uses:`. |
| **Event** | Something that triggers a workflow (`push`, `pull_request`, `schedule`, etc.). |
| **Artifact** | A file bundle produced by a job and stored by GitHub for later download or use by another job. |
| **Environment** | A named deployment target in GitHub with optional protection rules and its own secrets/variables. |
| **OIDC** | OpenID Connect — a standard for short-lived identity tokens; used so CI can assume a **cloud role** without storing cloud passwords in GitHub. |

---

## 2. What “CI/CD” really means

### Continuous Integration (CI)

Automatically **integrate** changes: on each change, run **build + automated tests** (and often lint, typecheck, security scans). The goal is fast feedback before code merges.

### Continuous **Delivery** vs **Deployment**

- **Continuous Delivery**: every commit is **deployable**; release to production may still be a **manual approval** or button.
- **Continuous Deployment**: every passing commit on a branch **automatically** goes to production (stricter tests and feature flags usually required).

Neither requires a specific tool — GitHub Actions is one option; GitLab CI, Jenkins, CircleCI, Azure DevOps, etc. share the same ideas.

---

## 3. A typical pipeline in stages

Think in **stages** (not every project needs all of them):

1. **Validate** — format, lint, static analysis, secret scanning.
2. **Build** — compile or install dependencies; produce artifacts or container images.
3. **Test** — unit tests; optionally integration tests (often with service containers).
4. **Package** — Docker image, JAR, wheel, npm tarball, etc.
5. **Scan** — dependency audit, SAST, container scan (often before push to registry).
6. **Deploy** — push to staging/production via API, CLI, Terraform, Helm, etc.

**Rule of thumb:** fail **early** (cheap checks first), keep **secrets** out of logs, make deployments **repeatable** and **idempotent** (running twice should not corrupt state).

---

## 4. GitHub Actions mechanics

### File location and discovery

- Workflows live under **`.github/workflows/`**.
- Extension **`.yml` or `.yaml`**.
- A repository can have **many** workflows; each file is independent unless linked via `workflow_call` or `repository_dispatch`.

### Top-level keys (conceptual)

| Key | Role |
|-----|------|
| `name` | UI label (optional but recommended). |
| `run-name` | Custom title for each run (optional; can use expressions). |
| `on` | **When** the workflow runs (events, filters, inputs). |
| `permissions` | Default `GITHUB_TOKEN` scopes for all jobs (can override per job). |
| `env` | Environment variables for **all** jobs (unless overridden). |
| `defaults` | Default `run` shell or `working-directory` for all jobs. |
| `concurrency` | Limit parallel runs of the same workflow (e.g. one deploy at a time). |
| `jobs` | One or more jobs. |

### Minimal skeleton

```yaml
name: Example

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Hello
        run: echo "hello"
```

---

## 5. Triggers: when your pipeline runs

The `on:` block lists **events**. Common ones:

### `push` and `pull_request`

Restrict by **branch** or **path** (avoid running heavy jobs on unrelated edits).

```yaml
on:
  push:
    branches: [main, develop]
    paths:
      - "src/**"
      - "package.json"
      - ".github/workflows/**"
  pull_request:
    branches: [main]
```

### `workflow_dispatch`

Manual run from the Actions tab; optional **inputs**:

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: Target environment
        required: true
        type: choice
        options: [staging, production]
```

### `schedule` (cron)

Uses **UTC**. Prefer a dedicated workflow for scheduled tasks (nightly tests, dependency updates).

```yaml
on:
  schedule:
    - cron: "0 3 * * *"  # 03:00 UTC daily
```

### `release`

When a GitHub Release is published — useful for versioned artifacts.

### `workflow_call`

Expose a workflow as a **reusable** workflow called from another repo or workflow.

---

## 6. Jobs: parallelism, dependencies, matrices

### `needs`

Run jobs **in order** when one depends on another’s result:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "test"
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "deploy"
```

### `strategy.matrix`

Run the **same job** with multiple combinations (OS × Node version, multiple Python versions, etc.). Each combination is a **separate job instance**.

```yaml
jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        node-version: [18, 20]
        os: [ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
```

### `if:` conditions

Skip or run jobs based on context (e.g. only deploy from `main`, skip draft PRs):

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
```

### `concurrency`

Prevent overlapping deployments or expensive runs:

```yaml
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true   # cancel older run when new commit pushed
```

Use **`cancel-in-progress: false`** for deployments where partial overlap is dangerous.

---

## 7. Steps: shell vs actions, working directory, services

### `uses` — third-party actions

```yaml
- uses: actions/checkout@v4

- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
```

Pin versions (`@v4`) or **commit SHA** for maximum stability.

### `run` — shell commands

Default shell on Ubuntu is `bash`. Multi-line:

```yaml
- name: Install
  run: |
    npm ci
    npm run build
```

### `working-directory`

Run a step in a subdirectory:

```yaml
- run: npm test
  working-directory: frontend
```

### `services` — databases for integration tests

Attach **Docker service containers** (PostgreSQL, Redis, etc.) to the job:

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - run: ./run-integration-tests.sh
```

The job can connect to `localhost:5432` (or the service hostname documented by GitHub for the job network).

---

## 8. Contexts and expressions

Expressions use `${{ }}` in YAML values.

### `github` context (subset)

| Property | Example meaning |
|----------|-----------------|
| `github.repository` | `owner/repo` |
| `github.ref` | `refs/heads/main` |
| `github.sha` | Commit full SHA |
| `github.actor` | Username who triggered the run |
| `github.event_name` | `push`, `pull_request`, … |
| `github.event.pull_request` | Payload for PR events |

### `env` and `vars`

- **`env`**: Workflow-level or step-level environment variables.
- **`vars`**: Repository or organization **Variables** (non-secret), also **Environment** variables when `environment:` is set on the job.

### `secrets`

Secrets are masked in logs when possible. **Never** construct secret values in logs.

### `needs` context

Pass outputs between jobs:

```yaml
jobs:
  job1:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.ver.outputs.v }}
    steps:
      - id: ver
        run: echo "v=1.2.3" >> "$GITHUB_OUTPUT"
  job2:
    needs: job1
    runs-on: ubuntu-latest
    steps:
      - run: echo "${{ needs.job1.outputs.version }}"
```

---

## 9. Permissions and the `GITHUB_TOKEN`

Each job gets a temporary **`GITHUB_TOKEN`**. Default permissions vary; **set explicitly** for least privilege:

```yaml
permissions:
  contents: read
  pull-requests: read
```

Common needs:

| Goal | Typical permission |
|------|-------------------|
| Clone only | `contents: read` |
| Comment on PR | `pull-requests: write` |
| Push tags / releases | `contents: write` |
| OIDC cloud login | `id-token: write` |

Deploying to GitHub Pages needs `pages: write` and often `id-token: write`.

---

## 10. Variables and secrets

### Levels (precedence: higher wins when overlapping)

1. **Organization** variables/secrets — shared across repos (with policies).
2. **Repository** variables/secrets — this repo only.
3. **Environment** variables/secrets — when `jobs.<job>.environment: staging` is set.

### Naming in YAML

- `${{ vars.MY_VAR }}` — not sensitive.
- `${{ secrets.MY_SECRET }}` — sensitive.

### Good practices

- Store **non-secret** config in **Variables** (API URLs, region names, feature flags).
- Store **passwords, API keys, private keys** in **Secrets**.
- Use **different** secrets per environment (`staging` vs `production`).
- Prefer **OIDC** to clouds over static cloud credentials when possible ([§11](#11-openid-connect-oidc-deploy-without-long-lived-cloud-secrets)).

---

## 11. OpenID Connect (OIDC): deploy without long-lived cloud secrets

**Problem:** Storing `AWS_ACCESS_KEY_ID` / Azure client secret / GCP JSON key in GitHub works but **rotates poorly** and **widens blast radius** if leaked.

**Pattern:** Configure the cloud provider to **trust GitHub’s OIDC issuer**. The workflow requests a **short-lived token**, then exchanges it for cloud credentials.

### General requirements

1. In the cloud: create a **trust relationship** (AWS IAM role trust policy, Azure federated credential, GCP workload identity pool).
2. Restrict **which repos/branches/environments** may assume the role.
3. In the workflow:
   - `permissions: id-token: write`
   - Use the vendor’s login action or CLI that supports OIDC.

### AWS (conceptual)

- Create an IAM role with a trust policy allowing `token.actions.githubusercontent.com`.
- Condition on `sub` like `repo:ORG/REPO:ref:refs/heads/main` or `repo:ORG/REPO:environment:production`.

### Azure (conceptual)

- App registration + **federated credential** for subject `repo:ORG/REPO:ref:refs/heads/BRANCH` or `...:environment:NAME`.
- Use `azure/login@v2` with `client-id`, `tenant-id`, `subscription-id` (these are not secret).

### GCP (conceptual)

- Workload identity federation binding GitHub to a service account.

**Takeaway:** OIDC setup is **one-time** per project; workflows stay cleaner and more secure.

---

## 12. Caching dependencies

**Goal:** Skip re-downloading dependencies between runs.

### Language-specific setup actions

Many `setup-*` actions support **`cache`**:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: npm
    cache-dependency-path: package-lock.json
```

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: requirements.txt
```

### Generic cache

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
```

Invalidate cache when lockfile changes using **`hashFiles()`**.

---

## 13. Build artifacts

Pass **build outputs** between jobs or retain them after the run.

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: dist
    path: dist/

- uses: actions/download-artifact@v4
  with:
    name: dist
```

**Note:** Artifacts are **not** a container registry; for Docker, push to **ECR/GCR/ACR/Docker Hub**.

---

## 14. Container images: build, tag, scan, push

### Typical flow

1. `docker build` with a **unique tag** (commit SHA, semver, or `build-id`).
2. **Scan** (Trivy, Grype, vendor scanners) — fail on critical CVEs if policy requires.
3. **Push** to a registry only if scan passes (policy choice).
4. **Deploy** by updating Kubernetes/ECS/Cloud Run/Container Apps to that digest.

### Tagging rules

- **Immutable:** `sha-<github.sha>` or semver — easy to trace.
- Avoid **only** `latest` in production; pin digests or versions for rollbacks.

### Build context

Monorepos often build from **repo root** with `-f path/to/Dockerfile` so shared libraries are included.

---

## 15. Copy-paste starter templates

Replace placeholders like `YOUR_*` with your values.

### 15.1 Minimal CI (any language)

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build and test
        run: |
          echo "Replace with your install + test commands"
```

### 15.2 Node.js (npm)

```yaml
name: Node CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: npm
      - run: npm ci
      - run: npm test
```

### 15.3 Python (pip)

```yaml
name: Python CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: requirements.txt
      - run: pip install -r requirements.txt
      - run: pytest
```

### 15.4 Go

```yaml
name: Go CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: "1.22"
      - run: go test ./...
```

### 15.5 Docker build + push (after OIDC/registry login)

Pseudo-pattern; **login step depends on your registry** (AWS ECR, GCP Artifact Registry, Docker Hub, GitHub Container Registry).

```yaml
name: Docker

on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write   # if using OIDC to cloud

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      # - name: Log in to registry (vendor-specific)
      - name: Build
        run: docker build -t myapp:${{ github.sha }} .
      # - name: Push
      #   run: docker push ...
```

### 15.6 Manual deploy with environment + secret bundle

Use when your platform expects **many env vars** at deploy time (similar idea to a single secret containing `KEY=value` pairs for a CLI):

```yaml
name: Deploy

on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4
      # - uses: <cloud>/login@vX   # OIDC
      - env:
          DEPLOY_ENV: ${{ vars.DEPLOY_ENV }}
          APP_SECRET_CONFIG: ${{ secrets.APP_SECRET_CONFIG }}
        run: ./scripts/deploy.sh
```

Your `deploy.sh` reads non-secret `DEPLOY_ENV` and parses `APP_SECRET_CONFIG` **without** printing it.

---

## 16. Deployment patterns (conceptual)

| Pattern | Idea |
|---------|------|
| **Rolling** | Replace instances gradually; simple, some risk of mixed versions briefly. |
| **Blue/green** | Two environments; switch traffic atomically; fast rollback. |
| **Canary** | Send a small % of traffic to new version; promote if healthy. |
| **Immutable artifact** | Never patch servers; deploy new image/build only. |

GitHub Actions usually **invokes** your platform’s mechanism (Helm, `kubectl`, `aws ecs update-service`, Terraform apply, etc.) — it is the **orchestrator**, not the data plane.

---

## 17. Databases and migrations

**Tensions:** migrations can lock tables; failed mid-migration is painful.

**Common approaches:**

1. **Migrate before app deploy** — ensure backward-compatible migrations when possible (expand/contract pattern).
2. **Separate migration job** — same pipeline, ordered with `needs:`.
3. **Feature flags** — decouple schema changes from code paths.

**In CI:** use **ephemeral DBs** (service container or Testcontainers) for integration tests; do **not** point CI at production.

---

## 18. Branch protection and required checks

In GitHub: **Settings → Branches → Branch protection rule** for `main`:

- Require a pull request before merging.
- Require status checks to pass (your workflow job names appear as checks).
- Optionally require approvals.

This turns CI into a **merge gate**.

---

## 19. Security and hygiene

- **Least privilege** on `permissions` and cloud IAM roles.
- **OIDC** over static keys for cloud deploys.
- **Separate environments** for secrets (`staging` vs `production`).
- **Dependabot** or Renovate for dependency updates.
- **Code scanning** (CodeQL) and **secret scanning** where policy allows.
- Never **echo** secrets; beware of subprocesses logging env vars.

---

## 20. Common mistakes

- **Missing checkout** — first step should usually be `actions/checkout@v4`.
- **Wrong working directory** — scripts run from repo root unless `working-directory` is set.
- **Caching the wrong path** — cache key must include lockfile hash.
- **Fork PRs and secrets** — workflows from forks **do not** get write secrets by default (security).
- **OIDC without `id-token: write`** — login fails mysteriously.
- **Only testing on `push`** — also run on `pull_request` so forks and branches get CI before merge.

---

## 21. Troubleshooting

| Symptom | Things to check |
|---------|-----------------|
| Workflow does not run | Branch filters, `paths:` filters, YAML syntax, workflow disabled in repo settings. |
| Secret is empty | Secret name typo; secrets not available to fork PRs; wrong environment. |
| Permission denied to GitHub API | Add `permissions:` for the needed scope. |
| Cloud login fails | OIDC trust subject must match repo/branch/environment exactly. |
| Old dependencies on runner | Cache key too broad; bump key or clear cache. |

**Debug tip:** add **step summaries** or upload logs as artifacts temporarily (without secrets).

---

## 22. Reusable workflows and composite actions

### Reusable workflow (`workflow_call`)

Put shared CI in `.github/workflows/reusable-ci.yml` with:

```yaml
on:
  workflow_call:
    inputs:
      node-version:
        required: true
        type: string
```

Caller:

```yaml
jobs:
  call-ci:
    uses: ./.github/workflows/reusable-ci.yml
    with:
      node-version: "20"
```

### Composite action

A **single action** that bundles multiple run steps in one `uses:` — good for repeating setup across jobs/repos.

---

## 23. Further reading

| Topic | URL |
|-------|-----|
| GitHub Actions documentation | https://docs.github.com/actions |
| Workflow syntax | https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions |
| Events that trigger workflows | https://docs.github.com/actions/using-workflows/events-that-trigger-workflows |
| Encrypted secrets | https://docs.github.com/actions/security-guides/using-secrets-in-github-actions |
| OpenID Connect with cloud providers | https://docs.github.com/actions/deployment/security-hardening-your-deployments |
| AWS OIDC with GitHub | https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services |
| Azure OIDC | https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-azure |
| Google Cloud OIDC | https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-google-cloud-platform |

---

## 24. Interview questions (quick reference)

Short answers suitable for **technical interviews** and onboarding quizzes. Answers are **compressed**; if the interviewer asks “say more,” expand with examples from [§1–22](#1-glossary).

### 24.1 Basic concepts (Q1–Q7)

**Q1. What is CI/CD?**

**Answer:** CI/CD is the practice of automating **integration**, **verification**, and **release** of code changes.

- **CI (Continuous Integration)** — developers merge frequently; each integration triggers **automated build and tests** so breaks are caught early.
- **CD** can mean:
  - **Continuous Delivery** — code is always in a **releasable** state; deploying to production may still be a **manual** decision or button.
  - **Continuous Deployment** — every change that passes the pipeline is **automatically deployed** (often to staging or production, depending on policy).

**Q2. What is GitHub Actions?**

**Answer:** GitHub Actions is GitHub’s **built-in automation platform**: you define **workflows** (YAML) that run on **events** (push, PR, schedule, etc.) on **runners**. It is commonly used for CI/CD (test, build, deploy) but also for housekeeping (labels, stale issues). Usage is typically **metered** (minutes/storage); free tiers exist for public repos and limited private use.

**Q3. What is a workflow?**

**Answer:** A workflow is a YAML file under `.github/workflows/` that defines **when** it runs (`on:`), **what** runs (`jobs:`), and **how** (`steps:`). A repo can have many workflows. Example:

```yaml
name: CI
on:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
```

**Q4. What is a job?**

**Answer:** A job is a **named unit** of work: a sequence of **steps** that share one runner and one filesystem. Jobs run **in parallel** by default unless you use `needs:`. A **matrix** turns one job definition into **multiple parallel jobs** (one per combination). Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "hello"
```

**Q5. What is a step?**

**Answer:** A step is the **smallest** unit in a job: either **`uses:`** (call an action) or **`run:`** (run a shell script/command). Steps run **sequentially** in order. Example:

```yaml
- run: npm test
```

**Q6. What is a runner?**

**Answer:** A runner is the **machine** that executes a job. **GitHub-hosted** runners (`ubuntu-latest`, `windows-latest`, `macos-latest`) are fresh VMs per job. **Self-hosted** runners are your own machines (more control, you maintain security). You pick with `runs-on:`.

**Q7. What triggers a workflow?**

**Answer:** The **`on:`** block lists **events**. Common ones: `push`, `pull_request`, `workflow_dispatch` (manual), `schedule` (cron), `release`, `workflow_call` (reusable workflow). You can combine events and narrow with **`branches`**, **`paths`**, **`tags`**, etc.

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
```

---

### 24.2 GitHub Actions YAML (Q8–Q12)

**Q8. Where is a GitHub Actions workflow file stored?**

**Answer:** Under `.github/workflows/` (files ending in `.yml` or `.yaml`).

**Q9. What is the difference between `uses` and `run`?**

**Answer:**

- **`uses`** — run a **prebuilt action** (reusable step from another repo or publisher).
- **`run`** — execute a **shell command** on the runner.

Example:

```yaml
- uses: actions/checkout@v4
- run: python app.py
```

**Q10. What is `working-directory`?**

**Answer:** For a `run:` step, it sets the **current working directory** before the shell command runs (paths are usually relative to the repo root). It is most commonly used with **`run`**; for `uses:` steps, behavior depends on the action. You can also set a **default** for all steps in a job with `defaults.run.working-directory`. Example:

```yaml
- run: pytest
  working-directory: services/api
```

**Q11. What is `workflow_dispatch`?**

**Answer:** It exposes a **“Run workflow”** button in the GitHub Actions UI so a workflow can be started **manually**. You can add **inputs** (environment name, version, etc.). Useful for production deploys, reruns, or on-call tasks. Example:

```yaml
on:
  workflow_dispatch:
```

**Q12. What is the `pull_request` trigger?**

**Answer:** It runs the workflow for **activity on a pull request** (e.g. opened, synchronized when new commits are pushed, reopened). It lets CI validate the **proposed merge** before it lands on the target branch. **Note:** Workflows triggered from **forks** do not receive **write** secrets by default (GitHub security model); maintainers often use `pull_request_target` only with great care or run trusted checks on `pull_request` from same-repo branches.

---

### 24.3 CI pipeline (Q13–Q16)

**Q13. What happens in a CI pipeline?**

**Answer:** Typical stages (order varies):

1. **Checkout** code  
2. **Install** toolchains and dependencies  
3. **Lint / typecheck** (optional but common)  
4. **Test** (unit; integration tests may spin up **service containers**)  
5. **Build** (compile, bundle, or build Docker image)  
6. **Publish** test reports or **artifacts** for later jobs or human inspection

**Q14. Why do we run tests in CI?**

**Answer:** To catch **regressions early**, document **expected behavior** as executable specs, and give the team **confidence to merge**. Failing CI blocks bad merges (especially with **branch protection**). It does not replace staging or production validation for complex systems.

**Q15. What is caching in CI/CD?**

**Answer:** Caching stores **directories of downloaded dependencies** (npm, pip, Gradle, etc.) between workflow runs on the same runner pool so **install steps are faster**. Caches are **best-effort** and should be **keyed** (e.g. hash of lockfile) so they **invalidate** when dependencies change. Example:

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: requirements.txt
```

**Q16. What are artifacts?**

**Answer:** **Artifacts** are files you **upload** from a job (`actions/upload-artifact`) for **later download** in the same workflow run or from the Actions UI (test reports, built packages). They are **not** a Docker registry; container images are pushed to **ECR, GCR, ACR, GHCR**, etc. Artifacts have **retention limits** and are not meant for long-term storage.

---

### 24.4 CD / deployment (Q17–Q20)

**Q17. What is Continuous Deployment?**

**Answer:** A practice where **every** change that passes automated checks is **deployed automatically** to a target environment. In practice that often means **auto to staging** always, and **auto to production** only when the team’s policy and maturity allow (feature flags, monitoring, rollbacks).

**Q18. What is the difference between Continuous Delivery and Continuous Deployment?**

**Answer:**

| Continuous Delivery | Continuous Deployment |
|---------------------|-------------------------|
| Pipeline keeps the app **releasable**; **going live** may still require a **human** approval or release window. | Passing pipeline **automatically** updates the target environment (often production) **without** a separate release step. |

Both assume strong CI; the difference is **whether the last mile to production is manual or automatic**.

**Q19. What is `environment` in GitHub Actions?**

**Answer:** A GitHub **Environment** is a named bucket (`development`, `staging`, `production`, …) attached to a **job** via `environment:`. It can hold **environment-specific secrets and variables** and **protection rules** (required reviewers, wait timer, deployment branches). **Deployment history** is recorded per environment. Example:

```yaml
jobs:
  deploy:
    environment: production
```

**Q20. What is `concurrency`?**

**Answer:** It limits **how many workflow runs** of the same **group** can execute at once. Runs in the **same `group`** are **serialized** (or you can **`cancel-in-progress`** so only the newest run matters). Different groups can still run in parallel. Example — one deploy at a time per app:

```yaml
concurrency:
  group: deploy-api-${{ github.ref }}
  cancel-in-progress: true
```

---

### 24.5 Docker (Q21–Q23)

**Q21. Why build a Docker image in CI?**

**Answer:** To prove the **Dockerfile** is valid, the app **builds reproducibly**, and the same image can be promoted across environments (dev → staging → prod).

**Q22. What does `docker build` do?**

**Answer:** It builds an **image** from a `Dockerfile` and a build context. Example:

```bash
docker build -t app:latest .
```

**Q23. What is an image tag?**

**Answer:** A **label** for a specific image version, e.g. `app:1.0`, `app:latest`, or `app:sha-abc123`. Using **commit SHA** or semver improves traceability compared to relying only on `latest`.

---

### 24.6 Security (Q24–Q25)

**Q24. What are secrets in GitHub Actions?**

**Answer:** **Secrets** are encrypted name–value pairs (API keys, tokens, private keys) stored at **organization**, **repository**, or **environment** scope. Workflows reference them as `${{ secrets.NAME }}`. GitHub **masks** known secret values in logs, but you should still avoid passing secrets into untrusted commands. **Fork PRs** from outside contributors do not receive **write** secrets on `pull_request` workflows by default.

**Q25. What is OIDC in CI/CD?**

**Answer:** **OpenID Connect (OIDC)** lets GitHub issue a **short-lived identity token** that a cloud provider (AWS, Azure, GCP) **trusts** via **federated credentials** (no static client secret in the repo). You configure the cloud to accept tokens for a **specific repo/branch/environment**, then the workflow exchanges the OIDC token for **temporary cloud credentials**. The job usually needs:

```yaml
permissions:
  id-token: write
```

This reduces secret sprawl and rotation pain compared to long-lived access keys.

---

### 24.7 Scenarios (Q26–Q30)

**Q26. How do you run a workflow only when a specific folder changes?**

**Answer:** Use **`paths`** (and optionally **`paths-ignore`**) under `push` or `pull_request`. Only workflows whose path filters match will run. Example:

```yaml
on:
  push:
    branches: [develop]
    paths:
      - "services/api/**"
      - "packages/shared/**"
```

**Q27. How do you run a job only after another job finishes?**

**Answer:** Use **`needs:`** so the second job waits for the first to **complete** (and can use **`needs.<job>.result`**). You can list multiple jobs: `needs: [test, lint]`.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "test"
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "deploy"
```

**Q28. How do you run a workflow manually for production?**

**Answer:** Use **`workflow_dispatch`** with an **input** (e.g. `environment: production`), then in the **deploy job** set `environment: ${{ inputs.environment }}` so secrets and protection rules apply. Optionally restrict **who** can run the workflow via GitHub **Environment** protection rules.

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
        required: true
```

**Q29. How do you skip slow tests?**

**Answer:** Prefer **markers/tags** (pytest `-m "not slow"`, Jest `testPathIgnorePatterns`), **separate jobs** (fast vs slow), or **nightly** `schedule` for slow suites. Ensure the **default** branch protection only **requires** fast checks if slow tests are optional.

**Q30. How do you deploy to different environments?**

**Answer:** Common patterns: (1) **`jobs.<job>.environment`** set to `staging` or `production` (different secrets per environment); (2) **`workflow_dispatch`** input choosing the environment; (3) **branch-based** deploys (`main` → prod, `develop` → staging). Combine with **OIDC** and least-privilege IAM per environment.

---

### 24.8 Advanced (Q31–Q35)

**Q31. What is a matrix strategy?**

**Answer:** `strategy.matrix` defines **dimensions** (e.g. `node-version: [18, 20]` × `os: [ubuntu, windows]`). GitHub **fans out** one job **instance per combination**, each with its own `matrix` context. Use **`fail-fast`** to stop siblings on first failure. Good for **compatibility testing**; avoid huge matrices (cost and time).

**Q32. What is `id-token` permission for?**

**Answer:** It allows the workflow to request a **JWT** from GitHub’s OIDC provider. Cloud **login actions** (AWS, Azure, GCP) exchange that token for **short-lived cloud credentials**. Without `id-token: write`, OIDC-based login **fails**. Some other features (e.g. **npm provenance**, certain **Sigstore** flows) also need this permission.

**Q33. What is a reusable workflow?**

**Answer:** A workflow that declares `on: workflow_call` and exposes **inputs** and optional **secrets**. A **caller** workflow invokes it with a job that uses `uses:` (not `runs-on` on that job). Example:

```yaml
jobs:
  ci:
    uses: my-org/shared-pipelines/.github/workflows/python-ci.yml@v1
    with:
      python-version: "3.12"
    secrets: inherit
```

This centralizes **org-wide** standards. Callers must **pass secrets** explicitly or use `secrets: inherit` where policy allows.

**Q34. Why separate CI and CD workflows?**

**Answer:** **Different triggers and risk:** CI should run on **every PR** with minimal permissions. CD should run on **merge to main**, **tags**, or **manual** approval with **deploy** credentials. Splitting avoids giving every PR workflow access to production secrets, keeps **blast radius** smaller, and makes **audit trails** clearer (test vs deploy).

**Q35. What is branch protection?**

**Answer:** Branch **rules** (e.g. on `main`): require **PRs**, **reviews**, **required status checks** (CI jobs must pass), **signed commits**, **linear history**, etc. Prevents direct pushes of untested code and enforces team policy. **Admins** can be allowed to bypass (discouraged for regulated teams).

---

### 24.9 Example: multi-service / monorepo workflows (Q36–Q40)

These answers describe a common pattern when a repository has **multiple deployable services** (e.g. separate APIs or frontends). Rename jobs to match your repo.

**Q36. Why have a dedicated job that tests one service (e.g. a “backend API” package)?**

**Answer:** To get a **clear signal** when that service breaks without waiting for the whole monorepo test suite. It speeds up **feedback**, keeps logs **scoped**, and lets you set **required checks** per area. Often paired with **`paths:`** so that job only runs when that folder changes (optional optimization).

**Q37. Why use a “docker-smoke” (or similar) job?**

**Answer:** Building an image proves **Dockerfile**, **context paths**, and **multi-stage** steps work in a **clean** environment (like CI), catching “works on my machine” issues **before** deploy. It is cheaper than a full integration test and does not require cloud credentials if you only `docker build`.

**Q38. Why might one service have extra scaling or ingress configuration in deploy?**

**Answer:** **Load and exposure differ:** a public edge API may need **higher CPU/memory**, **more replicas**, **ingress/TLS**, and **rate limits**; a worker or internal service might run **minimal replicas** and no public ingress. Configure **per service** in your platform (K8s HPA, Cloud Run concurrency, Container Apps scale rules, etc.).

**Q39. Why use `github.sha` as a deployment tag?**

**Answer:** The commit SHA is **immutable** and **globally unique** for that repo state, so the running image is **traceable** to an exact commit (audits, incident response). For rollbacks you redeploy a **previous SHA**. Alternatives: **semver** tags for human releases, or **digest** pinning for maximum immutability.

**Q40. Why separate deploy workflows for different services?**

**Answer:** **Independent lifecycle:** different **`paths:`** triggers, **schedules**, and **approvers** per service. **Blast radius:** a bad deploy does not block every service. **Credentials:** each workflow can use **narrower** permissions and **environment** secrets only where needed.

---

## Quick decision guide

1. **What triggers CI?** → Usually `pull_request` + `push` to main branches; add `paths:` if monorepo is large.
2. **One job or many?** → Split for parallelism (test vs lint vs integration); use `needs` when order matters.
3. **How to deploy?** → Prefer OIDC + platform CLI or infrastructure-as-code; avoid long-lived keys in GitHub.
4. **How to configure targets?** → Repository/Environment **variables** for non-secrets; **secrets** for credentials; optional **Environments** with approvers for production.

This guide is intentionally **generic**. Adapt names, branches, and cloud steps to your organization’s standards.
