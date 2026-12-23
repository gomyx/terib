# goral

goral checks Kubernetes manifests for images referenced by the `latest` tag or with `imagePullPolicy` left unset on mutable tags.

## Why
A `latest` image may differ between nodes, so pods in one Deployment run different code. Rollbacks also stop working because the old tag points at the new image. Immutable tags or digests fix both.

## Install
```sh
npm install -g goral
```

## Usage
```sh
goral k8s/
goral --require-digest rendered.yaml
```
```javascript
import { mutableImages } from "goral";

const report = await mutableImages("k8s");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps goral easy to wire into scripts. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `goral k8s/` that catches the mistake shows:
```
k8s/worker.yaml:21  image registry.local/worker:latest; pods may run different builds
```

## Options
| Flag | What it does |
|---|---|
| `--require-digest` | demand @sha256 digests |
| `--mutable LIST` | tag names treated as mutable (default latest,main,dev) |
| `--json` | output findings as JSON |

## In CI
Running goral in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Because it only parses the files, goral gives the same answer on a laptop and on a build server.
```yaml
goral:
  stage: test
  script:
    - goral k8s/
```

## Configuration
Defaults can live in a `.goralrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "require_digest": true,
  "json": true
}
```

## Limits
It does not query registries. Tags like v1 that someone keeps re-pushing are only caught with --mutable.
