# XAuth Quickstart

This guide connects a single `xauthd` daemon, one game server (`xauth-pmmp` or `xauth-java`), and one OAuth 2.0 / OIDC client from scratch.

## 1. Start `xauthd`

Copy the example config and edit secrets before running:

```bash
cp xauthd.example.toml xauthd.toml
```

Minimal settings to verify in `xauthd.toml`:

```toml
[database]
url = "sqlite://data.sqlite?mode=rwc" # Prefer MySQL/PostgreSQL for multi-server networks

[network]
rpc_address = "127.0.0.1:50052"
rpc_secret = "replace-with-a-strong-random-secret"
web_address = "127.0.0.1:8080"

[web]
templates_dir = "./templates"
issuer_url = "https://auth.example.com" # Or http://localhost:8080 for local testing

[jwt]
secret = "replace-with-a-random-64-char-secret"

[auth_flow]
register_chain = ["register"]
login_chain = ["password"]
```

!!! tip "Start with simple chains"
    `xauthd.example.toml` ships with `register_chain = ["captcha", "register"]` and `login_chain = ["password", "totp"]`. Remove `"captcha"` if you do not have a game-side handler registered yet (otherwise players will be kicked unless `auto_complete_unhandled_steps: true`).

Validate config and start:

```bash
./xauth-core config-check
./xauth-core start
```

## 2. Connect a Game Server

Install the plugin JAR/PHAR (`xauth-pmmp` or `xauth-java`) and configure `xauthd` in `config.yml`:

```yaml
xauthd:
  rpc_address: "127.0.0.1:50052"
  server_id: "lobby-1"
  rpc_secret: "replace-with-a-strong-random-secret"
  auto_login_enabled: true
  auto_complete_unhandled_steps: false
```

- Give every server instance a **unique** `server_id` (e.g., `lobby-1`, `survival-1`).
- Restart the server after editing `xauthd.*` settings (reload does not rebuild the RPC socket).
- **Firewall port `50052`** so only your game servers can reach `xauthd` (see [Daemon Configuration](daemon/configuration.md)).

## 3. Register an OAuth 2.0 Client

Create your first client via `xauthd` CLI:

```bash
./xauth-core admin create-oauth-client \
  --name "My Website" \
  --redirect-uri "https://example.com/auth/callback"
```

Verify OIDC discovery responds:

```bash
curl http://127.0.0.1:8080/.well-known/openid-configuration
```

## 4. Test Login

1. Join the game server with a Minecraft client.
2. Run `/register <password> <password>` (or complete the form if `forms.enabled: true`).
3. Leave and rejoin to verify `auto_login_enabled` validates your cached `sessions.json` token.
4. Optionally test `login_chain = ["password", "totp"]` or add `binding_manager_2fa` with `BindingManager`.

## Next Steps

- [Full `xauthd.toml` Reference](daemon/configuration.md)
- [Game Client Config Reference](clients/config-reference.md)
- [Add Dynamic Scopes (Economy / Ranks / Playtime)](scopes/index.md)
- [Connect a Node.js or PHP Web App](oauth2/overview.md)
