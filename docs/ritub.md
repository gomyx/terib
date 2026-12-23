# ritub

ritub reports JSON files with duplicate keys in the same object.

## Why
Most parsers keep the last value without warning, so a duplicated key in a config means one of the two settings never took effect.

## Install
```sh
pip install ./ritub
```

## Usage
```sh
ritub config/*.json
ritub --first-wins app.json
```
```python
from ritub import duplicate_keys
print(duplicate_keys('app.json'))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
app.json:18:5  key "timeout" repeats (first at 6:5); last value 30 wins
```

## Options
| Flag | Function |
|---|---|
| `--first-wins` | state which value a first-wins parser would use |
| `--paths` | print JSON pointer paths for each duplicate |
| `--jsonc` | allow comments and trailing commas |

Line and column numbers point at the second occurrence, which is the one most parsers keep.

## Limits
Duplicate keys inside arrays of objects are reported per array element.
