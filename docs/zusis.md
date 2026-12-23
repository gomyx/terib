# zusis

zusis is a linter that checks Python type stubs (`.pyi` files) for functions whose signatures differ from the runtime module.

## Why
Stubs drift when the library adds a parameter or renames one. Type checkers then reject correct calls or accept wrong ones. The check imports the module and compares signatures with the stub.

## Install
```sh
pipx install zusis
```

## Usage
```sh
zusis stubs/ --module mylib
zusis --module mylib.client stubs/mylib/client.pyi
```
```python
from zusis import stub_drift

for f in stub_drift("stubs"):
    print(f"{f.path}:{f.line} {f.message}")
```
Problems make zusis exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `zusis stubs/ --module mylib` reports:
```
stubs/mylib/client.pyi:12  Client.send has no "timeout" parameter; runtime signature has one
```

## Options
| Flag | What it does |
|---|---|
| `--module NAME` | module to import and compare |
| `--json` | output findings as JSON |
| `--private` | also compare underscore names |

## In CI
zusis is quick enough to run on every push, and it only reads files, so it never changes what it audits. zusis works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: zusis
  run: zusis stubs/ --module mylib
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zusis]`, so local runs and CI use the same settings.
```toml
[tool.zusis]
module = "mylib"
json = true
private = true
```

## Limits
It needs the module importable in the same environment.
