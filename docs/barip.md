# barip

barip is a validator that detects JWTs in config and test files that use `alg: none` or never expire.

## Why
A token with no expiry stays valid forever if it leaks. Tokens with `alg: none` are accepted by broken libraries without a signature. The check decodes tokens found in files and reports these problems.

## Install
```sh
go install codeberg.org/barip/barip@latest
```

## Usage
```sh
barip .
barip --include "*.env,*.json" config/
```
```go
findings, err := barip.WeakTokens(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps barip easy to wire into scripts. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `barip .` on a project that has the mistake:
```
config/test.env:4  JWT with no exp claim (sub "service-bot")
```

## Options
| Flag | What it does |
|---|---|
| `--include GLOBS` | files to scan |
| `--json` | output findings as JSON |
| `--max-age DAYS` | flag tokens valid longer than this |

## In CI
barip works well as one step among other linters, because it checks a single thing and says exactly where. Running barip in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: barip
      name: barip
      entry: barip .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.barip.toml` file at the repository root, which barip reads before parsing flags.
```toml
include = "*.env,*.json"
json = true
```

## Limits
Encrypted JWTs cannot be decoded and are skipped.
