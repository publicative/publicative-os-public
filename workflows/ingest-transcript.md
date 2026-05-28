# Workflow: Riverside transcript → Notion (ingestion)

**Trigger:** you say "I had a content interview" or "I downloaded the call
recording".

**Auth:** YOU handle login/download manually — never auto-login or store
passwords. Proven browser pull (only when you ask, with you already logged
in): Chrome → riverside.com → Projects → your project → Recordings →
Transcript row → Download → "Transcript - TXT" → file lands in `~/Downloads`
(drive with stable element refs, not pixel clicks).

**Steps once the .txt is in `~/Downloads`:**
1. Find it (most recent matching `*.txt`).
2. Rename to convention: `<You> | YYYY-MM-DD.txt`.
3. Move to `~/Publicative-OS-data/transcripts/` (NEVER into git).
4. Open `profile/notion-map.md` — it is the source of truth for the exact
   database ID + property names. **Address DBs by ID; titles have typos.**
   Create a row in your call-recordings DB:
   - the **title** property = `<You> | YYYY-MM-DD`
   - the **url** property = the Riverside link
   - the **Call Type** select = the exact option string for a content interview
   - the **date** property = the interview date
   - put the FULL transcript in the row's **page body**: an H3 heading + the
     transcript in a **code block** (these DBs have no transcript property).
5. `git add/commit/push` any config updates — never the transcript.

Transcript format = speaker-labelled, timestamped: `Speaker (MM:SS.mmm)\n text`.
Notion schema/IDs live in `profile/notion-map.md`.
