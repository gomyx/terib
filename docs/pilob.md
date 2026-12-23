# pilob

pilob audits container images for files larger than a threshold that were added and then deleted in a later layer.

## Why
Deleting a file in a later RUN does not shrink the image, because the earlier layer still holds it. Build caches and downloaded archives often stay in images this way. The audit shows the wasted bytes per layer.

## Install
```sh
go install github.com/pilob-dev/pilob/cmd/pilob@latest
```

## Usage
```sh
pilob app:latest
pilob --min-size 10MB registry.example.test/web:1.4
```
```go
findings, err := pilob.WastedLayers("app:latest")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When pilob detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `pilob app:latest` meets this mistake, the report reads:
```
layer 4 (RUN wget ...): /tmp/node-v20.tar.xz 42 MB, deleted in layer 6
```

## Options
| Flag | What it does |
|---|---|
| `--min-size SIZE` | ignore files smaller than this |
| `--archive FILE` | read an image saved with docker save |
| `--json` | emit JSON |

## In CI
Because it only parses the files, pilob gives the same answer on a laptop and on a build server. A first run of pilob on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
pilob:
  stage: test
  script:
    - pilob app:latest
```

## Configuration
Defaults can live in a `.pilob.toml` file at the repository root, which pilob reads before parsing flags.
```toml
min_size = "10MB"
json = true
```

## Limits
It needs the image locally or as an archive. Squashed images show no waste by design.
