# Usage (Instance)

## Class

**Namespace**: `\BalintHorvath\DotEnv\`

**Class**: `DotEnv`

```php
new \BalintHorvath\DotEnv\DotEnv($path)
```

## Properties
- `(string)` **path**: Directory of .env file or full path to your ini file. (default: `../../../`)
- `(bool)` **setEnvironmentVariables**: If it's `true`, variables will be available via environment (`$_ENV`, `getenv()`), otherwise (if `false`) they'll be available only via the DotEnv as object or array (`$dotenv->` `$dotenv[]`). (default: `true`)
- `(bool)` **processSections**: If it's `true`, variables will be organized under sections (`$dotenv->section` `$dotenv[section]`), otherwise sections will have no matter. (default: `true`)
- `(bool)` **scannerMode**: If it's `INI_SCANNER_TYPED`, values `0`/`off`/`"false"`/`false` will become `bool` `false`, values `1`/`on`/`"true"`/`true` will become `bool` `true`. Can either be `INI_SCANNER_NORMAL` or `INI_SCANNER_RAW`. If `INI_SCANNER_RAW` is supplied, then option values will not be parsed. 
(*See [PHP Manual: parse_ini_file](http://php.net/manual/en/function.parse-ini-file.php) and [PHP Manual: Predefined Constants](http://php.net/manual/en/filesystem.constants.php) for more.*)
(default: `INI_SCANNER_TYPED`)

## Example
```php

define('APP_DIR', dirname(__FILE__) . '/');

require 'vendor/autoload.php';

$dotenv = new \BalintHorvath\DotEnv\DotEnv(APP_DIR);

```