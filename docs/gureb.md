# gureb

gureb checks Python packages for modules that import each other in a cycle.

## Why
Import cycles cause `ImportError` or half-initialised modules depending on import order. Tests pass in one order and fail in another. The check prints each cycle with the import lines.

## Install
```sh
pip install gureb
```

## Usage
```sh
gureb src/myapp
gureb --max-length 3 src/
```
```python
import gureb

report = gureb.import_cycles("src/myapp")
if report.findings:
    raise SystemExit(report.summary())
```
gureb exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `gureb src/myapp` meets this mistake, the report reads:
```
cycle: myapp.models -> myapp.services.billing -> myapp.models (models.py:4, billing.py:2)
```

## Options
| Flag | What it does |
|---|---|
| `--max-length N` | only report cycles up to this length |
| `--type-checking-ok` | ignore imports under TYPE_CHECKING |
| `--json` | output findings as JSON |

## In CI
Point gureb at a single file while editing, or at the repository root in CI to audit everything at once. Running gureb in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: gureb
      name: gureb
      entry: gureb src/myapp
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.gureb]`, so local runs and CI use the same settings.
```toml
[tool.gureb]
max_length = 3
type_checking_ok = true
json = true
```

## Limits
Imports inside functions are reported separately because they often break cycles on purpose.
