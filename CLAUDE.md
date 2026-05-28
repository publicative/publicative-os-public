# Publicative LinkedIn Ghostwriting OS — Claude Code cold start

You are resuming work on the Publicative LinkedIn ghostwriting system. This
repo IS the brain. Read this fully first; it is self-contained so a fresh
session on any device (laptop, web, phone) can continue with no other context.

**This file is intentionally GENERIC and timeless.** Volatile specifics live
in `profile/` and runtime sources, not in this file.

## What this is
B2B LinkedIn ghostwriting for founders — originally built as Publicative's
production agency OS, packaged here for solo use. The product: founder
content that pulls real insight from you and ships on a regular cadence.

## The model (do not violate)
- **Git (this repo) = the SYSTEM**: structure, prompts, profile config,
  conventions, the map of Notion. Versioned; cloned on every device.
- **Notion (or your CMS) = LIVE DATA**: command center, content calendar,
  statuses. Never duplicated into git.
- **Raw transcripts / PII never go in git.** They live outside the repo
  (`~/Publicative-OS-data/` by convention) + your CMS. Git logs only a pointer.
- **Auth is manual by you**: you log in / download files yourself;
  automation does everything after. Never store or type your password.

## Repo map
- `profile/` — YOUR profile (fill in once, iterate):
  - `package.md` (cadence + routing)
  - `context-pack.md` (voice / ICP / pillars / lexicon / credibility gate)
  - `voice-spec.md` (style guide, deferred)
  - `notion-map.md` (Notion IDs, if using Notion)
- `pipeline/` — the content engine: `post-types.md` (locked content rules),
  `anti-ai-checklist.md`, `prompts/` (orchestrator + writer + formatter).
- `skills/` — `anti-ai-lint`, `formatting`, `hooks`. The universal craft.
- `workflows/` — runbooks (e.g. transcript ingestion).
- `ops/conventions.md` — naming, model routing, where things live.

## How to resume (the switch-on)
1. Read this file + `ops/conventions.md` + `pipeline/post-types.md`.
2. Read `profile/context-pack.md` to know your voice + audience.
3. Confirm focus with the user before assuming.

Some workflows are still being designed — read `pipeline/` and `workflows/`
and ask the user rather than treating anything here as fully built.
