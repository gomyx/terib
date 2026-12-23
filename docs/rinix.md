# rinix

rinix is a linter that detects images in Markdown and HTML docs without alt text.

## Why
Missing alt text makes images invisible to screen reader users. It also hurts search for docs sites. The check lists each image and its file.

## Install
```sh
python -m pip install --user rinix
```

## Usage
```sh
rinix docs/
rinix --decorative-class deco site/
```
```python
from rinix import missing_alt

for f in missing_alt("docs"):
    print(f"{f.path}:{f.line} {f.message}")
```
When rinix detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `rinix docs/` meets this mistake, the report reads:
```
docs/tour.md:12  ![](img/dashboard.png) has empty alt text
```

## Options
| Flag | What it does |
|---|---|
| `--decorative-class NAME` | accept images with this class and empty alt |
| `--json` | output findings as JSON |
| `--min-length N` | flag alt text shorter than N characters |

## In CI
Running rinix in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Most teams run rinix as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: rinix
      name: rinix
      entry: rinix docs/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.rinix]`, so local runs and CI use the same settings.
```toml
[tool.rinix]
decorative_class = "deco"
json = true
```

## Limits
It cannot judge whether alt text is useful, only whether it is there.
