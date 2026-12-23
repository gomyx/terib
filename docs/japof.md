# japof

japof finds log lines in a file whose timestamps go backwards.

## Why
Out-of-order timestamps point at clock steps, buffered writers or merged logs, and they break tools that assume time only moves forward.

## Install
```sh
pip install ./japof
```

## Usage
```sh
japof app.log
japof --format '%Y-%m-%dT%H:%M:%S' --tolerance 2s app.log
```
```python
from japof import regressions
for r in regressions('app.log'):
    print(r.lineno, r.delta)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
app.log:88412  timestamp 12:04:09.120 is 3.2 s earlier than line 88411
```

## Options
| Flag | Function |
|---|---|
| `--format FMT` | strptime format of the timestamp |
| `--tolerance DUR` | ignore steps smaller than this |
| `--first N` | stop after N findings |

Without a format it tries ISO 8601, syslog and common web server layouts.

## Limits
Lines without a parsable timestamp are skipped and counted, never treated as a regression.
