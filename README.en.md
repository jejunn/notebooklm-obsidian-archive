# NotebookLM → Obsidian Archive (English Overview)

[한국어 README](README.md)

A personal-study **macOS Safari userscript** that archives NotebookLM Q&A conversations into Obsidian lecture notes (`<course>/<lecture>강.md`) grouped by page number, and appends later review conversations without overwriting manual edits.

> **Language & scope note:** UI prompts, Korean page parsing (e.g., `23페이지`), UTC+9 timestamps, and detailed documentation (`docs/*.md`) are written for a Korean study workflow. This file provides a concise architectural overview for non-Korean readers.

## Key Capabilities & Design

- **Pure, offline-tested core:** Ingest validation, page extraction, citation cleanup, LaTeX normalization, and Markdown assembly are separated from browser RPC and Obsidian REST I/O, tested with **440 Bun tests** using synthetic fixtures only.
- **Explicit save modes & idempotent vault contract:**
  - **First save:** creates a new note and refuses to overwrite any existing file.
  - **Review append:** appends a new conversation or only unseen turns from an already-archived conversation while preserving original frontmatter and user edits. Re-running with no new turns performs zero `PUT` requests.
- **Conservative LaTeX & citation handling:** Uses vendored [markdown-it 14.3.2](src/vendor/markdown-it/README.md) to protect code spans, links, raw URIs, and TeX verbatim blocks. Repairs bounded cases (selected operator entities, single inline `\\text{...}` typos in answers only), recovers after consecutive malformed delimiters, strips unambiguous trailing citation markers, and preserves ambiguous bracketed numbers with post-save line-number notices.
- **Fail-closed safety:** Aborts on incomplete pagination (>400 turns), structural turn errors, unexpected HTTP statuses, or concurrent edits detected on a pre-`PUT` re-read.

## Development

Requires Bun (tested on Bun 1.4.2). No external package installation is needed.

```sh
bun test
bun run tools/generate-test-fixtures.js
bun run build:userscript
```

The built single-file userscript is written to `dist/nbm-archive.user.js`.

## Limitations

- Targets macOS Safari with the [Userscripts](https://github.com/quoid/userscripts) extension and Obsidian's [Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api) plugin over trusted loopback HTTPS (`https://127.0.0.1:27125` by default).
- Relies on undocumented NotebookLM RPC endpoints and fetches a single 400-turn page.
- Not an official NotebookLM or Obsidian tool.

## Documentation & License

Detailed docs (Korean): [README.md](README.md) · [Usage](docs/usage.md) · [HTTPS Setup](docs/https-setup.md) · [Design](docs/design.md) · [Validation](docs/validation.md) · [Changelog](CHANGELOG.md)

Licensed under the [MIT License](LICENSE). Bundled `markdown-it 14.3.2` is also MIT-licensed (`src/vendor/markdown-it/LICENSE`).
