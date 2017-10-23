
# Example Environment File (INI) (.env)

```ini
#.env
[API]
apiUser = User
apiKey = Key
```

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

# Getting environment variables

## Object Access

**Usage:**
```php
    $dotenv->{variable}
    $dotenv->{section}->{variable}
```

**Example:**
```php
    $dotenv->API->apiUser
```

```php
    API User: <?=$dotenv->API->apiUser?>
    API Key: <?=$dotenv->API->apiKey?>
```



## ENV Access ($_ENV)

**Usage:**
```php
    $_ENV['{variable}']
    $_ENV['{section}']['{variable}']
```

**Example:**
```php
    $_ENV['API_apiUser']
```
```php
    API User: <?=$_ENV['API_apiUser']?>
    API Key: <?=$_ENV['API_apiKey']?>
```

## ENV Access (getenv)

**Usage:**
```php
    getenv('variable')
    getenv('section_variable')
```

**Example:**
```php
    getenv('API_apiUser')
```
```php
    API User: <?=getenv('API_apiUser')?>
    API Key: <?=getenv('API_apiKey')?>
```

## Array Access

**Usage:**
```php
    $dotenv[{variable}]
    $dotenv[{section}][{variable}]
```

**Example:**
```php
    $dotenv['API']['apiUser']
```
```php
    API User: <?=$dotenv['API']['apiUser']?>
    API Key: <?=$dotenv['API']['apiKey']?>
```
