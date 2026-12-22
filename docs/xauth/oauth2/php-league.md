# PHP SDK (`oauth2-xauthconnect`)

OAuth 2.0 / OIDC provider for [`league/oauth2-client`](https://github.com/thephpleague/oauth2-client) integrating PHP applications with `xauthd`.

- **Repository:** [newlandpe/oauth2-xauthconnect](https://github.com/newlandpe/oauth2-xauthconnect)
- **Packagist:** `newlandpe/oauth2-xauthconnect`
- **Requirement:** `guzzlehttp/guzzle >= 8.2`

## Installation

```bash
composer require newlandpe/oauth2-xauthconnect
```

## Initialization

### Method 1: OIDC Discovery (Recommended)

`issuer` must be reachable from the PHP server:

```php
$provider = new Newlandpe\XAuthConnect\OAuth2\Client\Provider\XAuthConnect([
    'clientId'     => 'your-client-id',
    'clientSecret' => 'your-client-secret',
    'redirectUri'  => 'https://your-app.example.com/callback',
    'issuer'       => 'https://auth.example.com',
]);
```

### Method 2: Manual Endpoint Overrides

Override any individual URL when discovery is unreachable or differs internally:

- `baseAuthorizationUrl`
- `baseAccessTokenUrl`
- `resourceOwnerDetailsUrl`
- `introspectUrl`
- `revokeUrl`
- `jwksUrl`

## Authorization & Token Exchange

```php
// 1. Redirect user
if (!isset($_GET['code'])) {
    $url = $provider->getAuthorizationUrl([
        'scope' => ['openid', 'profile', 'economy:balance'],
    ]);
    $_SESSION['oauth2state'] = $provider->getState();
    $_SESSION['oauth2pkceCode'] = $provider->getPkceCode();
    $_SESSION['oauth2nonce'] = $provider->getNonce();

    header('Location: ' . $url);
    exit;
}

// 2. Verify state
if (empty($_GET['state']) || !isset($_SESSION['oauth2state']) || $_GET['state'] !== $_SESSION['oauth2state']) {
    unset($_SESSION['oauth2state']);
    exit('Invalid state');
}

// 3. Exchange code (restore PKCE verifier and nonce!)
$provider->setPkceCode($_SESSION['oauth2pkceCode']);
unset($_SESSION['oauth2pkceCode']);

$accessToken = $provider->getAccessToken('authorization_code', [
    'code' => $_GET['code'],
]);

// 4. Fetch user profile & custom scopes
$user = $provider->getResourceOwner($accessToken);
echo $user->getId();
echo $user->getNickname();
echo $user->getScope('economy:balance');
```

## Introspection & Revocation

```php
$info = $provider->introspectToken($accessToken->getToken());
if ($info['active']) {
    echo 'Expires at: ' . date('Y-m-d H:i:s', $info['exp']);
}

$provider->revokeToken($accessToken->getToken());
$provider->revokeToken($accessToken->getRefreshToken());
```

!!! tip "Refresh token rotation"
    When using `getAccessToken('refresh_token', ['refresh_token' => ...])`, `xauthd` invalidates the old refresh token immediately. Always persist the new `$newToken->getRefreshToken()`.
