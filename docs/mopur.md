# mopur

mopur checks DNS records for dangling CNAMEs that point at deleted cloud resources.

## Why
A CNAME to a removed storage bucket or app host can be claimed by someone else. They then serve content on your domain. The check resolves each target and flags common takeover signs.

## Install
```sh
go install codeberg.org/mopur/mopur@latest
```

## Usage
```sh
mopur example.com
mopur --zone-file zones/example.com.zone
```
```go
findings, err := mopur.DanglingCnames("example.com")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps mopur easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `mopur example.com` that catches the mistake shows:
```
assets.example.com CNAME old-bucket.s3.amazonaws.com -> NoSuchBucket
```

## Options
| Flag | What it does |
|---|---|
| `--zone-file FILE` | records to check |
| `--json` | output findings as JSON |
| `--concurrency N` | parallel lookups |

## In CI
A first run of mopur on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. mopur needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: mopur
  run: mopur example.com
```

## Configuration
Defaults can live in a `.mopur.toml` file at the repository root, which mopur reads before parsing flags.
```toml
zone_file = "zones/example.com.zone"
json = true
```

## Limits
Only run it on domains you own. Provider signatures cover common platforms.
