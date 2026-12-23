# zekam

zekam is a linter that checks Markdown files for heading levels that skip, such as `#` followed by `###`.

## Why
Skipped levels break the document outline used by screen readers and table of contents tools. The page looks fine visually, so the mistake survives review. The check reports each jump.

## Install
```sh
pipx install zekam
```

## Usage
```sh
zekam docs/
zekam --first-level 2 README.md
```
```python
from pathlib import Path
from zekam import skipped_levels

problems = list(skipped_levels(Path("docs")))
print(len(problems), "problems")
```
Problems make zekam exit with 1, and the summary line at the end counts them by rule. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `zekam docs/` reports:
```
docs/setup.md:33  heading level jumps from 1 to 3
```

## Options
| Flag | What it does |
|---|---|
| `--first-level N` | expected level of the first heading |
| `--json` | output findings as JSON |
| `--fix` | lower deep headings to close the gap |

## In CI
A first run of zekam on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Running zekam in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
zekam:
  stage: test
  script:
    - zekam docs/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zekam]`, so local runs and CI use the same settings.
```toml
[tool.zekam]
first_level = 2
json = true
fix = true
```

## Limits
Headings inside HTML blocks are not parsed.
