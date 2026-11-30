---
name: service-management-guide-maintainer-skill
description: Use when asked to write, review, translate, renumber or update a topic, glossary entry, skill link, reference, locale or the reading website in the Service Management Guide monorepo, run its quality gates, or publish the site — keeping everything consistent with spec/index.md. For reading or applying the guide's content, use service-management-guide-skill instead.
---

# Service Management Guide (maintainer skill)

A specification-driven content monorepo: a book (65 Markdown topics, 8 parts, many locales) on service management in the age of ITIL 5, plus a SvelteKit static reading site. It generalizes the sibling Agile ITIL Guide (`~/git/agile-itil-guide/agile-itil-guide`) and keeps its stack, tooling and discipline.

## Read first, in order

1. `spec/index.md` — governing spec: product definition §1, layout §2, 16-section template §3, manifest §4, locales §4a, style §5, citation rules §6 (item 6 governs ITIL 5 claims), skills §7, consistency §8, site §9, definition of done §10, gates §11, renumbering §12. The spec wins; fix the file or change the spec on purpose in the same commit.
2. `AGENTS.md` (hard rules and workflow; `CLAUDE.md` points to it), the role card in `AGENTS/` (`researcher`, `topic-author`, `reviewer`, `reference-editor`, `site-developer`), `STYLE_GUIDE.md`, `spec/topics.tsv`, `spec/maturity-model.md`, `plan.md`, `tasks.md`.

## Layout

- `locales/<lang>-<region>/topics/<slug>/` with `index.md`, a relative symlink `README.md -> index.md` and an immutable `.locale-peer-id`. `en-001` is canonical; `en-us`, `en-gb`, `en-gb-oxendict` are derived by `bin/localize`. Other locales (cy-gb, zh-cn have hand translations and per-locale glossary/index builders) are translations or sibling-copy drafts.
- `glossary/index.md`, `index/index.md`; `skills/` (copied skills from `~/git/skills-on-ai/skills-on-ai/skills`, unchanged, listed in `skills/README.md`, plus the two original skills); `_sources/research-notes.md`; `audits/`, `docs/audits/`; `llms.txt`, `llms.json`, `sitemap.xml`, `sitemaps/`.
- `bin/`: `check`, `build-llms`, `build-readme`, `localize`, `build-locale-files`, `build-glossary-index-cy-gb`, `build-glossary-index-zh-cn`, `deploy-site`, `locale-peer-id`, `grep-locale-peer-id`, `slug-case`, `markdown-read-to-headline`.
- `service-management-guide.github.io/` — site subproject (SvelteKit, Svelte 5, adapter-static, pnpm, Lily Design System packages, Sveltia i18n).

## Hard rules (AGENTS.md)

Never invent sources, URLs, figures or quotations. Verify every Wikipedia link (5 to 12 per topic, repeated in References). Follow the 16-section template exactly, with counts: six questions; four perspectives in order; four lenses (Agile, AI, Automation, Analytics) in order; 8 to 12 best practices; 3 to 5 maturity rows; 6 to 12 checklist items; 3 to 5 prompts; 1 to 5 skills. Directory names are slugs, no numbers. Work serially, one writer per file. Cross-references "Topic N.N — Title" with exact title. Fictional examples only. ITIL 5 claims only as verified from peoplecert.org per `_sources/research-notes.md`, the rest flagged unconfirmed. AI/automation/analytics guidance names an owner, a human oversight point and a rollback or error check. Copied skills are never edited here. Never edit `service-management-guide.github.io/src/content/`.

## Write or change a topic

1. Research; record what you read in `_sources/research-notes.md`.
2. Draft `locales/en-001/topics/<slug>/index.md`: `# Title`, bold one-sentence thesis, then the 16 sections. En-001 spelling, second person; follow `STYLE_GUIDE.md`.
3. Prompts: bold purpose, fenced `text` block, `[placeholders]`, request for clarifying questions, "List what you are unsure of."
4. Add, rename or remove a topic: update spec §4, `spec/topics.tsv`, `README.md`, glossary, index and `llms.*` together; new topics go at the end of their part (§12).
5. Tick `tasks.md` in the same commit.

## Gates and builds

```
bin/check              # offline gates over every locale
bin/check --links      # also resolve Wikipedia slugs (network)
bin/check --strict     # fail on stub topics (release)
bin/build-llms         # llms.txt / llms.json
bin/build-readme       # README table of contents
bin/localize [--check] # derived English variants
bin/build-locale-files [locale ...]
```

Site (pnpm only, in `service-management-guide.github.io/`): `pnpm sync`, `pnpm check` (0 errors), `pnpm build`. Publish only with `bin/deploy-site` (`--dry-run` previews): a git subtree push to the `site` remote, which must be added once; never push to the site repo directly.

## Commits and pitfalls

One logical change per commit with the harness `Co-Authored-By` trailer; commits may be SSH-signed (if one hangs, ask for `ssh-add`). After an interrupted batch check what reached disk. `bin/check` skips stubs (`_Not yet written._`); `--strict` does not. Changing a first headline changes the title everywhere: rerun `bin/build-readme`, `bin/build-llms` and fix cross-references. `.locale-peer-id` values are identical across locales per slug and never edited. This repo holds many copied skills directories: touch only the two original skills when updating skills.
