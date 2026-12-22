# `xauthd` CLI Reference

The `xauth-core` binary provides daemon lifecycle, migration, config validation, and administrative commands.

```text
Usage: xauth-core <COMMAND>

Commands:
  start         Starts the XAuth Core Daemon (NDJSON-RPC and Web servers)
  migrate       Manually applies database migrations
  config-check  Checks the xauthd.toml configuration for errors
  admin         Administrative commands
  help          Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version
```

## Core Commands

### `start`

Starts both the NDJSON-RPC TCP server (`network.rpc_address`) and the Axum HTTP server (`network.web_address`).

```bash
# Foreground (recommended under systemd / Docker)
xauth-core start

# Detached background process (writes xauthd.out and xauthd.err)
xauth-core start -d
```

### `migrate`

Applies pending SeaORM database migrations manually against `[database].url`:

```bash
xauth-core migrate
```

### `config-check`

Validates `xauthd.toml` syntax and settings without starting network listeners:

```bash
xauth-core config-check
```

## Administrative Commands (`admin`)

Password resets, account unbans, and OAuth client creation are handled centrally on the `xauthd` host — not from game server plugins.

### `admin reset-password`

Resets a player's password directly in the central database:

```bash
xauth-core admin reset-password <USERNAME> <NEW_PASSWORD>
```

### `admin unban`

Removes a ban/lockout on a player account:

```bash
xauth-core admin unban <USERNAME>
```

### `admin create-oauth-client`

Registers a new OAuth 2.0 / OIDC client in the database:

```bash
xauth-core admin create-oauth-client --name <NAME> --redirect-uri <URI>
```

Example:

```bash
xauth-core admin create-oauth-client \
  --name "Discord Role Bot" \
  --redirect-uri "https://bot.example.com/xauth/callback"
```

Store the generated `client_id` and `client_secret` securely — game plugins and web apps authenticate with them at `POST /token`, `POST /introspect`, and `POST /revoke`.
