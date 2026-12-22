# PHP Demo Client (`xauthconnect-php-demo-client`)

Reference web application demonstrating `newlandpe/oauth2-xauthconnect` with a Semantic UI dashboard for authorization, refresh, introspection, revocation, and UserInfo inspection.

- **Repository:** [newlandpe/xauthconnect-php-demo-client](https://github.com/newlandpe/xauthconnect-php-demo-client)

!!! note "Version & port differences from `xauthd` defaults"
    The demo README mentions `PHP 7.4+` and issuer port `8010`. When pairing with current `xauthd` and `newlandpe/oauth2-xauthconnect` (`guzzlehttp/guzzle >= 8.2`), point `issuer` to `xauthd`'s actual `[web].issuer_url` (default port `8080`) and ensure your PHP runtime satisfies Guzzle's requirement. Also verify `$_SESSION['oauth2nonce']` restoration if using OIDC `openid` validation.

## Quick Run

```bash
git clone https://github.com/newlandpe/xauthconnect-php-demo-client.git
cd xauthconnect-php-demo-client
composer require newlandpe/oauth2-xauthconnect
```

Update `client.php`:

```php
$provider = new XAuthConnectProvider([
    'clientId'     => 'your_client_id',
    'clientSecret' => 'your_client_secret',
    'redirectUri'  => 'http://127.0.0.1:8081/client.php',
    'issuer'       => 'http://127.0.0.1:8080',
]);
```

Start the built-in PHP server and visit `http://127.0.0.1:8081/client.php`:

```bash
php -S 127.0.0.1:8081
```

## Common Errors

- **`Invalid state or code_verifier`:** Ensure cookies are enabled, `redirectUri` matches the registered URI verbatim, and the session is preserved across redirects.
- **Refresh failures:** Check whether the refresh token expired, was revoked, or was already consumed by rotation.
