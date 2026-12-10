# docs-effect

LLM-ready Markdown collection of the **Effect v4** documentation, built
deterministically from two local checkouts:

| Source | What is taken | How |
| --- | --- | --- |
| `../website` (`apps/web/src/content/docs/v4`) | 110 `.mdx` pages + `_assets` | Converted MDX → MD by `scripts/build.mjs` |
| `../effect` | `LLMS.md`, `ai-docs/src/**` (186 files), `packages/effect/*.md` guides | Copied verbatim (already LLM-oriented) |

## Script vs. agents — decision

**Script first, agents only for the layer a script cannot do.**

The bulk conversion is mechanical, not summarisation: 110 files contain
94 `<Aside>`, 99 `<TabItem>`, import lines in 108 files, and code fences
decorated with `twoslash`, `collapse=`, `showLineNumbers=false`, etc.
Doing that with agents would be lossy (paraphrased code), expensive,
non-reproducible, and impossible to diff when upstream changes.
A zero-dependency Node script does it byte-for-byte, validates internal
links/anchors, and emits a machine-readable manifest — every run,
in milliseconds, with `--strict` failing on any warning.

Agents earn their place *on top of* the generated output, for things
that need judgement:

- per-topic "when to use X vs Y" routing notes,
- gap/overlap analysis (e.g. website docs vs. `ai-docs` vs. long guides),
- answering questions from the collection.

If that layer is ever added, it goes in a separate `enrichment/` folder
with citations back to `generated/` files — never by editing `generated/`
or paraphrasing source content into it.

## Layout

```
scripts/build.mjs     converter (Node >= 18, no dependencies)
generated/
  CATALOG.md          topic index over all website pages (start here)
  PROVENANCE.md       source commits, counts, warnings
  manifest.json       per-file title/description/headings/anchors/code/words/sha256
  content/            website v4 docs as .md, mirroring the source tree (+ _assets/)
  effect/
    LLMS.md           effect repo's curated LLM digest (from ai-docs)
    ai-docs/src/      sources behind LLMS.md (.ts examples + index.md, fixtures incl.)
    guides/           SCHEMA.md, CONFIG.md, HTTPAPI.md, ARBITRARY.md, MCP.md, OPTIC.md
LLMS.md               routing instructions for LLM consumers
AGENTS.md             instructions for agents maintaining this repo
```

## Regenerate

```sh
# from docs-effect/ — update the sources first:
#   git -C ../website pull ; git -C ../effect pull
node scripts/build.mjs            # or: node scripts/build.mjs --strict
```

Source locations default to `../website` and `../effect` relative to this
repo; override with `--website=PATH --effect=PATH --out=PATH` or the
`EFFECT_WEBSITE_REPO` / `EFFECT_REPO` / `DOCS_EFFECT_OUT` env vars.
The output folder is wiped and rebuilt on every run — never hand-edit it.

## Conversion rules (website MDX → MD)

- Frontmatter `title`/`description` become an H1 + blockquote; a provenance
  comment records the exact source path and website commit.
- `import` lines removed; code fences keep only the language
  (`twoslash`/`collapse=`/`showLineNumbers`/`name=` dropped, `title="file.ts"`
  kept as an HTML comment above the fence). Code itself is untouched.
- `<Aside type title>` → `> [!TIP] Title` blockquote; `<Tabs>/<TabItem label>`
  → `**label:**`; `<Steps>` unwrapped; `<Badge text>` → `(text)`.
- `/docs/v4/.../` links rewritten to relative `.md` links (anchors kept).
  Links to pages outside the mirrored tree — notably `/docs/v4/api/...`,
  the generated API reference — stay as absolute site URLs.
- Rebuild runs a link/anchor validation pass; unresolved targets are
  warnings in `manifest.json` / `PROVENANCE.md` (and fail `--strict`).

## Known gaps / next steps

- **API reference is not mirrored.** `/docs/v4/api/**` (per-module exports)
  lives outside the MDX tree. The correct fix is a script extension that
  generates it from the `effect` package JSDoc (e.g. TypeDoc) — not agent
  summaries of thousands of exports.
- `effect` package guides `CHANGELOG.md` / `THIRD_PARTY_NOTICES.md` are
  excluded by the build (noise for LLM use).
- Images/GIFs are copied as-is; only their alt text / titles carry meaning
  for a text-only LLM.
