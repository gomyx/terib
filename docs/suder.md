# suder

suder validates Azure Pipelines YAML for template parameters passed but not declared by the template.

## Why
Azure Pipelines quietly ignores some unknown parameters depending on how the template is called. A typo like `enviroment` then leaves the default in place. The check compares every call with the template's parameter list.

## Install
```sh
pipx install suder
```

## Usage
```sh
suder azure-pipelines.yml
suder --templates templates/ pipelines/
```
```python
import suder

report = suder.undeclared_parameters("azure-pipelines.yml")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps suder easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `suder azure-pipelines.yml` on a project that has the mistake:
```
azure-pipelines.yml:33  parameter "enviroment" is not declared by templates/deploy.yml (did you mean environment?)
```

## Options
| Flag | What it does |
|---|---|
| `--templates DIR` | where to find local templates |
| `--types` | also check parameter value types |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, suder gives the same answer on a laptop and on a build server. Running suder in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: suder
  run: suder azure-pipelines.yml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.suder]`, so local runs and CI use the same settings.
```toml
[tool.suder]
templates = "templates/"
types = true
json = true
```

## Limits
Templates from other repositories are skipped. Runtime expressions are treated as unknown values.
