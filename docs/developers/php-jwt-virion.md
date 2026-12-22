# `php-jwt-virion`

Thin PocketMine-MP Virion (v3.1) wrapper around `firebase/php-jwt`. Composer resolves `firebase/php-jwt` at build time so security updates are not frozen inside the virion repo.

- **Repository:** [newlandpe/php-jwt-virion](https://github.com/newlandpe/php-jwt-virion)
- **License:** CSSM-ULv2 (underlying `firebase/php-jwt`: 3-Clause BSD)

## Installation (`.poggit.yml`)

```yaml
projects:
  YourPluginName:
    path: ""
    libs:
      - src: newlandpe/php-jwt-virion/php-jwt-virion
        version: ^0.1
```

Do **not** require `firebase/php-jwt` directly in your plugin's `composer.json` when using virion injection.

## Usage

```php
use Newlandpe\PhpJwtVirion\Exception\JwtException;
use Newlandpe\PhpJwtVirion\JwtHelper;

$helper = new JwtHelper("your-256-bit-secret");

$jwt = $helper->encode([
    "iss" => "your-plugin",
    "aud" => "your-server",
    "exp" => time() + 3600,
]);

try {
    $decoded = $helper->decode($jwt);
} catch (JwtException $e) {
    echo "Failed to decode JWT: " . $e->getMessage();
}
```
