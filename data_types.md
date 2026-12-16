# YAML Data Types

YAML (YAML Ain't Markup Language) is a human-readable data serialization format used heavily in configuration files (Kubernetes, Docker Compose, GitHub Actions, Ansible, etc.). This guide explains the data types YAML supports.

YAML data types fall into three groups:

1. **Scalars**: single values (strings, numbers, booleans, null, dates)
2. **Collections**: sequences (lists) and mappings (dictionaries)
3. **Special features**: anchors, aliases, tags, and multi-line strings

---

## Summary Table of YAML Data Types

| Type | Category | Example | Notes |
|------|----------|---------|-------|
| String | Scalar | `name: Asha`, `"Hello"`, `'Hi'` | Quote when it could be read as another type |
| Integer | Scalar | `42`, `-17`, `0xFF`, `0o14` | Leading zeros may be read as octal |
| Float | Scalar | `3.14`, `6.02e23`, `.inf`, `.nan` | `1.10` becomes `1.1`; quote versions |
| Boolean | Scalar | `true`, `false` | YAML 1.1 also accepts `yes`/`no`/`on`/`off` |
| Null | Scalar | `null`, `~`, *(empty)* | Represents no value |
| Timestamp | Scalar | `2026-12-16`, `2026-12-16T07:03:00Z` | Parser dependent; quote for a string |
| Sequence (list) | Collection | `[a, b]` or `- a` / `- b` | Ordered items |
| Mapping (dict) | Collection | `{a: 1}` or `a: 1` | Key-value pairs |
| Set | Collection | `!!set {a, b}` | Keys with null values |
| Ordered map | Collection | `!!omap [a: 1, b: 2]` | Preserves key order |
| Binary | Scalar (tagged) | `!!binary \| R0lGOD...` | Base64-encoded data |
| Literal block | String style | `key: \|` | Keeps newlines |
| Folded block | String style | `key: >` | Folds newlines into spaces |
| Anchor / alias | Reuse | `&base` / `*base` / `<<: *base` | Avoids repetition |
| Tag | Explicit type | `!!str 123` | Forces a specific type |

---

## 1. Scalars

### Strings

Strings can be written without quotes, with single quotes, or with double quotes.

```yaml
plain: Hello World
single_quoted: 'Hello World'
double_quoted: "Hello World"
```

**Differences between quote styles:**

| Style | Escape sequences | Notes |
|-------|------------------|-------|
| Plain (no quotes) | No | Cannot start with special characters like `@`, `` ` ``, `*`, `&`, `!`, `%`, `#` |
| Single quotes `'...'` | No | Write a literal single quote by doubling it: `'It''s'` |
| Double quotes `"..."` | Yes (`\n`, `\t`, `\"`, `\\`, `\uXXXX`) | Use when you need escape sequences |

```yaml
newline_single: 'line1\nline2'   # literal backslash-n
newline_double: "line1\nline2"   # actual newline
apostrophe: 'It''s fine'
```

**When to quote:** quote strings that could be misread as another type, or that contain special characters such as `:` or `#`.

```yaml
version: "1.0"        # string, not a float
zip_code: "01234"     # keeps the leading zero
answer: "yes"         # string, not a boolean (in YAML 1.1)
message: "Note: this has a colon"
```

### Multi-line Strings

**Literal block (`|`)**: preserves newlines exactly.

```yaml
poem: |
  Roses are red,
  Violets are blue.
```
Result: `"Roses are red,\nViolets are blue.\n"`

**Folded block (`>`)**: folds newlines into spaces (blank lines become newlines).

```yaml
description: >
  This is a long sentence
  that will be folded into
  a single line.
```
Result: `"This is a long sentence that will be folded into a single line.\n"`

**Chomping indicators** control trailing newlines:

| Indicator | Meaning |
|-----------|---------|
| `|` / `>` | Clip: keep a single trailing newline (default) |
| `|-` / `>-` | Strip: remove all trailing newlines |
| `|+` / `>+` | Keep: preserve all trailing newlines |

```yaml
stripped: |-
  no trailing newline
kept: |+
  keeps extra newlines

```

### Integers

```yaml
decimal: 42
negative: -17
octal: 0o14        # YAML 1.2 (0o prefix); 014 in YAML 1.1
hexadecimal: 0xFF
binary: 0b1010     # YAML 1.1 only
with_underscores: 1_000_000   # YAML 1.1 only
```

### Floating-point Numbers

```yaml
float: 3.14
negative_float: -0.5
exponent: 6.02e23
infinity: .inf
negative_infinity: -.inf
not_a_number: .nan
```

### Booleans

```yaml
enabled: true
disabled: false
```

**Version differences:**

- **YAML 1.2** (current): only `true` and `false` (case variants like `True`, `TRUE`) are booleans.
- **YAML 1.1** (still used by many parsers, e.g., PyYAML): also treats `yes`, `no`, `on`, `off`, `y`, `n` as booleans.

This causes the well-known "Norway problem": `country: NO` may be parsed as `false` in YAML 1.1. Quote it: `country: "NO"`.

### Null

```yaml
empty: null
tilde: ~
blank:          # also null (value omitted)
```

### Dates and Timestamps

```yaml
date: 2026-12-16
datetime: 2026-12-16T07:03:00Z
datetime_offset: 2026-12-16T07:03:00+05:30
```

Whether these become native date objects or plain strings depends on the parser. Quote the value if you want to guarantee a string.

---

## 2. Collections

### Sequences (Lists)

**Block style** uses a dash and a space:

```yaml
fruits:
  - apple
  - banana
  - cherry
```

**Flow style** uses square brackets:

```yaml
fruits: [apple, banana, cherry]
```

**Nested sequences:**

```yaml
matrix:
  - [1, 2, 3]
  - [4, 5, 6]
```

```yaml
- - a
  - b
- - c
  - d
```

### Mappings (Dictionaries / Objects)

**Block style** uses `key: value`:

```yaml
person:
  name: Asha
  age: 30
  city: Hyderabad
```

**Flow style** uses curly braces:

```yaml
person: { name: Asha, age: 30, city: Hyderabad }
```

**Complex keys** (rare) use `?`:

```yaml
? [a, b]
: value for a list key
```

### Combining Collections

Lists of mappings and mappings containing lists are very common:

```yaml
servers:
  - name: web-1
    ip: 10.0.0.1
    roles: [frontend, cache]
  - name: db-1
    ip: 10.0.0.2
    roles: [database]
```

### Sets

Sets use the `!!set` tag. Keys map to null:

```yaml
unique_items: !!set
  ? apple
  ? banana
  ? cherry
```

### Ordered Mappings

```yaml
ordered: !!omap
  - first: 1
  - second: 2
  - third: 3
```

---

## 3. Anchors, Aliases, and Merge Keys

Reuse data and avoid repetition.

- `&name` defines an **anchor**
- `*name` creates an **alias** (reference)
- `<<: *name` **merges** a mapping (a common extension, not part of the core spec)

```yaml
defaults: &defaults
  adapter: postgres
  host: localhost

development:
  <<: *defaults
  database: dev_db

production:
  <<: *defaults
  host: prod.example.com   # overrides the default
  database: prod_db
```

---

## 4. Tags (Explicit Types)

Tags force a specific type using `!!`:

```yaml
as_string: !!str 123
as_int: !!int "42"
as_float: !!float "3.14"
as_bool: !!bool "true"
as_null: !!null ""
binary_data: !!binary |
  R0lGODlhDAAMAIQAAP//9/X17unp5WZmZgAAAOfn515eXvPz7Y6OjuDg4J+fn5
```

Common tags:

| Tag | Type |
|-----|------|
| `!!str` | String |
| `!!int` | Integer |
| `!!float` | Floating-point number |
| `!!bool` | Boolean |
| `!!null` | Null |
| `!!seq` | Sequence |
| `!!map` | Mapping |
| `!!set` | Set |
| `!!omap` | Ordered mapping |
| `!!binary` | Base64-encoded binary data |
| `!!timestamp` | Date/time |

> **Security note:** Language-specific tags (e.g., `!!python/object`) can execute arbitrary code when loaded with unsafe loaders. Always use safe loaders (e.g., `yaml.safe_load` in Python) for untrusted input.

---

## 5. Comments and Documents

```yaml
# This is a comment
key: value   # inline comment
```

Multiple documents in one file are separated by `---` (start) and optionally `...` (end):

```yaml
---
document: one
---
document: two
...
```

---

## 6. Type Inference Cheat Sheet

YAML infers types from how a value is written:

| Value | Inferred type |
|-------|---------------|
| `hello` | string |
| `"42"` | string |
| `42` | integer |
| `3.14` | float |
| `true` / `false` | boolean |
| `null` / `~` / *(empty)* | null |
| `2026-12-16` | date (parser dependent) |
| `[1, 2]` | sequence |
| `{a: 1}` | mapping |

---

## 7. Common Pitfalls

1. **Indentation matters.** Use spaces only; tabs are not allowed for indentation.
2. **Unquoted special values.** `yes`, `no`, `on`, `off`, `NO` (YAML 1.1) may become booleans. Quote them.
3. **Version-like numbers.** `version: 1.10` becomes the float `1.1`. Use `"1.10"`.
4. **Leading zeros.** `0123` may be parsed as octal. Quote it.
5. **Colons in strings.** `time: 12:30` may be parsed as a sexagesimal number in YAML 1.1. Quote it.
6. **Missing space after colon or dash.** `key:value` is a single string; `key: value` is a mapping.

---

## 8. Complete Example

```yaml
---
# Application configuration
app:
  name: "My App"
  version: "2.1.0"
  debug: false
  max_connections: 100
  timeout: 30.5
  launch_date: 2026-12-16
  owner: null

  features:
    - login
    - dashboard
    - reports

  database: &db
    host: localhost
    port: 5432

  replica:
    <<: *db
    host: replica.local

  welcome_message: |
    Welcome!
    Thanks for using the app.

  summary: >
    A long description that
    is folded into one line.
```

---

## Quick Reference

| Category | Types |
|----------|-------|
| Scalars | string, integer, float, boolean, null, timestamp |
| Collections | sequence (list), mapping (dictionary), set, ordered map |
| Features | anchors (`&`), aliases (`*`), merge (`<<`), tags (`!!`), block scalars (`|`, `>`) |
