# kiker

kiker validates Packer templates for builders that reference variables never declared.

## Why
Packer HCL fails fast on unknown variables, but JSON templates and partial runs do not. Teams converting old JSON templates end up with mixed names. The check finds every undeclared reference.

## Install
```sh
python -m pip install --user kiker
```

## Usage
```sh
kiker image.pkr.hcl
kiker packer/
```
```python
from kiker import undeclared_vars

for f in undeclared_vars("packer"):
    print(f"{f.path}:{f.line} {f.message}")
```
kiker returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `kiker image.pkr.hcl` meets this mistake, the report reads:
```
ubuntu.pkr.hcl:31  var.instance_typ is not declared (did you mean var.instance_type?)
```

## Options
| Flag | What it does |
|---|---|
| `--var-file FILE` | variables file to load |
| `--json` | output findings as JSON |
| `--legacy` | parse old JSON templates |

## In CI
Most teams run kiker as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Running kiker in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: kiker
  run: kiker image.pkr.hcl
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.kiker]`, so local runs and CI use the same settings.
```toml
[tool.kiker]
json = true
legacy = true
```

## Limits
Plugins are not loaded, so source-specific fields are not validated.
