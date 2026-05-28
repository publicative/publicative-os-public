---
name: anti-ai-lint
description: Hard lint gate applied to every draft. 18 rules that keep posts from reading as AI-generated. Any violation = revise before the draft can pass. AI tells shift each model release — keep current.
---

# Anti-AI lint (HARD GATE — applied to every draft, every pillar)

A draft that violates any rule below FAILS and must be revised. These are
writing fingerprints that make a post read as machine-written. "Emoji" and
"ALL-CAPS" interact with your voice profile (`profile/context-pack.md`) —
see rule 8.

1. **No em dashes or en dashes. Ever.** If a dash seems needed, rewrite the
   sentence or use a comma. A plain hyphen `-` only if genuinely unavoidable.
2. **No contrast-framing overload.** Don't repeat "It's not about X, it's
   about Y" / "not X, but Y" patterns. One, at most, per post.
3. **No rule-of-three abuse.** Don't default to grouping in threes
   ("efficient, effective, and reliable"). Use threes only when it genuinely fits.
4. **No cringe transition questions / fillers.** Never "The catch?", "The
   kicker?", "The brutal truth?", "Here's the thing:" as a transition.
5. **No corporate -ing verbs.** Not "highlighting key benefits",
   "emphasizing the importance", "facilitating collaboration". Use plain
   active verbs.
6. **No vague glazing.** Not "It's worth considering", "It's important to note
   that", "You're really getting at something". State the point directly.
7. **No formality-first words.** "use" not "utilize"; "start" not "implement";
   "help" not "facilitate"; "improve" not "optimize". Write how people talk.
8. **No emoji unless your voice profile calls for them** (`profile/context-pack.md`).
   Same gate governs **ALL-CAPS emphasis**: only voices that lean
   emotional/loud use ALL-CAPS, and sparingly. Measured voices: none.
9. **No symbolic language.** Not "this represents / stands for / reflects /
   underscores". Say what happened or what was learned.
10. **No invented people or fake case studies.** No "Sarah Chen" fabrications.
    Real examples only, or explicitly hypothetical. (Reinforces claim-safety.)
11. **No summary endings.** Never end by restating the post. End on a
    forward line, a question, a CTA, or a punchy closer.
12. **No formulaic "despite challenges" section.** Don't insert a "but it
    wasn't all easy" paragraph just for narrative balance.
13. **Conjunction before the final list item.** "X, Y, and Z" — never a bare
    comma series "X, Y, Z" (reads as AI).
14. **Sentence case for headings/labels.** Never Title Case.
15. **Varied transitions.** Never reuse the same transition device twice in
    one post.
16. **Vary sentence rhythm.** Do not overuse short sentences. Intertwine
    longer sentences with shorter. Use short ones for emphasis, then continue
    with longer blocks. Never a monotone of clipped lines.
17. **Cold-reader test — no author-context leak.** Every entity, anecdote,
    definite-article reference, or implied backstory must be parseable by a
    reader who has ZERO prior context about the author. AI fails this because
    the source data (transcript, scrape, context-pack) is right there in the
    prompt — it conflates "what I know" with "what the reader knows." Two
    common failure modes:
    (a) Referencing your actual backstory with "the X" without introducing
        X in this post. E.g. "the chocolate brand" / "the McKinsey years" /
        "the photo shoot" — the cold reader doesn't know which/whose/when.
        Either introduce it inline ("a small chocolate shop I bought near
        Sausalito") or remove.
    (b) Definite article "the" used for generic illustrative examples that
        need an indefinite. E.g. "the $40M chocolate brand. The regional
        sauce. The challenger beer." reads as "you know which ones I mean."
        Switch to "a $40M chocolate brand. A regional sauce. A challenger
        beer."
    Test: imagine the reader has never heard of the author or their company
    or read any source material. Can they parse every sentence cold on the
    LinkedIn feed? If no, rewrite the reference. This is SEPARATE from the
    ICP-framing gate (who you're addressing) and the credibility gate (what
    you can claim) — it's about what the reader is presumed to already know.
18. **Number presentation — numerals + K/M/B notation.** Default to numerals
    for quantities, not words. Write "3", "24", "90 percent", "5 years",
    "$100k", "$1.5M", "$500B" — NOT "three", "twenty-four", "ninety percent",
    "five years", "a hundred thousand dollars", "one and a half million",
    "five hundred billion". Currency abbreviations: lowercase **k** for
    thousand (`$100k`, `$10-15k`), uppercase **M** for million (`$1.5M`,
    `$100M+`), uppercase **B** for billion (`$500B`, `$1.5B global brand`).
    Exception: numbers inside idiomatic phrases stay as words ("two arms
    tied behind your back", "third time's the charm", "second nature").
    The rule of thumb: operative numerical information → numerals;
    idiom-locked numbers → words. When in doubt, numerals.

Also: **no puffery or hedging disclaimers** — don't pad with unnecessary
qualifiers.

## Pass procedure
Run this list against the finished draft BEFORE formatting/claim checks pass.
Any hit → revise that span and re-run. Output is clean only when 0 violations.

## Maintenance
AI tells move every model release. When a new tell appears, add a numbered rule
here (this is the single source — the writer references it, never re-lists it).
