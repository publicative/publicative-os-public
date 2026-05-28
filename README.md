# Publicative LinkedIn Ghostwriting OS

The operating system for B2B LinkedIn ghostwriting — built at Publicative,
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

## Setup
1. Edit `profile/context-pack.md` — your voice, ICP, pillars, lexicon.
2. Edit `profile/package.md` — cadence, source mode, routing.
3. (Optional) Edit `profile/notion-map.md` if using Notion as your CMS.
4. The pipeline is ready once `profile/` is filled in.

## Structure
`profile/` (your config) · `pipeline/` · `skills/` · `workflows/` · `ops/`
— see `CLAUDE.md` for the map.
