---
name: yt-community-post-writer
description: "Write YouTube community-tab posts: text updates, polls, image-caption posts and questions that drive comments between uploads. Returns a copy-paste block (no publishing API). Also the bundle's author modes: `--mode profile` (your voice), `rubric-setup` (your rules), `judge` (clean-context check of any draft, script or description), `learn` (rules from your edits). Not for writing titles or descriptions (use yt-title-optimizer and yt-description-writer). Keywords: community post, poll, judge my draft."
---

# YouTube Community Post Writer

The community tab is the channel's between-uploads touchpoint. A good post keeps
subscribers engaged, seeds comments, and warms the audience for the next video.
This skill writes those posts and polls.

## Before you start

These files are part of this skill, not background. Read them before the
first draft (paths are from this skill's folder; in a Claude Code plugin the
bundle root is `${CLAUDE_PLUGIN_ROOT}`):

- `../../references/voice-rules.md`: the voice rules every draft follows.
- `../../references/operating-rules.md`: the approval flow, how to run the
  bundle's code, known gotchas.
- The author's memory folder, for `--mode profile`, `rubric-setup`, `judge` and `learn`: run
  `python3 "${CLAUDE_SKILL_DIR}/../../scripts/memory.py" where --plugin-data "${CLAUDE_PLUGIN_DATA}"`
  from the user's working folder (never `cd` into the bundle first). The folder
  it prints is the `root` every `lib.memory` call takes. The sub-skills call
  these two paths `<bundle root>` (`${CLAUDE_SKILL_DIR}/../..`) and
  `<CLAUDE_PLUGIN_DATA path>`; pass the latter to `scripts/judge.py --plugin-data`.
  Outside a Claude Code plugin drop `--plugin-data`. Rules: `../../references/memory.md`.

## When to use

- User says "write a community post" or "make a poll for my channel"
- User wants to tease, build hype for, or follow up on a video
- User wants to keep the channel active between uploads
- User wants a poll to source ideas or settle a debate with the audience

## Why this is always copy-paste

YouTube community posts and polls have **no Publora endpoint and no public
publishing API**. So this skill always returns a finished post as a copy-paste
block for you to publish in the Community tab yourself. That is by design, not a
limitation of the draft tier. (Videos and Shorts do auto-upload through Publora.)

## Post types this skill writes

| Type | Best for |
|---|---|
| **Text update** | a quick thought, a tease, a behind-the-scenes note |
| **Poll** | sourcing ideas, settling a debate, low-effort engagement |
| **Image + caption** | a teaser frame, a before/after, a result screenshot |
| **Question prompt** | a direct ask that fills the comments |

## Steps

**Which mode?** With `--mode profile`, `--mode rubric-setup`, `--mode judge` or `--mode learn` (or a request to judge, build rules for or learn from any YouTube draft, a description or a script included), skip these steps and follow that mode's sub-skill: `sub-skills/voice-profile.md`, `sub-skills/rubric-setup.md`, `sub-skills/judge.md`, `sub-skills/learn-from-edits.md`. The steps below write a community post.

**Author memory (all drafts).** If the memory folder (see *Before you start*) holds an active **rubric.md**, open it and read every active rule before drafting. Those rules come before the bundle's voice rules: severe ones are hard rules, mild ones preferences. If `gold/` holds approved posts, read the newest few and match them; they are the author's real voice, stronger evidence than any profile line. Neither exists yet: say once that `yt-community-post-writer --mode rubric-setup` can build the rubric, then continue. Rules: `../../references/memory.md`.

**Grounding (all drafts).** Opinions, quotes and figures come from what the user gave you or from the author's memory only. A point that needs the author's position, when they have not stated one, gets `[MY TAKE]` (or `[MY TAKE: on X]`), never an invented view. Every quote is checked word for word against the source before the draft is shown. Rules and checks: `../../references/source-grounding.md`.

**Never invent the specifics.** The rules below ask for a concrete number, a date and a named entity, because that is what separates a real post from a generated one. Take them from what the user actually said in this conversation. **Do not invent a figure, a date, a client name or a result, and do not soften a vague claim into a plausible-looking number.** If the user has nothing concrete for a beat, ask them once, and if they still have nothing, drop the claim rather than decorate it. A published invented number is a retraction; a missing one is only a weaker post.

1. **Gather inputs, goal first.** Ask (or infer) what the post should earn
   before picking a format, then map goal to format: tease a video -> image or
   text teaser with a curiosity gap; source ideas / decide content -> poll;
   follow up on a video -> text post replying to top comments; keep warm
   between uploads -> behind-the-scenes image or quiz. Then gather the topic,
   the channel's voice, and confirm the post type fits the goal. If the post relates
   to a specific video, take the URL and parse it with `lib/url_parser.py`.
2. **Pick the type.** A poll for input or low-effort engagement; a text update
   for a tease or note; an image caption for a visual teaser; a question to drive
   comments.
3. **Write the post.**
   - Lead with the hook; the first line carries it (the community feed truncates).
   - One clear ask: vote, comment a specific thing, or watch the linked video.
   - For a poll: a clear question plus 2 to 4 tight options. No false dilemmas.
   - Keep it short. The community tab rewards low-friction, not essays.
