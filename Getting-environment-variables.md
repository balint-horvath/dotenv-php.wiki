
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

