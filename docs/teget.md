# teget

teget checks XML sitemaps for URLs that return errors, redirect or carry a noindex tag.

## Why
Sitemaps should list only pages you want indexed. Listing 404s and redirects wastes crawl budget and makes search consoles noisy. The check fetches each URL and reports the bad ones.

## Install
```sh
pipx install teget
```

## Usage
```sh
teget https://example.test/sitemap.xml
teget --concurrency 4 public/sitemap.xml
```
```python
import teget

report = teget.bad_sitemap_urls("https://example.test/sitemap.xml")
if report.findings:
    raise SystemExit(report.summary())
```
When teget detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `teget https://example.test/sitemap.xml` on a project that has the mistake:
```
/blog/old-post  301 -> /blog/new-post; list the final URL instead
```

## Options
| Flag | What it does |
|---|---|
| `--concurrency N` | parallel requests |
| `--json` | output findings as JSON |
| `--noindex` | also fetch pages and check robots meta tags |

## In CI
Running teget in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Because it only parses the files, teget gives the same answer on a laptop and on a build server.
```yaml
teget:
  stage: test
  script:
    - teget https://example.test/sitemap.xml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.teget]`, so local runs and CI use the same settings.
```toml
[tool.teget]
concurrency = 4
json = true
noindex = true
```

## Limits
Large sitemaps take time. Use --sample to check a random subset.
