# pepor

pepor audits web servers for TLS and HTTP redirects that send `http` traffic to a different host than expected.

## Why
A redirect from `http://example.test` to `https://www.example.test` and then back again doubles latency and confuses HSTS. Misconfigured load balancers cause these loops. The audit traces the first hops for each entry URL.

## Install
```sh
go install github.com/pepor-dev/pepor/cmd/pepor@latest
```

## Usage
```sh
pepor example.test
pepor --hosts hosts.txt
```
```go
findings, err := pepor.RedirectTargets("example.test")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make pepor exit with 1, and the summary line at the end counts them by rule. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `pepor example.test` meets this mistake, the report reads:
```
http://example.test -> https://www.example.test -> https://example.test (2 hops, host flips)
```

## Options
| Flag | What it does |
|---|---|
| `--hosts FILE` | list of hosts to check |
| `--json` | output findings as JSON |
| `--expect HOST` | the final host you want |

## In CI
pepor needs no network access and no running services, which makes it safe for locked-down build agents. pepor works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: pepor
      name: pepor
      entry: pepor example.test
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.pepor.toml` file at the repository root, which pepor reads before parsing flags.
```toml
hosts = "hosts.txt"
json = true
```

## Limits
It follows up to five hops and checks only GET requests.
