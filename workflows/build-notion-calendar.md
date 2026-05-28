# Workflow: build + maintain the Notion content calendar

This is the private page Claude Code creates in **your** Notion. It is the
home for every post: one row per post, the paste-ready post in the row body.

**Trigger:** the setup prompt (see `SETUP.md`), or you say "build my content
calendar" / "set up my Notion".

## Step 1 — create the database (once)

Create a Notion database titled **`Content Calendar`** in the user's
workspace with EXACTLY these 8 properties, in this order:

| Property | Type | Notes |
|---|---|---|
| Working Title | title | the post's working title |
| Publication Date | date | when it ships |
| Status | select | lifecycle (below) |
| Funnel Stage | select | TOFU / MOFU / BOFU |
| Content Pillar | select | from `profile/context-pack.md` pillars |
| Visual | files | a place for the post's image/graphic |
| Core Idea | text | the GET/WHO/WHY one-liner (the idea-gate artifact) |
| Created time | created_time | system |

Add a **table view** showing all 8 properties in that order.

**Status options (exact labels + colors):**
- `Not started` (default)
- `First Pass` (brown) — system output, raw
- `Human Check` (orange) — you are reviewing / reformatting
- `Creative Attached` (yellow) — visual added
- `Done` (green) — final
- `Cancelled` (red) — concept cut at the idea gate (success, not failure)

**Funnel Stage options:** `TOFU` · `MOFU` · `BOFU`.

**Content Pillar options:** seed from the pillars in `profile/context-pack.md`.
If the profile isn't filled in yet, run the interview first
(`skills/interview`).

DDL (Notion create-database):
```sql
CREATE TABLE (
  "Working Title" TITLE,
  "Publication Date" DATE,
  "Status" SELECT('Not started':default, 'First Pass':brown, 'Human Check':orange, 'Creative Attached':yellow, 'Done':green, 'Cancelled':red),
  "Funnel Stage" SELECT('TOFU':blue, 'MOFU':purple, 'BOFU':pink),
  "Content Pillar" SELECT(/* from profile pillars */),
  "Visual" FILES,
  "Core Idea" RICH_TEXT,
  "Created time" CREATED_TIME
)
```

## Step 2 — land each post as a row

When the pipeline produces a post (orchestrator → writer → formatter), create
ONE row:

- **Working Title** — short working title
- **Core Idea** — the GET/WHO/WHY one-liner from the idea gate
- **Content Pillar / Funnel Stage** — from the slot brief
- **Publication Date** — the calendar slot
- **Status** — `First Pass` (the OS only ever sets `First Pass`; you own every
  transition after that)
- **Page body** — the **paste-ready post in a single code block, and nothing
  else.** No value thesis, no claims log, no visual brief, no lint notes in the
  page. Those go to chat or git, never into the row. One click to copy, paste
  to LinkedIn.

## Step 3 — maintenance

- New batch → new rows at `First Pass`.
- You move rows through `Human Check` → `Creative Attached` → `Done` (or
  `Cancelled`). The OS never sets anything past `First Pass`.
- The post in the body is already formatted per `skills/formatting/SKILL.md`
  (atomized for mobile, not over-chunked, zero markdown). It should need
  little or no reformatting.

## Hard rules
- Body = the formatted post in a code block ONLY.
- The OS writes rows at `First Pass`; humans own the rest of the lifecycle.
- Address the database by ID once created; titles drift.
