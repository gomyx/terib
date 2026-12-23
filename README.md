# terib

terib: point it at your TLS certificates, get a list of not before findings, nothing more.

terib - not before for TLS certificates, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

It is easy to assume this is solved. It is not: PEM bundles can hold certificates in any order, but servers expect leaf first, while the subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/terib
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m terib sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 4 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
terib [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
terib [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
terib [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
terib [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- main: work in progress.

## Docs files

- https://raw.githubusercontent.com/gomyx/terib/main/docs/goral.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/gureb.md
- https://raw.githubusercontent.com/fehoz/ceqap/main/docs/pekur.md
- https://raw.githubusercontent.com/fehoz/pahow/main/docs/rateb.md
- https://raw.githubusercontent.com/fehoz/vajaw/main/docs/zudop.md
