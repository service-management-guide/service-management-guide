---
name: service-management-guide-skill
description: Use when asked to find, explain, or apply content from the Service Management Guide (a handbook on service management in the age of ITIL 5, seen through agile, AI, automation and analytics) — choosing topics for a role or problem, running a team conversation from a topic's discussion questions, adapting one of its AI prompts to a team's own material, or navigating its glossary, index and reading site. For writing or changing the guide itself, use service-management-guide-maintainer-skill.
---

# Service Management Guide (reader skill)

The Service Management Guide is a content repository and reading website, not software. It has 65 topics in 8 parts, written in English (World), locale `en-001`, with many other locale directories under `locales/`. Read it online at <https://service-management-guide.github.io> or as Markdown in a checkout. Each topic is `locales/en-001/topics/<slug>/index.md`; its first headline is its title. Read the topic itself before answering; do not answer from memory.

## Where things are

| Need | Look in |
|---|---|
| Part, number and slug of every topic | `spec/topics.tsv`, or the table of contents in `README.md` |
| A term or concept's home topic | `glossary/index.md`, `index/index.md` |
| The five-level maturity scale | `spec/maturity-model.md` |
| AI skills that topics link to | `skills/` (see `skills/README.md`) |
| Machine-readable overview | `llms.txt`, `llms.json` |

Parts: (1) Service management foundations, (2) Agile service management, (3) Service practices, (4) Asset, configuration, and financial management, (5) AI in service management, (6) Automation, (7) Analytics, (8) Governance, people, and adoption. There is no preface.

## What a topic contains

One 16-section template, in order: Why this matters, Core concepts, Best practices, Questions to discuss with your team (six), In practice (a fictional example), Four perspectives, Agile / AI / automation / analytics (the four lenses), Common failure modes, Maturity model, Checklist, AI prompts, AI skills, Key sources, References.

## Choose topics

1. Ask what the person does (role), what problem they face, and how much time they have.
2. Match the problem to a topic using `index/index.md` and Topic 8.5 — Learning Paths and Certification. Name the topic by number and title, for example "Topic 3.4 — Change Enablement".
3. Offer a short path: one or two foundation topics, then the practice topics closest to the problem. Do not list every topic.

## Run a team conversation

1. Open `## Questions to discuss with your team`; pick one or two of the six that fit.
2. Use each briefing as facilitator notes: why it matters, what answers to expect, one follow-up.
3. State a one-sentence purpose, ask for facts before opinions, hear from everyone, end with at most two actions with owners and dates. Topic 8.4 — Team Conversations collects formats.
4. Offer the worked example in `## In practice: a service management example` as a fictional scenario, never as evidence.

## Apply an AI prompt or skill

1. Take a prompt from `## AI prompts`. Fill each `[square bracket]` with the person's real material, after removing personal data, credentials and confidential detail.
2. Do not invent numbers, sources, quotations or compliance claims; use only the pasted material; ask clarifying questions first; mark assumptions; list what you are unsure of.
3. Check output against the pasted material; anything affecting customers or production needs a person's review.
4. `## AI skills` links to Claude Code format skills in `skills/<name>/SKILL.md`, copied unchanged from the skills-on-ai collection. Open the linked skill and follow it.

## The four lenses

Every topic has an `## Agile, AI, automation, and analytics` section. When asked about AI, automation or analytics, start there, then follow its links into Parts 5, 6 and 7. AI guidance in the guide names an owner, a human oversight point, and a rollback or error check; keep that when advising. For measures, point to the companion *Service Management Metrics* book.

## Rules for answering

- Cite the topic and its References; add no sources the topic lacks.
- ITIL 5 (introduced by PeopleCert in 2026) is treated cautiously: state only what the guide records as verified, flag the rest as unconfirmed, and point to the owner's current publications. ITIL 4 is the widely documented foundation.
- AI regulation claims are dated and are not legal advice; do not give legal advice.
- Use ITIL(R) and other names accurately; do not imply endorsement.
- A topic containing "_Not yet written._" is a stub: say so.

## Troubleshooting

- Translations may be drafts or sibling copies; `en-001` is canonical.
- A "Topic N.N — Title" cross-reference that does not match: numbering follows `spec/topics.tsv`, titles follow each topic's first headline.
- Report errors via the repository issues (see `CONTRIBUTING.md`).
