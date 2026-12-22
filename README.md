# NewLand Games Documentation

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

1. Fork this repository and create a branch.
2. Add or edit Markdown files inside `docs/`.
3. Update `nav` in `mkdocs.yml` if you add new pages.
4. Open a pull request.

## License

Documentation content is licensed under [CC0 1.0 Universal](LICENSE).
