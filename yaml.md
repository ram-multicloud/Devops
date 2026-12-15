# How to Write YAML: Syntax, Data Types and Conditions

YAML ("YAML Ain't Markup Language") is a human-readable format used mainly for configuration files, such as Docker Compose, Kubernetes, GitHub Actions and Ansible. Files end in `.yaml` or `.yml`.

---

## 1. Basic Rules

| Rule | Detail |
|---|---|
| Indentation | Use **spaces**, never tabs. Two spaces per level is common. |
| Case | Keys are case-sensitive: `Name` and `name` are different. |
| Key-value | Put a space after the colon: `key: value` |
| Lists | Start each item with a dash and a space: `- item` |
| Comments | Start with `#`. There are no block comments. |
| Documents | `---` starts a new document, `...` optionally ends one. |
| Duplicate keys | Not allowed in the same mapping. |

```yaml
# A simple YAML file
app:
  name: my-service
  version: "1.0.0"
  ports:
    - 8080
    - 8443
```

---

## 2. Data Types

YAML has three structures: **scalars** (single values), **sequences** (lists) and **mappings** (key-value pairs).

### 2.1 Strings

```yaml
plain: Hello World
double_quoted: "Line one\nLine two"    # escape sequences work
single_quoted: 'C:\new\folder'         # backslashes stay as typed
apostrophe: 'It''s fine'               # double the quote to escape it
```

**Quote a string when it:**
- looks like another type (`"true"`, `"123"`, `"null"`, `"1.0"`)
- contains `: ` or ` #`
- starts with a special character such as `* & ! { [ > | % @`
- has leading or trailing spaces

### 2.2 Multi-line strings

```yaml
# Literal (|): keeps line breaks
script: |
  echo "first"
  echo "second"

# Folded (>): joins lines with spaces
description: >
  This long sentence is written
  on two lines but read as one.
```

| Indicator | Trailing newline |
|---|---|
| `\|` or `>` | Keeps one |
| `\|-` or `>-` | Removes all |
| `\|+` or `>+` | Keeps all |

### 2.3 Numbers

```yaml
integer: 42
negative: -7
float: 3.14
scientific: 1.2e+5
hexadecimal: 0x1A
octal: 0o17          # YAML 1.2 (YAML 1.1 parsers use 017)
infinity: .inf
not_a_number: .nan
```

### 2.4 Booleans

```yaml
enabled: true
debug: false
```

> **Warning:** YAML 1.1 parsers (including Python's PyYAML) also read `yes`, `no`, `on` and `off` as booleans. So the country code `NO` becomes `false`. Use only `true` and `false` for booleans, and quote the others: `country: "NO"`.

### 2.5 Null

```yaml
a: null
b: ~
c:          # empty value is also null
d: ""       # this is an empty string, NOT null
```

### 2.6 Dates and times

```yaml
date: 2026-12-15
datetime: 2026-12-15T06:04:00+05:30
as_text: "2026-12-15"    # quote to keep it a string
```

Date detection depends on the parser.

### 2.7 Lists (sequences)

```yaml
# Block style
fruits:
  - apple
  - banana

# Inline (flow) style
colors: [red, green, blue]

# List of objects
users:
  - name: Asha
    role: admin
  - name: Ravi
    role: viewer

# Nested list
matrix:
  - [1, 2]
  - [3, 4]
```

### 2.8 Mappings (objects)

```yaml
# Block style
database:
  host: localhost
  port: 5432
  credentials:
    username: app_user
    password: ${DB_PASSWORD}   # plain text unless your tool substitutes it

# Inline style
point: {x: 10, y: 20}
```

### 2.9 Forcing a type with tags

```yaml
text_number: !!str 123
whole_number: !!int "42"
decimal: !!float 5
```

---

## 3. Reusing Values: Anchors and Aliases

`&` names a block, `*` reuses it, and `<<:` merges a mapping into another.

```yaml
defaults: &defaults
  timeout: 30
  retries: 3

development:
  <<: *defaults
  host: dev.example.com

production:
  <<: *defaults
  host: example.com
  retries: 5          # overrides the default
```

The merge key `<<` comes from YAML 1.1. Many parsers support it, but not all.

---

## 4. Conditions

**YAML itself has no `if`, `else` or loops.** It only describes data. Conditions are features of the tool that reads the file, so the syntax differs from tool to tool.

### 4.1 GitHub Actions (`if`)

```yaml
on: push

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy
        run: echo "Deploying"

      - name: Report failure
        if: failure()
        run: echo "Something failed"

      - name: Run unless cancelled
        if: ${{ !cancelled() }}
        run: echo "Done"
```

Wrap the expression in `${{ }}` when it starts with `!`, because YAML treats `!` as a tag.

### 4.2 GitLab CI (`rules`)

```yaml
deploy_job:
  script:
    - echo "Deploying"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: on_success
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: manual
    - when: never        # the "else" case
```

Rules are checked from top to bottom, and the first match wins.

### 4.3 Ansible (`when`)

```yaml
- name: Install Apache on Debian systems
  ansible.builtin.apt:
    name: apache2
    state: present
  when: ansible_facts['os_family'] == "Debian"

- name: Multiple conditions (all must be true)
  ansible.builtin.debug:
    msg: "Ready"
  when:
    - env == "production"
    - replicas | int > 1

- name: OR condition
  ansible.builtin.debug:
    msg: "Non-production"
  when: env == "dev" or env == "test"
```

### 4.4 Helm templates (`if / else`)

Helm processes the template first and produces YAML from it.

```yaml
# templates/deployment.yaml (excerpt)
spec:
  {{- if eq .Values.env "production" }}
  replicas: 3
  {{- else }}
  replicas: 1
  {{- end }}
```

### 4.5 Common operators

| Meaning | GitHub Actions | Ansible | Helm |
|---|---|---|---|
| Equal | `==` | `==` | `eq a b` |
| Not equal | `!=` | `!=` | `ne a b` |
| And | `&&` | `and` | `and a b` |
| Or | `\|\|` | `or` | `or a b` |
| Not | `!` | `not` | `not a` |

---

## 5. Common Mistakes

```yaml
# Wrong
name:John                 # no space after colon
message: Error: failed    # unquoted ": "
version: 1.10             # read as the number 1.1

# Right
name: John
message: "Error: failed"
version: "1.10"
```

---

## 6. Validate Your File

```bash
# Lint for syntax and style
pip install yamllint
yamllint config.yaml

# Quick parse check (needs PyYAML)
python -c "import yaml; list(yaml.safe_load_all(open('config.yaml')))"
```

In Python, use `safe_load` rather than `load` for files you don't trust.

---

## 7. Quick Checklist

- [ ] Spaces only, consistent indentation
- [ ] Space after every `:` and `-`
- [ ] Ambiguous strings are quoted
- [ ] `true` / `false` used for booleans
- [ ] Condition syntax matches the tool you're using
- [ ] File passes a linter
