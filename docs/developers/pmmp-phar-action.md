# `pmmp-phar-action` (GitHub Action)

Builds PocketMine-MP and Axolotl-PM plugin/virion PHARs using existing `.poggit.yml` manifests — a replacement for Poggit-CI builds with integrated PHPStan and Job Summaries.

- **Repository:** [newlandpe/pmmp-phar-action](https://github.com/newlandpe/pmmp-phar-action)

## Minimal Workflow

```yaml
name: Build
on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: newlandpe/pmmp-phar-action@v1
        id: build
      - uses: actions/upload-artifact@v7
        with:
          name: phar
          path: build/*.phar*
```

## Key Action Inputs

| Input | Default | Description |
| --- | --- | --- |
| `path` | `.` | Project directory (used only without `.poggit.yml`) |
| `project` | all | Build a single `.poggit.yml` project |
| `output-dir` | `build` | Directory for `.phar` and `.sha256` files |
| `php-version` | `8.2` | PHP version matching your target server |
| `token` | `github.token` | Token for fetching virions (needed for private repos) |
| `strict` | `false` | Fail on lint warnings |
| `phpstan` | `true` | Run PHPStan pre-shading |
| `phpstan-level` | `5` | Default PHPStan level (when no `phpstan.neon` exists) |
| `phpstan-config` | — | Custom PHPStan config path |
| `phpstan-deps` | — | External plugin deps for PHPStan (`depend`/`softdepend`) |
| `phpstan-timeout` | `600` | Timeout in seconds (`0` disables) |
| `phpstan-fail` | `false` | Fail on PHPStan issues independently of `strict` |
| `pmmp-version` | latest for `api` | Release tag or local PHAR path for PHPStan |
| `pmmp-repo` | `pmmp/PocketMine-MP` | Preset (`pmmp`, `axolotl-pm`) or `owner/repo` |
| `pmmp-cache` | `true` | Cache server PHAR across runs |
| `php-extensions` | — | Extra comma-separated extensions for `setup-php` |

Outputs: `phar`, `phars`, `name`, `version`.

## Composer & `shadeVendor`

- Runtime `require` dependencies are bundled into `vendor/` — your plugin must load `require_once $this->getFile() . "vendor/autoload.php";`.
- Server cores (`pocketmine/pocketmine-mp`, `axolotl-pm/pocketmine-mp`) are excluded from bundling; `ext-*` requirements are skipped (must exist on your server).
- Enable shading in `.poggit.yml` to isolate conflicting vendor packages across plugins:
  ```yaml
  projects:
    MyPlugin:
      path: ""
      shadeVendor: true # or explicit list: [grpc/grpc]
  ```
- **Caveat:** `shadeVendor: true` leaves `google/protobuf` unshaded when `ext-protobuf` is required, skips extension classes/global polyfills, cannot rewrite runtime string class names, and does not rename classes inside `src/`.

## Differences from Poggit-CI

- Fetches virions from GitHub only (`vendor: raw` and `format: composer` are rejected).
- Ignores commit commands (`poggit build` / `poggit skip`). Use workflow triggers or `[skip ci]`.
- No build numbers or Poggit release submission — use GitHub Releases (`softprops/action-gh-release@v2`).
