# Content pipeline (shape mapped, prompts NOT built)

**Calendar-first**: decide the post slots first, THEN backfill from sources.

```
 calendar → idea → outline → match-source → draft → (approve) → post
   batch = 2 weeks = 10 posts · default 5/week · mutable per package
```

Two workflows: (A) batch creation — outline ideas from past posts, pick topics,
source-match. (B) call-prep — propose what to extract next interview (DEFERRED).

Model routing: Opus = main brain + writing. Sonnet = research, formatting,
data-pull, graphics. Multiple sub-agents per post (not built yet).

Formatting = human QA + ballpark: ~50 chars/line mobile, ~80 desktop, "…more"
fold ≤210 chars / ≤3 lines, blocks ≤2–3 lines, double-enter between blocks.

`prompts/` will hold the writing / formatting / source agents — placeholders now.
