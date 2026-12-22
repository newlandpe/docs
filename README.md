# NewLand Games Documentation

[![Deploy MkDocs](https://github.com/newlandpe/docs/actions/workflows/mkdocs.yml/badge.svg)](https://github.com/newlandpe/docs/actions/workflows/mkdocs.yml)

Unified documentation for all [NewLand Games](https://github.com/newlandpe) open-source plugins, libraries, and tools, built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

This repository replaces the archived `newlandpe/xauth-docs` and `newlandpe/nextjs-xauth-site` repositories.

## Local Development

Install MkDocs and plugins:

```bash
pip install mkdocs-material \
            mkdocs-git-revision-date-localized-plugin \
            mkdocs-git-committers-plugin-2
```

Run the local preview server:

```bash
mkdocs serve
```

Build the static site:

```bash
mkdocs build
```

## Contributing

To contribute to the documentation, please follow these steps:

1. Fork this repository
2. Create a new branch (`git checkout -b docs/your-new-article`)
3. Create a new `.md` file inside the `docs/` directory
4. Add a reference to your new article in the `nav` section of `mkdocs.yml`
5. Commit and push your changes
6. Open a Pull Request

Your contributions are greatly appreciated!

## License

The content of this documentation is licensed under the CC0 1.0 Universal. See the [LICENSE](LICENSE) file for details.
