# LanguageManager

Centralized PocketMine-MP localization plugin built on [`libLanguage`](../developers/lib-language.md). Stores per-player locale preferences and provides a global fallback translation scope for any plugin using `libLanguage` (without requiring a hard plugin dependency).

- **Repository:** [newlandpe/LanguageManager](https://github.com/newlandpe/LanguageManager)
- **Requirements:** PocketMine-MP API `5.0.0` (bundles `libLanguage`)

## Configuration

`plugin_data/LanguageManager/config.yml`:

```yaml
default-language: en_US
```

Language files live in `plugin_data/LanguageManager/languages/<locale>.yml`. Filenames **must** be valid [Minecraft Bedrock locale codes](https://wiki.bedrock.dev/text/text-intro#vanilla-languages) (for example `en_US.yml`, `uk_UA.yml`, `de_DE.yml`). Invalid filenames log a console warning and are skipped without crashing the server.

## Commands & Permissions

| Command | Permission | Default | Description |
| --- | --- | --- | --- |
| `/setlang <locale>` | `languagemanager.command.setlang` | `true` | Set your preferred language. |
| `/mylang` | `languagemanager.command.mylang` | `true` | Show your current language. |
| `/listlangs` | `languagemanager.command.listlangs` | `true` | List available languages. |
| `/langmanager` | `languagemanager.command.base` | `true` | Base command (required so players can access `help`). |
| `/langmanager help` | `languagemanager.command.help` | `true` | Show help guide. |
| `/langmanager reload` | `languagemanager.command.reload` | `op` | Reload config and language files. |
| `/langmanager setdefault <locale>` | `languagemanager.command.setdefault` | `op` | Change default server language. |
| `/langmanager set <player> <locale>` | `languagemanager.command.set` | `op` | Set another player's language. |

## Integrating from Your Plugin

Plugins using `libLanguage` automatically pick up `LanguageManager`'s `LocaleResolver` via `LanguageHub::getInstance()->getLocaleResolver()` and fall back to global keys when a key is absent from their own scope:

```php
$localeResolver = \Newlandpe\Language\LanguageHub::getInstance()->getLocaleResolver();
$translator = new \Newlandpe\Language\PluginTranslator($this, $languages, $localeResolver, "en_US");
$message = $translator->translateFor($player, "myplugin.welcome", ["player" => $player->getName()]);
```

See [libLanguage](../developers/lib-language.md) for ICU MessageFormat (`plural`, `select`) and directory loading.
