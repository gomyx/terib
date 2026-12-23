# savik

savik checks Crossplane and Kubernetes CRD manifests for fields not present in the CRD's OpenAPI schema.

## Why
Unknown fields are pruned by the API server without an error. A misspelled `spec.forProvider.region` just disappears, and the resource uses a default. Validating against the schema finds the typo first.

## Install
```sh
go install codeberg.org/savik/savik@latest
```

## Usage
```sh
savik claims/ --crds crds/
savik --crds crds/ rendered.yaml
```
```go
findings, err := savik.UnknownFields("claims")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
savik returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `savik claims/ --crds crds/` meets this mistake, the report reads:
```
claims/db.yaml:12  spec.forProvider.regoin is not in the schema of RDSInstance (pruned on apply)
```

## Options
| Flag | What it does |
|---|---|
| `--crds DIR` | directory of CRD definitions |
| `--json` | output findings as JSON |
| `--preserve-ok` | accept fields under x-kubernetes-preserve-unknown-fields |

## In CI
savik needs no network access and no running services, which makes it safe for locked-down build agents. A first run of savik on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: savik
      name: savik
      entry: savik claims/ --crds crds/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.savik.toml` file at the repository root, which savik reads before parsing flags.
```toml
crds = "crds/"
json = true
preserve_ok = true
```

## Limits
It needs the CRD files locally. Conversion webhooks are not run.
