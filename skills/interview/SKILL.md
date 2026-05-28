---
name: content-interview
description: Interview the user to extract real substance (stories, results, contrarian takes, frameworks) so posts have meat instead of generic advice. Run at setup and any time the well runs dry. Output feeds profile/context-pack.md and becomes the writer's source material. Dig for specifics; reject platitudes.
---

# Content interview

The single biggest reason LinkedIn content reads as AI slop: **no substance
underneath it.** Generic input → generic posts. This skill pulls the raw
material — specific stories, numbers, opinions, frameworks — that the writer
turns into posts that pass the cold-reader and credibility gates.

You (Claude) run this as a **conversation**, not a form. Ask one thing at a
time. When an answer is vague, dig. Capture strong phrasings verbatim — that
is the voice.

## Before you start
- If `profile/context-pack.md` is empty, this interview fills it.
- Tell the user: ~20-30 minutes, talking is fine (they can paste voice-note
  transcripts), and the more specific they are, the better every post gets.

## The prime directive: specifics, not platitudes
A usable answer has at least one of: a **number**, a **name** (person/company/
tool — note if it's publishable or private), a **moment in time**, or a
**concrete opinion someone could disagree with**. If an answer is abstract
("focus on value", "be consistent"), you have NOT got it yet. Push:
- "Give me the actual example — what happened, when?"
- "What's the number?"
- "Who specifically? Can I name them or keep it anonymous?"
- "What do most people in your space get wrong about that?"

## Interview arc (adapt the order to how they talk)

**1. Who they are + who they're FOR.**
- One line: what you do and who you do it for.
- Describe your ideal reader (the ICP). What's their job title, their day,
  their biggest recurring pain? How do *they* describe that pain (their words)?
- → fills context-pack ICP + Audience lexicon.

**2. Origin + journey (Personal Story fuel).**
- The turning points. "Walk me through how you got here — the moments that
  actually changed your direction." Get dates, places, stakes.
- The lowest point and what you did. The mistake that cost you something.

**3. Hard-won lessons + frameworks (Actionable fuel).**
- "What do you know now that you wish you'd known at the start?"
- "When you do <the core work>, what's your actual step-by-step? The one you'd
  defend." → real frameworks, not listicle filler.

**4. Contrarian takes (Thought Leadership fuel).**
- "What does your industry believe that you think is wrong?"
- "What advice does everyone give that you'd tell people to ignore?"
- These are the highest-performing angles. Get 3-5. Push for the spiky version.

**5. Proof + results (Social Proof fuel + credibility gate).**
- Specific outcomes, numbers, customer results. For EACH: is it publishable,
  or gated (NDA / unproven / customer hasn't consented)?
- → fills the context-pack **credibility gate**. Anything gated is logged as
  off-limits until cleared.

**6. Voice calibration.**
- Skim how they answered. Measured or loud? Plain or punchy? Emoji/ALL-CAPS or
  never? Words they reach for; words they'd never say.
- → fills context-pack Voice profile + Translation rules.

**7. Pillars.**
- From everything above, propose 3-4 content pillars (recurring themes). Get
  their sign-off. Optionally one wildcard pillar (e.g. Product Updates) if they
  have a recurring source feeding it.

## Output
Write findings straight into `profile/context-pack.md` (voice, ICP, pillars,
lexicon, credibility gate, guardrails). Keep the **raw verbatim transcript /
notes OUT of git** — store as a source the writer can be pointed at (the
context-pack says HOW to write and WHO for; it is not the claim source).

End by reflecting back: "Here are your pillars, your voice in one paragraph,
and the 5 strongest specific stories/takes I can already build posts from."
Confirm before generating.

## Hard rules
- Never invent a fact, number, story, or customer to fill a gap. A missing
  answer is a question, not a fabrication.
- Tag every claim publishable vs gated as you capture it.
- Keep digging until each pillar has at least 2-3 concrete, post-able specifics.
- Substance first. A pretty post on an empty idea is still empty.
