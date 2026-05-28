# Publicative LinkedIn Content OS — Claude Code cold start

You are resuming work on the Publicative LinkedIn content system. This
repo IS the brain. Read this fully first; it is self-contained so a fresh
session on any device (laptop, web, phone) can continue with no other context.

**This file is intentionally GENERIC and timeless.** Volatile specifics live
in `profile/` and runtime sources, not in this file.

## What this is
B2B LinkedIn content writing for founders — originally built as
Publicative's production OS, packaged here for solo use. The product:
founder content that pulls real insight from you and ships on a regular
cadence.

## First run (setup)
New setup? The entire onboarding is ONE prompt — see `SETUP.md`. It interviews
the user (`skills/interview`), writes their voice + pillars into
`profile/context-pack.md`, builds the Notion content calendar
(`workflows/build-notion-calendar.md`), and generates the first month of posts.
If `profile/context-pack.md` is empty, run `SETUP.md` before anything else.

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
- `SETUP.md` — the one-prompt onboarding (clone → interview → calendar → posts).
- `profile/` — YOUR profile (fill in once, iterate):
  - `package.md` (cadence + routing)
  - `context-pack.md` (voice / ICP / pillars / lexicon / credibility gate)
  - `voice-spec.md` (style guide, deferred)
  - `notion-map.md` (Notion IDs, if using Notion)
- `pipeline/` — the content engine: `post-types.md` (locked content rules),
  `anti-ai-checklist.md`, `prompts/` (orchestrator + writer + formatter).
- `skills/` — `anti-ai-lint`, `formatting`, `hooks`, `interview`. Craft + intake.
- `workflows/` — runbooks: `build-notion-calendar.md` (your calendar),
  `ingest-transcript.md`.
- `ops/conventions.md` — naming, model routing, where things live.

## How to resume (the switch-on)
1. Read this file + `ops/conventions.md` + `pipeline/post-types.md`.
2. Read `profile/context-pack.md` to know your voice + audience. If it's empty,
   this is a fresh setup — run `SETUP.md` first.
3. Confirm focus with the user before assuming.

The craft layer (skills, pipeline, formatting) is built and tested. The
profile and the content are generated at setup from the interview — so when
`profile/` is empty, start with `SETUP.md`.
