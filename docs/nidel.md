# nidel

nidel detects crontab entries that use `%` characters without escaping them.

## Why
In crontab, `%` means newline, so `date +%Y-%m-%d` breaks the command. The job then fails with an odd syntax error that does not appear in a shell. The check flags unescaped percent signs.

## Install
```sh
pip install nidel
```

## Usage
```sh
nidel /etc/cron.d/
nidel --fix mycron
```
```python
from pathlib import Path
from nidel import unescaped_percent

problems = list(unescaped_percent(Path("/etc/cron.d")))
print(len(problems), "problems")
```
nidel exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `nidel /etc/cron.d/` on a tree with this mistake prints a line like:
```
/etc/cron.d/reports:4  "%" in "date +%F" is unescaped; cron turns it into a newline
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | escape percent signs |
| `--json` | output findings as JSON |
| `--user NAME` | read a user's crontab |

## In CI
A first run of nidel on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Most teams run nidel as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: nidel
      name: nidel
      entry: nidel /etc/cron.d/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nidel]`, so local runs and CI use the same settings.
```toml
[tool.nidel]
fix = true
json = true
```

## Limits
Percent signs inside scripts called by cron are fine and are not checked.
