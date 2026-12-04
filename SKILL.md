---
name: youtube-marketing
description: "Plan, write, and publish for YouTube and YouTube Shorts. Use when the user wants high-CTR video titles, an SEO description with chapters and links, a first-30-seconds retention script (or a 3-second Shorts hook), a designer-ready thumbnail brief, a community-tab post or poll, or a weekly upload plan. The user supplies the video; the skills produce the title, description, hook, and thumbnail brief, then on approval upload and schedule via the Publora API."
---

# YouTube Marketing Skills

A bundle of 9 focused skills for YouTube content ops in 2026, covering both
long-form and YouTube Shorts. Each skill drafts, waits for your approval, and
only then uploads and schedules the video you supply through the
[Publora API](https://publora.com/?utm_source=github&utm_medium=skill&utm_campaign=youtube-skills);
with no key it hands back a copy-paste block for YouTube Studio.

This file describes the bundle for catalogs and for agents that load a whole
repo as one skill. The skills do not depend on it: each `skills/*/SKILL.md`
reads the rules it runs on from `references/` itself.

## When to use this bundle

- **Writing high-CTR titles** (curiosity, number, how-I, comparison) with A/B variants -> use `yt-title-optimizer`
- **Writing the description** (first-150-char hook, chapters, keywords, links) -> use `yt-description-writer`
- **Scripting the first 30 seconds for retention** (or the first 3 seconds of a Short) -> use `yt-hook-scripter`
- **Briefing a thumbnail** (text overlay, face/emotion, contrast) plus the upload flow -> use `yt-thumbnail-brief`
- **Writing a community-tab post or poll** -> use `yt-community-post-writer`
- **Checking a draft against your own rules, building those rules, or learning from what you changed before posting** -> use `yt-community-post-writer` with `--mode judge`, `--mode rubric-setup` or `--mode learn`
- **Planning a week of uploads** (long-form vs Shorts mix, title/thumbnail pairing) -> use `yt-content-planner`
- **Repurposing off-platform content** (a blog post, thread, or LinkedIn post) into a YouTube community post or a video brief -> use `yt-repurposer`
- **Auditing and rewriting the channel page** (banner, trailer, About, playlists, section order) to convert viewers into subscribers -> use `yt-channel-optimizer`
- **Reading your audience from the comments (who commented, themes, superfans, trending)** -> use `yt-audience-insights`

## Where the rules live

| File | Holds |
|---|---|
| `references/voice-rules.md` | the voice rules every draft follows |
| `references/operating-rules.md` | the approval flow, how to run `lib/`, URL shapes, known gotchas |
| `references/memory.md` | where your Voice Profile, rules (**rubric.md**) and approved posts live, so an update never wipes them; which rule wins |
| `references/source-grounding.md` | `[MY TAKE]` for opinions you did not give, quotes word for word |
| `references/hook-formulas.md`, `references/algorithm-heuristics.md`, `references/thumbnail-principles.md` | the research the skills draw on |

## Setup

Nothing is required: with no keys every skill works in draft-only mode. A
`PUBLORA_API_KEY` and `YOUTUBE_PLATFORM_ID` in `.env` turn on upload and
scheduling, `YOUTUBE_API_KEY` turns on reading comments and stats, and
`YOUTUBE_SKILLS_CUSTOM_POSTER` points the skills at your own uploader instead.
Details: `README.md` and `.env.example`.
