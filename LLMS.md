# Effect v4 documentation — LLM entry point

This folder is a generated, LLM-ready copy of the Effect v4 documentation.
Do **not** load everything (~4 MB generated; `generated/content/` alone is
~1.3 MB). Route instead:

1. **`generated/CATALOG.md`** — topic index (title + description per page).
   Find the relevant topic, then open only that file.
2. **`generated/manifest.json`** — machine-readable index: per-file title,
   description, headings + anchors, code-block count, word count, and a
   sha256 of the upstream source. Use it to locate topics/sections
   programmatically instead of grepping prose.
3. **Idiomatic Effect code** (services, `Effect.gen`/`Effect.fn`, layers,
   errors, schema basics) — start with **`generated/effect/LLMS.md`**, the
   Effect repo's own curated digest, then the example it links to under
   `generated/effect/ai-docs/src/`.
4. **Deep topics** — `generated/effect/guides/SCHEMA.md` (248 KB, read in
   chunks), `CONFIG.md`, `HTTPAPI.md`, `ARBITRARY.md`, `MCP.md`, `OPTIC.md`.
5. **Website guides** — `generated/content/<topic>/<page>.md` mirrors
   `website/apps/web/src/content/docs/v4/`. Each file's header comment cites
   its exact source path and commit. See `generated/PROVENANCE.md`.

Notes:

- Content is verbatim upstream documentation (MDX converted to Markdown by
  `scripts/build.mjs`); code examples are unmodified.
- Links between pages are relative `.md` links with anchors. Links to the
  API reference (`/docs/v4/api/...`) remain absolute site URLs — that
  reference is not mirrored here.
- Regenerate with `node scripts/build.mjs` from the repo root; never edit
  `generated/` by hand.
