# Publicative LinkedIn Content OS

The operating system for B2B LinkedIn content — built at Publicative,
packaged here for solo use.

This repo is the **system** (structure, logic, profile config). Your
**CMS** (Notion or other) holds the **live data** (content calendar,
statuses). **Raw transcripts** live outside git.

## Work from anywhere
GitHub is the master copy. Clone it on your Mac / web / phone.

Always: **pull → work → push**
```
cd ~/publicative-os-public && git pull
# ...work...
git add -A && git commit -m "what changed" && git push
```

## Start a session
Open Claude Code on this repo (any device). It auto-reads `CLAUDE.md` and
knows the entire system. That is the cold-start button.

## Setup (one prompt)
See **`SETUP.md`**. Paste one prompt into Claude Code — it interviews you,
writes your voice + pillars, builds your Notion content calendar, and
generates your first month of posts.

Prefer to do it by hand? Fill in `profile/context-pack.md` (voice, ICP,
pillars) + `profile/package.md` (cadence), then run the pipeline.

## Structure
`profile/` (your config) · `pipeline/` · `skills/` · `workflows/` · `ops/`
— see `CLAUDE.md` for the map.
