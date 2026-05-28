# Conventions

**Naming:** `<Client> | YYYY-MM-DD` for calls, recordings, batches.

**Where things live:**
- Git (this repo): the system — config, prompts, conventions, Notion maps,
  pointers/index. Cloned on every device.
- Notion: live client data — Command Centers, Call Recordings, calendar, status.
- `~/Publicative-OS-data/` (OUTSIDE git): raw transcript .txt + heavy/PII blobs.
- Secrets / API keys: never in git; local store only; .gitignored.

**Model routing:** Opus = main brain + post writing. Sonnet = research,
formatting, data-pull, graphics.

**Auth:** the user logs in / downloads transcripts manually. Automation never
stores or types his passwords. Settled — do not reopen.

**Git habit:** pull before work, push after. GitHub repo = single source of
truth; every device clones it (including phone / web Claude Code).
