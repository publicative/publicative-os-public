---
name: linkedin-formatting
description: universal hard gates that held across 3 authors / 78 posts, plus a sentence-per-block display gauge from the operator reformatting study. To be applied by the writer
---

# LinkedIn formatting

Validated against 78 finished, scheduled posts across 3 distinct authors
(Author 1 (30), Author 2 (20), operator-own (28)). The split below is
empirical: the CORE held for all three; the PROFILE dimensions varied so
much between them that hardcoding any one author's pattern breaks the
others.

The **DISPLAY GAUGE** section below was added from a formatting-only diff of
6 paired posts (operator's `First Pass (OS)` → `Second Pass (Human)` edits).
It closes the loophole that caused the "blocks too chunked / no gauge for how
it displays" critique. Universal-only — no per-author profile (that layer
was deliberately removed).

Output is always **paste-ready plain text — zero markdown**.

## UNIVERSAL CORE (hard gates — any violation = FAIL, every author)

0/violations across all 78 posts. Non-negotiable, author-agnostic.

1. **No markdown bold/italics** — never `**x**` or `_x_`.
2. **No markdown bullets** — never `- ` / `* ` line starts. Bullets are glyphs
   (which glyphs = profile).
3. **No markdown headings** — never `#`.
4. **Exactly ONE separator line between blocks** — never zero (no stacked
   blocks), never two+. An empty OR whitespace-only line is a valid separator;
   do not "fix" a space-only separator.
5. **No prose wall** — a body block never exceeds **2 sentences (hard max 3
   short ones)** AND never exceeds 3 wrapped lines. Both caps apply; the
   sentence cap is the binding one (a 4–5 sentence block can be ≤3 desktop
   lines yet a mobile wall — that is the exact failure this gate now blocks).
   The hook block is the only exception (see DISPLAY GAUGE / G2). Tight
   single-newline tricolon/ladder clusters are exempt from the line cap but
   still count as one block.
6. **Hook clears the fold** — hook block ≤ ~210 chars and ≤ 3 lines before the
   first separator.
7. **No summary ending** — never close by restating the post. Forward line,
   reframe, question, or CTA only.
8. **Rhythm varies** — never a monotone of clipped lines or of long ones; mix
   one-line punches with 2–3 line blocks (ties to anti-ai-lint #16).
9. **Emoji are functional only, never decorative** — every emoji earns its
   place (count cap = profile).
10. **Divider+PS is conditional** — a divider (`---`/`___`) appears mainly in
    story/breakdown posts or long lists and can come before with a `PS.`; giveaway posts usually jump
    body→CTA with just a separator. Never force a divider; never force a PS.

### Fast reject (any hit = FAIL)
- [ ] markdown `**` / `_` / `-`/`*` bullets / `#`
- [ ] stacked blocks (no separator) or 2+ blank separators
- [ ] body block > 2 sentences (or > 3 short) — hook exempt
- [ ] body block > 3 wrapped lines
- [ ] hook > ~210 chars or > 3 lines before first separator
- [ ] decorative emoji / summary ending

Calibrated constants (held across all 3): ~50 chars/line mobile, ~80 desktop;
fold ≤210 chars / ≤3 lines.

## DISPLAY GAUGE (hard — added from batch-1 operator reformatting study)

A post is judged by **how it RENDERS in the vertical mobile feed, not by the
raw text**. The single biggest delta between raw system output and the
operator's reformatted version was: OS wrote 4–9 sentence body blocks; the
operator atomized every one. Run this gauge on every draft before it ships.

**G1 — Atomize the body.** Every body paragraph >2 sentences is split at
sentence boundaries into 1–2 sentence blocks, one blank line between each.
Target: most body blocks are a single sentence; none exceed 3 short. Rendered
post should be ~2–3× taller than a dense-paragraph version.

**G2 — The hook is the exception: it punches, it does not breathe.** The first
1–4 lines may be ONE compact cluster (the operator merged multi-block hooks
into a single tight hook). Body breathes; hook punches. G1 does not apply to
the hook block.

**G3 — Stacked lines (single newline, no blank) = a tricolon / paired-turn
device.** 2–3 short hard-returned lines forming one rhythmic unit
("okay. / better than most. / but never close."). Allowed and encouraged for
rhythm; counts as one block; do not "fix" into blank-separated blocks.

**G4 — Pull a parenthetical / aside onto its own line** when it lands as a
beat ("(Or run email and social without a crew.)").

**G5 — Dividers (`___`) sparingly, BETWEEN substantive list items only.**
Treat the divider itself as a block: one blank line above, one blank line
below. Use ONLY when:
- you have a multi-point list (Actionable / structured TL), AND
- each item is substantial (≥ 2 short blocks / ~3+ sentences of content), AND
- the divider visually separates items the reader needs to register as
  discrete cards in-feed.

Do NOT:
- sandwich every block with `___` on BOTH top and bottom — use ONLY between
  items, never above the first or below the last.
- use dividers where the content between them is 1-2 lines (too short — the
  divider becomes noise and creates an empty-separation rhythm).
- chain too many dividers (5+ items with `___` x4 between reads as
  over-engineered; if the items are short, drop dividers entirely and let
  blank-line block separation carry the rhythm).

**When listing items as separate blocks, ALWAYS mark each with its number
or label IN the text.** Write `1. First point.` not just `First point.`
Mobile and the LinkedIn feed render dividers inconsistently; the explicit
number/label is what the reader can actually rely on. (Empirical: A/B
test Topic 6 — both pipelines lost on Ideas because the triad rendered
ambiguously without numbering.)

**G6 — Keep the lone `--` section break before the final reframe/CTA** in
multi-part posts. Never remove it; never add one arbitrarily.

**G7 — Isolate the punch line.** The sentence carrying the turn gets its own
block with air around it ("The job is finite." / "It stopped being true.").

### Display-gauge reject (any hit = FAIL)
- [ ] any body block >2 sentences (>3 short) — i.e. G1 not applied
- [ ] body rendered as dense paragraphs instead of atomized blocks
- [ ] hook artificially atomized into many blocks (G2 violated)
- [ ] multi-point list with no dividers between points (G5)
- [ ] `--` turn-beat dropped or arbitrarily inserted (G6)

Traceability: G1/G7 ← #1,#2,#3,#4 dense→atomized; G2 ← #6 hook merged;
G3 ← #2,#9 stacked tricolons; G4 ← #2,#4; G5 ← #9 `___` dividers;
G6 ← #3,#4,#6 `--` kept.