4. **Humanizer pass.** Scrub 2026 AI vocabulary by density (one marker such as
   "leverage" or "significant" is fine; three in one post means rewrite the
   post), cap em dashes (a community post is short, so at most one, never
   swapped for a period), break stacked or hollow rule-of-three, strip reveal
   bridges ("The result?", "Here's what") and sincerity openers ("not gonna
   lie", "let me be honest"). Never add a hedge or a confession the creator did
   not write. Sound like the creator, not a brand account.
5. **Judge, then the approval card.** If the author has a rubric or gold posts, first hand the draft to `yt-community-post-writer --mode judge`: a clean-context check against their rules, at most 3 revise-and-judge rounds, then the draft goes to the author with whatever is still open (contract: `sub-skills/judge.md`). No `[MY TAKE]` may remain on the card, and the card shows the judge result if one ran. Show the post (and poll options) and the target Community
   tab URL.
6. **On approval.** Call `lib.publish(kind="community", draft_text=<post>,
   target_url=<community tab url>)`. The wrapper returns the copy-paste block;
   the user posts it in the Community tab.

**After approval: keep the approved text.** Save it as a gold post with `lib.memory.add_gold(root, approved_text, source="approved", post_id=<postGroupId, if one came back>)`, `root` being the memory folder (if `where` said it does not exist yet, create it first, from the user's working folder: `python3 "${CLAUDE_SKILL_DIR}/../../scripts/memory.py" init --plugin-data "${CLAUDE_PLUGIN_DATA}"`). If the author edits it before or after it goes out, `yt-community-post-writer --mode learn` compares the two, saves the final and proposes rubric amendments, written only on their yes.

## Hard rules

Global voice rules: `../../references/voice-rules.md`. Additional skill-specific
rules:

- Never write the author's opinion for them. No position in what they gave you: `[MY TAKE]`, resolved by the author before approval.
- Quotes are copied word for word from the source, or not quoted at all.
- The first line carries the hook (the community feed truncates long posts).
- One clear ask per post. Two asks split the response.
- Polls: 2 to 4 options, mutually exclusive, no loaded framing.
- Keep it short. A community post is a touchpoint, not a blog.
- No engagement bait ("comment 1 for yes"); ask a real question.

## Anti-patterns (skill will refuse)

- A wall of text where the community tab wants one or two lines.
- Two competing asks in one post.
- A poll with a false dilemma or 6+ options.
- Engagement bait ("like if you agree, comment if you don't").
- More than one em dash in a post, or an em dash swapped for a period.
- Announced candor ("let me be honest", "not gonna lie") with no dated fact behind it.
- "Don't forget to smash subscribe" dead phrasing.

## Resources

- `../../references/voice-rules.md` - the canonical voice rules
- `../../references/algorithm-heuristics.md` - comments and session signals
- `references/post-types.md` - templates for each community post type

## Voice profile mode (`--mode profile`)

`yt-community-post-writer --mode profile` builds or updates the user's Voice & Brand Profile in the author's memory folder (`../../references/memory.md`; never inside the bundle, which an update replaces) from 3-6 of their real YouTube posts pasted in (portable, no token) or, if a read token is set, from pulled activity. Once filled, every writing skill in this bundle drafts in the user's voice automatically. See `sub-skills/voice-profile.md`. Triggers: "build my voice profile", "learn my voice".

## Optional illustration

Offer a generated image when a visual would lift reach. Draft a prompt and call
`lib.illustrate(prompt, kind="thumbnail")`, pulling brand handle/color from Voice &
Brand Profile section 6 for a pixel-exact overlay. Show the returned `url` + `cost`,
the community tab has no media API, so upload the approved image yourself with the post (it cannot be auto-attached). Full workflow (incl. quote-cards):
`sub-skills/illustration.md`. No Pixfaro key -> it drafts the prompt for you to generate manually.

## Your rules, the judge and learning (`--mode rubric-setup`, `judge`, `learn`)

These three modes read and write the author's memory folder: **rubric.md**
(their rules, each `severe` or `mild`), `gold/` (approved finals), **choices.md**
and **profile.md** (pass threshold, gold size, round cap). Where the folder
lives, what each file holds and the rule that **rubric.md** changes only on the
author's explicit yes: `../../references/memory.md`.

- `yt-community-post-writer --mode rubric-setup` builds the first rubric from the author's edits
  to past drafts, or from 2-3 posts they wrote by hand with their sources:
  `sub-skills/rubric-setup.md`.
- `yt-community-post-writer --mode judge` checks a draft against the rubric and the gold posts in
  a context that did not write it, at most 3 revise-and-judge rounds:
  `sub-skills/judge.md`. The writing skills in this bundle hand their drafts here
  before the approval card.
- `yt-community-post-writer --mode learn` compares an approved draft with what the author actually
  published, saves the final to `gold/` and proposes rubric amendments:
  `sub-skills/learn-from-edits.md`.

This skill hosts the modes because the bundle has no separate humanizer; they
judge any draft the bundle writes (a community post, a description, a script).

Triggers: "build my rules", "judge my draft", "check this against my rubric",
"learn from what I posted".

## Related skills

- `yt-content-planner` - schedule community posts between uploads
- `yt-title-optimizer` - when the post is teasing a specific video
