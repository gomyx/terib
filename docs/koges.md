# koges

koges audits sudoers files for rules that grant `NOPASSWD: ALL` or allow editors and shells.

## Why
`NOPASSWD: ALL` and rules for `vim` or `less` give a full root shell. These rules are often added for automation accounts and never narrowed. The audit explains how each rule can escalate.

## Install
```sh
pipx install koges
```

## Usage
```sh
koges /etc/sudoers
koges /etc/sudoers.d/
```
```python
import koges

report = koges.risky_sudo("/etc/sudoers")
if report.findings:
    raise SystemExit(report.summary())
```
koges returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `koges /etc/sudoers` that catches the mistake shows:
```
/etc/sudoers.d/deploy:1  deploy ALL=(ALL) NOPASSWD: /usr/bin/vim allows a shell escape
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--escapes FILE` | extra programs known to allow shell escapes |
| `--user NAME` | only report rules for one user |

## In CI
koges is quick enough to run on every push, and it only reads files, so it never changes what it audits. koges needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
koges:
  stage: test
  script:
    - koges /etc/sudoers
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.koges]`, so local runs and CI use the same settings.
```toml
[tool.koges]
json = true
```

## Limits
It does not run sudo -l and cannot see LDAP rules.
