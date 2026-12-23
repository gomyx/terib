# pitib

pitib checks Markdown files for external links that return errors or redirect to a different domain.

## Why
Links rot as projects move and companies rename products. A link that now redirects to a domain parking page looks fine in the source. The check fetches each URL and reports dead ones.

## Install
```sh
pipx install pitib
```

## Usage
```sh
pitib docs/
pitib --concurrency 4 --skip localhost README.md
```
```python
from pitib import dead_external

for f in dead_external("docs"):
    print(f"{f.path}:{f.line} {f.message}")
```
pitib exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `pitib docs/` reports:
```
docs/faq.md:41  https://old-wiki.example.org/setup returns 404
```

## Options
| Flag | What it does |
|---|---|
| `--concurrency N` | parallel requests |
| `--skip HOSTS` | hosts not to fetch |
| `--json` | output findings as JSON |

## In CI
Point pitib at a single file while editing, or at the repository root in CI to audit everything at once. pitib works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: pitib
  run: pitib docs/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.pitib]`, so local runs and CI use the same settings.
```toml
[tool.pitib]
concurrency = 4
skip = "localhost"
json = true
```

## Limits
Sites that block automated requests may show false failures. Results are cached for an hour.
