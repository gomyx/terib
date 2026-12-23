# suson

suson checks systemd service files for `ExecStart` paths that are relative or do not exist.

## Why
systemd needs absolute paths in ExecStart, and a wrong path fails only when the service starts. After a package upgrade moves a binary, the service dies on reboot. The check verifies each path.

## Install
```sh
go install github.com/suson-dev/suson/cmd/suson@latest
```

## Usage
```sh
suson /etc/systemd/system/*.service
suson --root /mnt/image units/
```
```go
findings, err := suson.BadExecPaths("/etc/systemd/system")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from suson means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Given a file with the mistake, `suson /etc/systemd/system/*.service` reports:
```
myapp.service:9  ExecStart=/opt/myapp/bin/serve does not exist
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | image root for path checks |
| `--json` | output findings as JSON |
| `--all-exec` | also check ExecStartPre and ExecStop |

## In CI
suson works well as one step among other linters, because it checks a single thing and says exactly where. A first run of suson on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: suson
      name: suson
      entry: suson /etc/systemd/system/*.service
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.suson.toml` file at the repository root, which suson reads before parsing flags.
```toml
root = "/mnt/image"
json = true
all_exec = true
```

## Limits
Paths built from specifiers like %h are expanded with sample values.
