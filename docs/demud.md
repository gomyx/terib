# demud

demud checks Terraform and CloudFormation tags for required keys like `owner` and `cost-center` missing on taggable resources.

## Why
Untagged resources cannot be billed to a team or cleaned up safely. Finding them later in the cloud console takes days. The check reads infra code and lists taggable resources without the required keys.

## Install
```sh
pip install demud
```

## Usage
```sh
demud infra/ --require owner,cost-center
demud --cfn template.yaml
```
```python
from demud import missing_tags

for f in missing_tags("infra"):
    print(f"{f.path}:{f.line} {f.message}")
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps demud easy to wire into scripts. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `demud infra/ --require owner,cost-center` reports:
```
infra/storage.tf:14  aws_s3_bucket.exports is missing tags: owner, cost-center
```

## Options
| Flag | What it does |
|---|---|
| `--require LIST` | tag keys every resource needs |
| `--cfn` | read CloudFormation templates instead |
| `--json` | output findings as JSON |

## In CI
demud works well as one step among other linters, because it checks a single thing and says exactly where. A first run of demud on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: demud
  run: demud infra/ --require owner,cost-center
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.demud]`, so local runs and CI use the same settings.
```toml
[tool.demud]
require = "owner,cost-center"
cfn = true
json = true
```

## Limits
Tags added by provider default_tags blocks are merged before the check.
