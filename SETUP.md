# Setup — run this once

This is the whole onboarding. Paste **one prompt** into Claude Code and it
sets up everything: interviews you, builds your Notion content calendar, and
generates your first month of posts.

## What you need
- A Claude Code account (claude.com/claude-code — works in terminal, desktop,
  web, or phone).
- A Notion account (free is fine). Claude will create one private page in it.

## The prompt

Open Claude Code, paste this, and send it:

```
Set up my LinkedIn Content OS end to end. Work through these steps, asking me only what you need:

1. Clone https://github.com/publicative/publicative-os-public into a new folder and read CLAUDE.md fully so you understand the system.

2. Help me connect my Notion (and GitHub if needed) to you. You need Notion access to create my content calendar.

3. Interview me using skills/interview/SKILL.md. Pull real substance out of me: my stories, my numbers, my contrarian takes, my frameworks. Don't accept vague answers, dig for specifics. This is the most important step, it's what gives my posts something real to say.

4. From the interview, fill in profile/context-pack.md: my voice, my ICP, my content pillars, my lexicon, and my credibility gate (what I can and can't claim publicly).

5. Create a private "Content Calendar" database in my Notion following workflows/build-notion-calendar.md (the 8 properties: Working Title, Publication Date, Status, Funnel Stage, Content Pillar, Visual, Core Idea, Created time).

6. Generate my first month of content (about 30 posts) with the pipeline in pipeline/prompts (orchestrator, then writer, then formatter). Format every post per skills/formatting/SKILL.md so it's atomized for mobile and paste-ready: not over-chunked, zero markdown, no em dashes.

7. Land each finished post as a row in my Notion calendar at Status "First Pass", with the paste-ready post in the row body as a single code block (nothing else in the body).

8. When you're done, give me the link to my Notion calendar plus a short summary of the pillars and angles you used.

Go step by step. Confirm my pillars and voice with me before generating all 30.
```

## What happens
1. Claude clones this repo and learns the system from `CLAUDE.md`.
2. You connect Notion (Claude will walk you through it).
3. Claude **interviews you** — this is where your content gets its substance.
   Be specific: real numbers, real stories, real opinions.
4. Claude writes your voice + pillars into `profile/context-pack.md`.
5. Claude builds your **Notion content calendar** (one row per post).
6. Claude generates ~30 posts, formats each for mobile, and drops each into a
   calendar row as paste-ready text you copy with one click.

## After setup
Want more posts later? Just say: **"generate my next batch"**. Out of ideas?
Run the interview again: **"interview me for more content"**. The system pulls
from what you gave it, against your brand guidelines, every time.
