# `xauthd` Installation & Deployment

`xauthd` (`xauth-core`) is the centralized Rust authentication daemon and OAuth 2.0 / OIDC server for XAuth v2.

## Prerequisites

- Rust toolchain (if building from source) **or** Docker / Docker Compose
- Writable directory for `xauthd.toml`, `templates/`, `public/` (optional), and the SQLite file (if using SQLite)
- PostgreSQL or MySQL recommended for multi-server networks or high registration traffic

## Quick Build

```bash
cp xauthd.example.toml xauthd.toml
mkdir -p templates public
cargo build --release
```

The release binary is created at `target/release/xauth-core`.

For development runs:

```bash
cargo run -- start
```

## Deployment Options

### Option A: Systemd (Recommended for VPS / Bare Metal)

1. Build the release binary (`cargo build --release`).
2. Place `xauth-core`, `xauthd.toml`, `templates/`, and `public/` in a dedicated directory (for example `/opt/xauthd/`).
3. Copy the repository's `xauthd.service` template to `/etc/systemd/system/xauthd.service` and adjust paths and service user.
4. Start and enable the service:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now xauthd
   ```
5. Follow logs:
   ```bash
   journalctl -u xauthd -f
   ```

### Option B: Docker Compose

1. Create `xauthd.toml` from `xauthd.example.toml` and prepare `templates/` (and optional `public/`).
2. Start the stack:
   ```bash
   docker-compose up -d
   ```
3. Inspect logs:
   ```bash
   docker-compose logs -f
   ```

### Option C: Detached Daemon Flag (`-d`)

If you are not using `systemd` or Docker, detach the process directly:

```bash
./xauth-core start -d
```

Standard output and errors are written to `xauthd.out` and `xauthd.err` in the current working directory.

## First-Run Verification

1. Validate configuration syntax:
   ```bash
   ./xauth-core config-check
   ```
2. Apply migrations (when managing schema explicitly):
   ```bash
   ./xauth-core migrate
   ```
3. Verify the HTTP OIDC discovery endpoint responds:
   ```bash
   curl http://127.0.0.1:8080/.well-known/openid-configuration
   ```

## Important Startup Notes

- **`templates_dir` must exist:** `xauthd` panics on startup if `[web].templates_dir` is missing. Ensure `templates/login.html` and `templates/consent.html` are present.
- **RSA signing key:** If `[jwt].rsa_private_key_path` does not exist yet, `xauthd` automatically generates an RSA private key on startup. Back up this file and share it across replicas in [Cluster Mode](clustering.md).
- **Network exposure:** Bind `network.rpc_address` to `127.0.0.1:50052` or a private interface, set `network.rpc_secret`, and put `network.web_address` behind an HTTPS reverse proxy (Nginx / Caddy / Traefik) for production OAuth 2.0 / OIDC.
