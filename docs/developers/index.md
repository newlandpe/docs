# Developers & Virions

Reusable libraries, PocketMine-MP virions, CI automation, and resource pack tooling maintained by NewLand Games.

| Project | Type | Purpose |
| --- | --- | --- |
| [`libLanguage`](lib-language.md) | PMMP Virion | Pure-PHP localization with ICU MessageFormat (`plural`, `select`) |
| [`libAsyncHttp`](lib-async-http.md) | PMMP Virion | Async HTTP client (`AsyncTask`) + main-thread HTTP/1.1 server |
| [`php-jwt-virion`](php-jwt-virion.md) | PMMP Virion | `firebase/php-jwt` wrapper pulled via Composer at build time |
| [`xauth-captcha`](xauth-captcha.md) | Rust Crate | Dependency-minimal CAPTCHA image generator with 10 bundled fonts |
| [`pmmp-phar-action`](pmmp-phar-action.md) | GitHub Action | Builds PMMP / Axolotl-PM PHARs from `.poggit.yml` with PHPStan |
| [`newland-rp`](newland-rp.md) | Bedrock Pack | Custom rank glyphs (`U+E800`–`U+E812`), emojis, and UI overrides |
