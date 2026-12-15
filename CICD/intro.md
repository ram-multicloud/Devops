# GitHub Actions: Introduction and YAML Guide

## 1. What is GitHub Actions?

GitHub Actions is GitHub's built-in automation tool. It runs tasks when something happens in your repository, such as a push or a pull request. It is mostly used for **CI/CD**:

- **CI (Continuous Integration):** build and test every change
- **CD (Continuous Delivery / Deployment):** release the tested code

```mermaid
flowchart LR
    D[Developer] -->|git push| R[GitHub repository]
    R -->|event| W[Workflow]
    W --> B[Build] --> T[Test] --> P[Deploy]
```

## 2. Core components

| Component | Meaning |
|---|---|
| Workflow | The automated process, defined in one YAML file |
| Event | What starts the workflow |
| Job | A group of steps that run on the same runner |
| Step | One task: a shell command (`run`) or an action (`uses`) |
| Action | A reusable piece of automation |
| Runner | The machine that runs a job |

```mermaid
flowchart TD
    E[Event: push] --> W[Workflow]
    W --> J1[Job: build]
    W --> J2[Job: lint]
    J1 --> S1[Step: checkout]
    S1 --> S2[Step: install]
    S2 --> S3[Step: test]
```

Jobs run **in parallel** by default. Steps inside a job run **in order**.

## 3. Where workflow files go

```text
my-project/
└── .github/
    └── workflows/
        ├── ci.yml
        └── deploy.yml
```

## 4. YAML basics

```yaml
# This is a comment
name: my-app            # key: value
version: "1.0"          # quotes keep it as text
enabled: true           # boolean

branches:               # list
  - main
  - develop

ports: [80, 443]        # list, short form

server:                 # nested object
  host: localhost
  port: 80

script: |               # multi-line text
  echo "line 1"
  echo "line 2"
```

Rules:

1. Indent with **spaces**, never tabs.
2. Keep indentation consistent (2 spaces is usual).
3. Put a space after `:` and after `-`.
4. Keys and values are case-sensitive.

## 5. Workflow file structure

```yaml
name: CI                      # 1. name shown in the Actions tab

on:                           # 2. events
  push:
    branches: [main]

jobs:                         # 3. jobs
  build:                      #    job ID
    runs-on: ubuntu-latest    # 4. runner
    steps:                    # 5. steps
      - name: Get the code
        uses: actions/checkout@v7

      - name: Run a command
        run: echo "Building..."
```

```mermaid
flowchart TD
    N[name] --> O[on] --> J[jobs] --> R[runs-on] --> S[steps] --> U[uses / run]
```

## 6. Examples

### Example 1: Hello World

File: `.github/workflows/hello.yml`

```yaml
name: Hello World

on:
  push:
  workflow_dispatch:        # adds a manual "Run workflow" button

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        run: echo "Hello, ${{ github.actor }}!"

      - name: Show details
        run: |
          echo "Repository: ${{ github.repository }}"
          echo "Branch: ${{ github.ref_name }}"
          date
```

The manual button appears once the file is on the default branch.

### Example 2: Node.js CI with a matrix

Needs a Node project with `package.json` and `package-lock.json`.

```yaml
name: Node CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [22, 24]
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - run: npm ci
      - run: npm test
```

```mermaid
flowchart LR
    P[push / PR] --> A[test on Node 22]
    P --> B[test on Node 24]
```

### Example 3: Jobs that depend on each other

`needs` sets the order. Each job gets a fresh runner, so files are passed as **artifacts**.

```yaml
name: Build Test Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: |
          mkdir dist
          echo "<h1>Build ${{ github.run_number }}</h1>" > dist/index.html
      - uses: actions/upload-artifact@v7
        with:
          name: website
          path: dist/

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: website
      - run: grep "Build" index.html

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy step goes here"
```

```mermaid
flowchart LR
    B[build] -->|artifact| T[test] --> D[deploy]
```

### Example 4: Deploy an HTML page to Apache on EC2

Repository contains `index.html`. The server already has Apache installed.

Add these under **Settings > Secrets and variables > Actions**:

| Secret | Value |
|---|---|
| `EC2_HOST` | Public IP or DNS name |
| `EC2_USER` | `ubuntu` |
| `EC2_SSH_KEY` | Contents of the private key |
| `EC2_KNOWN_HOSTS` | Output of `ssh-keyscan <EC2_HOST>`, after checking the fingerprint |

```yaml
name: Deploy to EC2

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Set up SSH
        env:
          SSH_KEY: ${{ secrets.EC2_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.EC2_KNOWN_HOSTS }}
        run: |
          mkdir -p ~/.ssh
          echo "$SSH_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          echo "$KNOWN_HOSTS" > ~/.ssh/known_hosts

      - name: Copy and publish
        env:
          TARGET: ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}
        run: |
          scp -i ~/.ssh/deploy_key index.html "$TARGET:/tmp/index.html"
          ssh -i ~/.ssh/deploy_key "$TARGET" "sudo cp /tmp/index.html /var/www/html/index.html"
```

```mermaid
sequenceDiagram
    participant Dev
    participant GH as GitHub
    participant R as Runner
    participant EC2
    Dev->>GH: git push
    GH->>R: Start workflow
    R->>GH: Checkout code
    R->>EC2: Copy index.html over SSH
    R->>EC2: Move into /var/www/html
```

The server's security group must allow SSH from the runner. GitHub-hosted runner IPs change, so for real projects use AWS Systems Manager or a self-hosted runner instead of opening port 22 to everyone.

This updates one server only. With an Auto Scaling group, build a new AMI or use AWS CodeDeploy.

## 7. Common events

| Event | Runs when |
|---|---|
| `push` | Commits or tags are pushed |
| `pull_request` | A pull request is opened or updated |
| `workflow_dispatch` | You start it manually |
| `schedule` | A cron time is reached (UTC by default) |
| `release` | A release is created, published, etc. |

```yaml
on:
  schedule:
    - cron: "30 0 * * *"    # 00:30 UTC = 06:00 IST, daily
```

## 8. Useful syntax

| Syntax | Purpose | Example |
|---|---|---|
| `env` | Environment variables | `env: { APP_ENV: prod }` |
| `secrets` | Hidden values | `${{ secrets.API_KEY }}` |
| `if` | Conditional run | `if: github.ref == 'refs/heads/main'` |
| `needs` | Job order | `needs: [build, test]` |
| `with` | Inputs to an action | `with: { node-version: 24 }` |

## 9. Running and debugging

1. Commit the YAML file and push.
2. Open the repository's **Actions** tab.
3. Select the run, then a job, then a step to read its log.

| Problem | Check |
|---|---|
| Workflow does not appear | File is in `.github/workflows/` and ends in `.yml` or `.yaml` |
| YAML error | Indentation and tabs |
| Workflow did not start | Branch filter under `on` |
| Permission denied | `permissions` block, secrets, SSH key |

## 10. Good practices

- Never write passwords or keys in the YAML file.
- Give `GITHUB_TOKEN` only the permissions needed, for example `permissions: { contents: read }`.
- Pin third-party actions to a full commit SHA.
