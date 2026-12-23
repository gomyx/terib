# numax

numax checks DMARC and DKIM records for syntax errors and policies stuck at `p=none`.

## Why
A DMARC record with a typo is ignored completely. A policy left at `none` after monitoring ends protects nothing. The check validates both records for each domain.

## Install
```sh
go install codeberg.org/numax/numax@latest
```

## Usage
```sh
numax example.com
numax --selectors s1,s2 example.com
```
```go
findings, err := numax.MailAuth("example.com")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from numax means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `numax example.com` that catches the mistake shows:
```
_dmarc.example.com: p=none for 400 days; rua address has no mailto: prefix
```

## Options
| Flag | What it does |
|---|---|
| `--selectors LIST` | DKIM selectors to check |
| `--json` | output findings as JSON |
| `--domains FILE` | list of domains |

## In CI
numax needs no network access and no running services, which makes it safe for locked-down build agents. A first run of numax on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: numax
      name: numax
      entry: numax example.com
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.numax.toml` file at the repository root, which numax reads before parsing flags.
```toml
selectors = "s1,s2"
json = true
```

## Limits
Record age is only known if you keep history with --state.
