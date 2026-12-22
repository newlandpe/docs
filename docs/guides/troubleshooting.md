# Troubleshooting

Quick symptom → cause → fix guide across the NewLand Games stack.

## XAuth Ecosystem

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `xauthd` panics immediately on startup | Missing `[web].templates_dir` | Create `templates/` with `login.html` and `consent.html` before starting. |
| Players kicked right after login/register | Unhandled step in `register_chain` / `login_chain` (e.g., default `"captcha"` without a handler) | Remove the step from `xauthd.toml` or install a plugin registering it (keep `auto_complete_unhandled_steps: false` in prod). |
| Players kicked while confirming Telegram 2FA | `XAuth` `session.login-timeout` is shorter than `BindingManager` `2fa-timeout-seconds` | Raise `session.login-timeout` to match or exceed `2fa-timeout-seconds`. |
| Changing `xauthd.*` in `config.yml` has no effect | `/xauth reload` does not reopen the NDJSON-RPC socket | Restart the game server after editing `xauthd.*` settings. |
| `GET /user` misses custom scopes or returns wrong server's data | 3s `FETCH_SCOPES` timeout or overlapping default scope names | Check plugin DB latency (`< 2.5s`), ensure servers omit empty responses, and rename colliding scope keys in `config.yml`. |
| OAuth2 `invalid_grant` on token refresh | Refresh token rotation already consumed the old token | Persist the newly returned `refresh_token` on every refresh response. |
| NamelessMC `composer require` fails | Outdated package name `xauth/oauth2-xauthconnect` in upstream README | Run `composer require newlandpe/oauth2-xauthconnect`. |
| `xauth-java` on PowerNukkitX fails to load classes | Installed Cloudburst JAR (`cn.nukkit`) instead of PNX JAR (`org.powernukkitx`) | Use `XAuth-Nukkit-*.jar` on PowerNukkitX and `XAuth-Cloudburst-*.jar` on Cloudburst Nukkit. |

## Server Plugins

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `BindingManager` drops/duplicates Telegram updates | Multiple servers polling the same bot token | Run polling on **one** server instance per token (e.g., `lobby-1`). |
| `CaptchaLogin` disables itself on startup | Missing PHP `gd` extension or FreeType (`imagettftext`) | Verify with `php -r "var_dump(extension_loaded('gd'), function_exists('imagettftext'));"`, or set `use-freetype: false`. |
| `CaptchaLogin` fails to hook `XAuth` v2 | Imports legacy `Luthfi\XAuth\*` v1 API | Requires XAuth v1.x until ported to `xauth-pmmp` v2.0. |
| `AdvancedInventory` won't load on PMMP 5 | Targets `api: 4.0.0` | Requires PMMP 4.x or an API 5 update. |
| `LoginNotify` sends broken/no Telegram messages | Unsupported HTML tag in `messages.*` template | Stick to `<b>`, `<i>`, `<u>`, `<s>`, `<code>`, `<pre>`, `<a>`. |
| All players appear to share one IP | Missing proxy IP forwarding | Enable `waterdog-fix` and confirm proxy configuration. |

## ChostPulse & Resource Pack

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| ChostPulse badges stay `offline` | Wrong `api_url`, KV write limit reached (Cloudflare free tier), or stale timeout exceeded | Check `debug: true`, verify `api_url` ends with `/api/heartbeat`, and consider increasing `interval` to `120`–`180`s on Cloudflare free tier. |
| Embedded badge ID changed after config reset | Regenerated `sk_live_` token produces a new `srv_pub_` hash | Restore backed-up `token` from `plugin_data/ChostPulse/config.yml`. |
| Bedrock README badge doesn't update immediately | GitHub Camo proxy caching | Expected behavior — Camo caches regardless of `cacheSeconds=0`. |
| `newland-rp` rank badges render solid white/tinted | Missing `§f` / `&f` prefix before glyph | Prefix every badge/emoji with `§f` (or `&f`). |
| Players still see old `newland-rp` textures | Bedrock client cache | Bump `version` in `manifest.json` and rebuild. |
