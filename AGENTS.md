# AGENTS.md — docs-effect

LLM-ready Effect v4 documentation, generated from sibling checkouts
(`../website`, `../effect`). See `README.md` for the full rationale and
`LLMS.md` for how LLM consumers should navigate the output.

Rules for agents working here:

- **Sources of truth live outside this repo.** Never fix documentation
  content in `generated/` — fix it upstream (website/effect checkouts) and
  regenerate. If upstream is read-only for your task, leave the generated
  output untouched and report the issue instead.
- **Never hand-edit `generated/`.** It is wiped and rebuilt by
  `node scripts/build.mjs --strict` (from this folder). After any script
  change, rebuild and confirm 0 warnings; spot-check converted files that
  use `<Aside>`, `<Tabs>/<TabItem>`, `<Steps>`, and decorated code fences.
- **Script-first, agents second.** Bulk conversion/summarisation of
  upstream docs belongs in `scripts/build.mjs` (deterministic, diffable).
  Reserve agent work for judgement-layer output (routing notes, gap
  analysis), kept outside `generated/` with citations to generated files.
- Default source paths are `../website` / `../effect`; override with
  `--website=` / `--effect=` flags or `EFFECT_WEBSITE_REPO` / `EFFECT_REPO`.
- No dependencies: the build script is plain Node (>= 18). Keep it that way.
