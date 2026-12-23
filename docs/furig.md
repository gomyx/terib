# furig

furig audits systemd services for missing hardening options like `NoNewPrivileges` and `ProtectSystem`.

## Why
Services run with wide access by default. A few lines of hardening limit the damage if the app is compromised. The audit scores each unit and lists missing settings.

## Install
```sh
python -m pip install --user furig
```

## Usage
```sh
furig /etc/systemd/system/myapp.service
furig --min-score 6 units/
```
```python
from pathlib import Path
from furig import hardening

problems = list(hardening(Path("/etc/systemd/system/myapp.service")))
print(len(problems), "problems")
```
A non-zero exit from furig means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `furig /etc/systemd/system/myapp.service` on a tree with this mistake prints a line like:
```
myapp.service: NoNewPrivileges, ProtectSystem, PrivateTmp not set (score 2/10)
```

## Options
| Flag | What it does |
|---|---|
| `--min-score N` | fail when the score is below this |
| `--json` | output findings as JSON |
| `--explain` | describe each setting |

## In CI
Running furig in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. A first run of furig on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: furig
      name: furig
      entry: furig /etc/systemd/system/myapp.service
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.furig]`, so local runs and CI use the same settings.
```toml
[tool.furig]
min_score = 6
json = true
explain = true
```

## Limits
Some settings break certain apps, so test before applying.
