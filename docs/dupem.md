# dupem

dupem checks gettext `.po` files for fuzzy entries and entries with untranslated strings.

## Why
Fuzzy entries are skipped by `msgfmt`, so the source text shows instead. They are often left after updating sources. The check lists counts and lines per file.

## Install
```sh
pip install dupem
```

## Usage
```sh
dupem locale/
dupem --fail-fuzzy locale/de/LC_MESSAGES/django.po
```
```python
import dupem

report = dupem.fuzzy_entries("locale")
if report.findings:
    raise SystemExit(report.summary())
```
Problems make dupem exit with 1, and the summary line at the end counts them by rule. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `dupem locale/` reports:
```
locale/de/LC_MESSAGES/django.po:312  fuzzy entry "Delete account" will not be used
```

## Options
| Flag | What it does |
|---|---|
| `--fail-fuzzy` | exit with 1 on any fuzzy entry |
| `--json` | output findings as JSON |
| `--threshold PERCENT` | minimum translated share |

## In CI
Running dupem in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. A first run of dupem on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: dupem
      name: dupem
      entry: dupem locale/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dupem]`, so local runs and CI use the same settings.
```toml
[tool.dupem]
fail_fuzzy = true
json = true
```

## Limits
Obsolete entries marked with #~ are ignored.
