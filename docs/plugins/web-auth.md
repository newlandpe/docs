# WebAuth

Web-based registration, login, and account management panel for PocketMine-MP built on `pmmp-webserver`.

- **Repository:** [newlandpe/WebAuth](https://github.com/newlandpe/WebAuth)

!!! danger "Proof-of-Concept — Do NOT Use in Production"
    `WebAuth` is an unmaintained proof-of-concept for educational/local testing only. It exposes plain HTTP without production hardening and may contain security vulnerabilities. For live servers, use **[`xauthd`](../xauth/index.md) + [`BindingManager`](binding-manager.md)**.

## Local Testing Only

- **Requirements:** PocketMine-MP API `5.0.0` + `pmmp-webserver` virion shaded into the build (not listed in `plugin.yml`).
- **Config (`plugin_data/WebAuth/config.yml`):** `host: 0.0.0.0` (prefer `127.0.0.1` for local tests), `port: 8080`.
- **Routes:** `/login`, `/register`, account management (password change, delete account).
- **Commands & Permissions:** `/register <password> <confirm_password>` (`webauth.command.register`, `true`), `/login <password>` (`webauth.command.login`, `true`).
