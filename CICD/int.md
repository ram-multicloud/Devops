# CI/CD and GitHub Actions Guide

## 1. What is CI/CD?

**CI/CD** is a way of automatically building, testing and releasing software every time code changes.

| Term | Meaning | In simple words |
|---|---|---|
| **CI: Continuous Integration** | Developers merge code often; each change is built and tested automatically | "Does my change break anything?" |
| **CD: Continuous Delivery** | Every passing change is ready to release; a person approves production | "Ready to ship at the click of a button" |
| **CD: Continuous Deployment** | Every passing change goes to production automatically | "Ships by itself" |

### The pipeline

```
  ◄──────────── CI ────────────►   ◄──────────────── CD ─────────────────►

  [ Code ] ──► [ Build ] ──► [ Test ] ──► [ Package ] ──► [ Staging ] ──► [ Production ]
     ▲                          │                                              │
     │                          ✖ failed: stop and notify                      │
     └──────────────────────── feedback and monitoring ◄───────────────────────┘
```

### Delivery vs Deployment

```
  Continuous Delivery:     Build ─► Test ─► Staging ─► 👤 Approval ─► Production
  Continuous Deployment:   Build ─► Test ─► Staging ───────────────► Production
```

---

## 2. Why use CI/CD?

| Without CI/CD | With CI/CD |
|---|---|
| Manual builds and copying files | Automated and repeatable |
| Bugs found late | Bugs found within minutes |
| Big, risky releases | Small, frequent releases |
| "It works on my machine" | Same clean environment every run |
| Hard to roll back | Versioned builds make rollback easier |

---

## 3. What is GitHub Actions?

**GitHub Actions** is the automation tool built into GitHub. You describe your pipeline in a YAML file inside your repository, and GitHub runs it when something happens, such as a push or a pull request.

Workflow files live here:

```
  my-app/
  ├── .github/
  │   └── workflows/
  │       └── cicd.yml     ← your pipeline
  ├── src/
  └── package.json
```

---

## 4. Core building blocks

| Block | What it is |
|---|---|
| **Workflow** | The whole automation, defined in one YAML file |
| **Event** | What starts it: `push`, `pull_request`, `schedule`, `workflow_dispatch` (manual) |
| **Job** | A group of steps that run on one runner |
| **Step** | A single task: a command (`run`) or an action (`uses`) |
| **Action** | A reusable piece of automation, such as `actions/checkout` |
| **Runner** | The machine that runs a job (GitHub-hosted or self-hosted) |
| **Artifact** | Files saved from a run, such as a build output |
| **Secret** | An encrypted value such as a password or token |

```
  Workflow (cicd.yml)
  │
  ├── Event: push to main
  │
  ├── Job: build-and-test        (Runner 1)
  │     ├── Step 1: checkout code
  │     ├── Step 2: set up Node.js
  │     ├── Step 3: install
  │     └── Step 4: test
  │
  └── Job: deploy                (Runner 2, waits for build-and-test)
        ├── Step 1: download artifact
        └── Step 2: deploy
```

Jobs run **in parallel** by default. Use `needs:` to run them in order. Steps inside a job always run one after another.

---

## 5. How GitHub Actions works

```
  Developer        GitHub                      Runner                 Server / Cloud
      │               │                           │                         │
      │ 1. git push   │                           │                         │
      │ ────────────► │                           │                         │
      │               │ 2. Match event to         │                         │
      │               │    workflow files         │                         │
      │               │ 3. Queue the job ───────► │                         │
      │               │                           │ 4. Run steps            │
      │               │ ◄──── 5. Logs, status ─── │                         │
      │               │                           │ 6. Deploy ────────────► │
      │ ◄─ 7. ✅ / ❌ │                           │                         │
```

---

## 6. Example workflow (Node.js app)

Save as `.github/workflows/cicd.yml`. It assumes your project has a `package-lock.json` and `test` and `build` scripts, with build output in `dist/`.

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v7

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build

      - name: Save build output
        uses: actions/upload-artifact@v7
        with:
          name: app-build
          path: dist/

  deploy:
    needs: build-and-test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Download build output
        uses: actions/download-artifact@v8
        with:
          name: app-build
          path: dist/

      - name: Deploy
        run: echo "Replace this line with your deploy command"
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

### Line by line

| Part | What it does |
|---|---|
| `on:` | Runs on pushes and pull requests to `main` |
| `permissions:` | Limits what the workflow's GitHub token can do |
| `runs-on:` | Picks the runner |
| `npm ci` | Clean install from the lock file |
| `needs:` | Deploy only after tests pass |
| `if:` | Pull requests are tested but not deployed |
| `environment:` | Lets you require approval before production |
| `secrets.` | Reads a secret without writing it in code |

---

## 7. A typical team flow

```
  feature branch
       │
       ▼
  Open Pull Request ──► CI runs (build + test)
       │                     │
       │              ❌ fail ──► fix and push again
       │              ✅ pass
       ▼
  Code review ──► Merge to main ──► CI runs again ──► Approval ──► Deploy
```

---

## 8. Secrets and environments

1. Go to **Repository → Settings → Secrets and variables → Actions** to add a secret.
2. Go to **Settings → Environments** to create `production` and add required reviewers.

Availability of environment protection rules depends on your GitHub plan and whether the repository is public.

---

## 9. Best practices

- Keep pipelines fast; cache dependencies.
- Give the workflow only the permissions it needs.
- Never put passwords in code or YAML.
- For AWS or Azure, prefer **OIDC** (short-lived credentials) over long-lived keys.
- Pin third-party actions to a full commit SHA.
- Protect `main` so that checks must pass before merging.
- Check for newer action versions from time to time.

---

## 10. Other CI/CD tools

| Tool | Note |
|---|---|
| **Jenkins** | Open source, self-hosted, many plugins |
| **GitLab CI/CD** | Built into GitLab |
| **Azure Pipelines** | Part of Azure DevOps |
| **AWS CodePipeline** | AWS-native release pipeline |
| **CircleCI** | Cloud or self-hosted runners |

---

## 11. Quick summary

- **CI** builds and tests every change.
- **CD** gets passing changes to users, with or without manual approval.
- **GitHub Actions** runs this from YAML files in `.github/workflows/`.
- The chain is **Event → Workflow → Jobs → Steps**, executed on **Runners**.
