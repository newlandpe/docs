# Authentication Flows (`[auth_flow]`)

`xauthd` executes authentication as a stateless **state machine** tracked via signed JWT `flow_token` values. You can reorder or extend authentication steps in `xauthd.toml` without recompiling the daemon.

```toml
[auth_flow]
register_chain = ["captcha", "register"]
login_chain = ["password", "totp"]
max_attempts_per_step = 3
```

## Step Types

### Native Steps (Handled by `xauthd`)

| Step ID | Flow | Description |
| --- | --- | --- |
| `register` | `register_chain` | Creates the account and hashes the password (Bcrypt / Argon2id). |
| `password` | `login_chain` | Verifies the player's password against the stored hash. |
| `totp` | `login_chain` | Verifies a TOTP 2FA code. Enforced for all players when `[totp].required = true`. |

### Delegated Steps (Handled by Game Plugins)

Any step name that is not built into `xauthd` (for example `captcha` or `binding_manager_2fa`) is automatically delegated to the game server plugin:

```mermaid
sequenceDiagram
    participant P as Player
    participant G as Game Plugin
    participant D as xauthd

    G->>D: ProcessAuthStep(step_type="password", input_data=...)
    D-->>G: next_action="require_binding_manager_2fa", flow_token=...
    G->>G: Lookup registered AuthenticationStep("binding_manager_2fa")
    G->>P: Prompt player (e.g. Telegram button / captcha map)
    P-->>G: Completes challenge
    G->>D: ProcessAuthStep(step_type="binding_manager_2fa_complete", flow_token=...)
    D-->>G: success=true, session_token=...
```

When the step finishes on the game server, the plugin sends `{step_name}_complete` back to `xauthd` using the same `flow_token`.

## Unhandled Custom Steps

If `xauthd.toml` includes a custom step that has no handler registered on a game server, the plugin's `xauthd.auto_complete_unhandled_steps` setting controls what happens:

| Value | Behavior |
| --- | --- |
| `false` (default, safer) | Kicks the player to prevent bypassing security steps like captcha or 2FA. |
| `true` | Automatically completes the missing step so the player can proceed. |

## Common Chain Configurations

=== "Minimal (Password Only)"
    ```toml
    [auth_flow]
    register_chain = ["register"]
    login_chain = ["password"]
    max_attempts_per_step = 3
    ```

=== "With TOTP 2FA"
    ```toml
    [totp]
    required = false

    [auth_flow]
    register_chain = ["register"]
    login_chain = ["password", "totp"]
    max_attempts_per_step = 3
    ```

=== "With Telegram 2FA (BindingManager)"
    ```toml
    [auth_flow]
    register_chain = ["register"]
    login_chain = ["password", "binding_manager_2fa"]
    max_attempts_per_step = 3
    ```
    Ensure `session.login-timeout` in `plugin_data/XAuth/config.yml` is at least as long as `2fa-timeout-seconds` in `plugin_data/BindingManager/config.yml`.

## Building Your Own Step

See [Custom Authentication Steps](../developers/custom-steps.md) for complete PHP (`xauth-pmmp`) and Java (`xauth-java`) implementations.
