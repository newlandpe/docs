# NamelessMC Integration (`namelessmc-xauthconnect-module`)

Adds **"Login with XAuthConnect"** authentication and account linking to NamelessMC v2.2.3+ forums.

- **Repository:** [newlandpe/namelessmc-xauthconnect-module](https://github.com/newlandpe/namelessmc-xauthconnect-module)

!!! warning "Outdated Composer package name in upstream README"
    The module's README currently instructs running `composer require xauth/oauth2-xauthconnect`. Use the current Packagist package **`newlandpe/oauth2-xauthconnect`** instead.

## Requirements

- NamelessMC `>= 2.2.3`
- Composer package `newlandpe/oauth2-xauthconnect` (installed in NamelessMC root; verify PHP version compatibility with `guzzlehttp/guzzle >= 8.2`)
- Active `xauthd` server with a registered OAuth2 client

## Installation

1. In your NamelessMC root directory:
   ```bash
   composer require newlandpe/oauth2-xauthconnect
   ```
2. Copy the contents of `upload/` from the module repository into your NamelessMC root directory.
3. In the NamelessMC Admin Panel, go to **Modules** → install and enable **XAuthConnect Integration**.
4. Go to **Integrations → XAuthConnect**, enter **Client ID**, **Client Secret**, and **Issuer URL** (`[web].issuer_url` from `xauthd.toml`), and copy the displayed **Redirect URI**.
5. Register that exact Redirect URI in `xauthd`:
   ```bash
   ./xauth-core admin create-oauth-client \
     --name "NamelessMC Forum" \
     --redirect-uri "https://forum.example.com/..."
   ```

## Troubleshooting

- **Module missing in Admin Panel:** Confirm files from `upload/` were merged into the NamelessMC web root (not nested inside an extra `upload/` folder).
- **OAuth2 errors:** Verify Issuer URL, Client ID/Secret, and exact Redirect URI match on both sides; inspect NamelessMC error logs.
