# fisam

fisam finds nginx server blocks that listen on 443 without an http2 or ssl_protocols setting.

## Why
Defaults differ between nginx versions and distributions, so a block that relies on them behaves differently after an upgrade.

## Install
```sh
pip install ./fisam
```

## Usage
```sh
fisam /etc/nginx
fisam --require-protocols TLSv1.2,TLSv1.3 /etc/nginx
```
```python
from fisam import scan_config
for b in scan_config('/etc/nginx'):
    print(b.file, b.server_name, b.missing)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
/etc/nginx/sites-enabled/api:3  listen 443 ssl without ssl_protocols
```

## Options
| Flag | Function |
|---|---|
| `--require-protocols LIST` | exact protocol list to require |
| `--include-http2` | also require http2 on 443 |
| `--json` | report as JSON |

Include directives are followed relative to the main configuration file.

## Limits
Server blocks generated from templates at runtime are invisible; point it at the rendered configuration.
