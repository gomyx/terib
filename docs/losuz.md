# losuz

losuz checks WordPress plugins for actions and AJAX handlers missing nonce checks.

## Why
A handler hooked to `wp_ajax_` without `check_ajax_referer` can be triggered by any page the admin visits. This is a common cause of CSRF bugs in plugins. The check lists each handler and its missing check.

## Install
```sh
composer require --dev losuz/losuz
```

## Usage
```sh
losuz wp-content/plugins/myplugin
losuz --nopriv plugin/
```
```php
$report = \Losuz\Checker::missing_nonces("wp-content/plugins/myplugin");
foreach ($report->findings() as $f) {
    echo $f->line(), " ", $f->message(), PHP_EOL;
}
```
losuz exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `losuz wp-content/plugins/myplugin` on a tree with this mistake prints a line like:
```
includes/ajax.php:18  handler for wp_ajax_save_settings has no check_ajax_referer or wp_verify_nonce
```

## Options
| Flag | What it does |
|---|---|
| `--nopriv` | also check wp_ajax_nopriv handlers |
| `--json` | output findings as JSON |
| `--caps` | also flag missing current_user_can checks |

## In CI
Most teams run losuz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Because it only parses the files, losuz gives the same answer on a laptop and on a build server.
```yaml
- name: losuz
  run: losuz wp-content/plugins/myplugin
```

## Configuration
Defaults can live in a `.losuz.toml` file at the repository root, which losuz reads before parsing flags.
```toml
nopriv = true
json = true
caps = true
```

## Limits
Checks done in helper functions are traced one level.
