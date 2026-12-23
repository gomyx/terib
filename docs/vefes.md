# vefes

vefes is a validator that detects GitHub Actions `uses:` references to local actions whose `action.yml` is missing.

## Why
A path like `./.github/actions/setup-node` breaks when the folder is renamed or the file is called `action.yaml` in one place. GitHub reports it only after a run starts. Checking paths locally saves a push-and-wait cycle.

## Install
```sh
cargo install --locked vefes
```

## Usage
```sh
vefes .github/workflows
vefes --root . .github/workflows/ci.yml
```
```rust
let findings = vefes::missing_local_actions(".github/workflows")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
vefes returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `vefes .github/workflows` that catches the mistake shows:
```
ci.yml:17  uses ./.github/actions/setup-toolchain but no action.yml or action.yaml exists there
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | repository root for resolving paths |
| `--inputs` | also check `with:` keys against the action's inputs |
| `--json` | emit findings as JSON |

## In CI
Most teams run vefes as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. A first run of vefes on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: vefes
      name: vefes
      entry: vefes .github/workflows
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.vefes.toml` file at the repository root, which vefes reads before parsing flags.
```toml
root = "."
inputs = true
json = true
```

## Limits
Actions checked out at run time from another path are not resolved. Docker actions are checked only for the metadata file.
