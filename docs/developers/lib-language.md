# `libLanguage` Virion

Pure-PHP localization abstraction for PocketMine-MP and Axolotl-PM plugins with built-in ICU MessageFormat (no `ext-intl` required).

- **Repository:** [newlandpe/libLanguage](https://github.com/newlandpe/libLanguage)

## Installation (`.poggit.yml`)

```yaml
projects:
  MyPlugin:
    path: ""
    type: plugin
    libs:
      - src: newlandpe/libLanguage/libLanguage
        version: ^0.2
```

## Quick Usage

```php
use Newlandpe\Language\LanguageLoader;
use Newlandpe\Language\PluginTranslator;

$this->saveResource("languages/en_US.yml");
$this->saveResource("languages/uk_UA.yml");

$languages = LanguageLoader::loadFromDirectory($this->getDataFolder() . "languages");
$translator = new PluginTranslator(
    $this,
    $languages,
    null,     // DefaultLocaleResolver (Player::getLocale())
    "en_US"   // Fallback locale
);

$message = $translator->translateFor($sender, "item.plural", ["count" => $itemCount]);
```

Alternatively, load and construct in one step:

```php
$translator = PluginTranslator::fromDirectory($this, $this->getDataFolder() . "languages");
```

## Message Formatting

Supports dot-notation keys, legacy `%key%` placeholders, and pure-PHP ICU MessageFormat (`{arg}`, `plural`, `select`):

```yaml
# en_US.yml
item:
  count: "You have %count% items."
  plural: "{count, plural, one{You have # item.} other{You have # items.}}"

# uk_UA.yml (CLDR Slavic plural forms: one / few / many / other)
item:
  plural: "{count, plural, one{У вас # предмет.} few{У вас # предмети.} many{У вас # предметів.} other{У вас # предмета.}}"
```

## Key Classes (`Newlandpe\Language`)

- `PluginTranslator` — `translateFor(?CommandSender, $key, $args)`, `translate($locale, $key, $args, ?CommandSender)`, `getLocales()`, `hasLocale()`, `getDefaultLocale()`, `hasTranslation()`.
- `LanguageLoader` — `loadFromDirectory($directory)` loads `.yml`, `.yaml`, and `.json` files (locale derived from filename).
- `LocaleResolverInterface` / `DefaultLocaleResolver` — resolves a `Player`'s locale string.
- `LocaleProvider` — shares one resolver across translators (used by [`LanguageManager`](../plugins/language-manager.md) via `LanguageHub`).
- `Language` — data class holding `locale` and raw `translations`.
