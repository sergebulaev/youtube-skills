# Operating rules

How every skill in this bundle works: the approval flow, how to run the
bundle's code, how YouTube URLs map, and the gotchas that break a publish.
Every `skills/*/SKILL.md` tells the agent to read this file before it starts;
the voice rules are in `voice-rules.md` next to it, and where the author's own
files live is in `memory.md`.

Contents
- The approval flow
- Running the bundle's code
- YouTube is video-first
- How YouTube URLs map
- Reading YouTube data
- Known gotchas

## The approval flow

Every action-taking skill follows three steps:

1. **Parse the input.** A YouTube URL goes through `lib/url_parser.py` for the
   video id, Short id, channel, or handle.
2. **Draft.** Apply the skill's formulas and `voice-rules.md`, and show the
   draft.
3. **Wait for approval.** Nothing is uploaded, scheduled or changed until the
   user replies "publish", "yes", or asks for edits. With no Publora key the
   approved draft comes back as a copy-paste block for YouTube Studio.

## Running the bundle's code

The code lives in the bundle, not in the working folder. In a Claude Code
plugin the bundle root is `${CLAUDE_PLUGIN_ROOT}` (the skill text shows the
real path); in a git clone or the Codex package it is two folders up from the
skill's folder. Below, `$B` stands for that root. Use the absolute path; the
variable is not set in the shell.

```bash
# once, for publishing and reading (the memory script needs nothing)
python3 -m pip install -r "$B/requirements.txt"

# parse a URL
PYTHONPATH="$B" python3 -c 'from lib import parse_youtube_url; print(parse_youtube_url("https://youtu.be/VIDEO_ID"))'

# read comments or stats (needs YOUTUBE_API_KEY; without it, ask the user to paste)
PYTHONPATH="$B" python3 -c 'from lib import YouTubeClient; print(YouTubeClient().fetch_video_stats("VIDEO_ID"))'

# publish an approved video draft: Publora key set and video_path given, else it
# returns the manual upload brief instead
PYTHONPATH="$B" python3 -c 'import lib; print(lib.publish(kind="video", draft_text=open("description.txt").read(), target_url="https://studio.youtube.com", title="Title", video_path="video.mp4"))'

# where the author's memory is, and which Voice Profile to read
python3 "$B/scripts/memory.py" where --plugin-data "<the skill's CLAUDE_PLUGIN_DATA path>"
```

`.env` is read from the working folder. Keys and what each unlocks are in
`README.md` and `.env.example`.

## YouTube is video-first

Every published post needs one video file, which the user supplies. The skills
write the title, description, hook script and thumbnail brief; the user brings
the .mp4. On approval the upload follows the Publora flow:

1. `create-post` with no scheduledTime creates a **draft** and returns a `postGroupId`
2. `get-upload-url` returns a pre-signed S3 URL
3. PUT the video to S3
4. `update-post/:postGroupId` sets the scheduledTime (and any YouTube settings)

A custom thumbnail is set **after** the draft exists, via `update-post`, never
on `create-post`. Community-tab posts and polls have no Publora endpoint and no
public API, so `yt-community-post-writer` always returns a copy-paste block.

## How YouTube URLs map

| URL shape | Parsed to |
|---|---|
| `https://www.youtube.com/watch?v=VIDEO_ID` | video_id, type `video` |
| `https://youtu.be/VIDEO_ID` | video_id, type `video` |
| `https://www.youtube.com/shorts/VIDEO_ID` | video_id, `is_short: true`, type `short` |
| `https://www.youtube.com/live/VIDEO_ID`, `/embed/VIDEO_ID` | video_id, type `video` |
| `https://www.youtube.com/@handle` (any script, not only ASCII) | handle, type `channel` |
| `https://www.youtube.com/channel/UC...` | channel_id, type `channel` |
| `https://www.youtube.com/user/NAME`, `/c/NAME` | type `channel`, canonical URL keeps `/user/` or `/c/` |

`lib/url_parser.parse_youtube_url(url)` returns `{video_id, handle, channel_id,
is_short, url_type, canonical_url}`.

## Reading YouTube data

`yt-audience-insights` and the planner read comments, video and channel stats
and trending through the YouTube Data API v3, gated on `YOUTUBE_API_KEY`. That
is Google's API, not Apify, so there is no connector path on claude.ai: ask the
user to paste titles, stats or comments and say why. With neither key nor
paste, do not estimate the numbers.

## Known gotchas

- **A video is required.** A text-only YouTube post is accepted by
  `create-post` but fails at publish with `VIDEO_REQUIRED`. Always use the
  draft, upload, schedule flow. A community post is the exception (no
  endpoint, copy-paste).
- **Title defaults to empty.** Without `platformSettings.youtube.title`,
  YouTube takes the first 70 chars of the content. Always set it.
- **Content becomes the description.** The `content` sent is the video
  description; the title is separate, in `platformSettings`.
- **Thumbnail needs a postGroupId.** Create the draft, upload the thumbnail
  (verified channel, JPEG/PNG up to 2 MB), then `update-post`. A rejected
  thumbnail does not block the video.
- **Publora caps uploads at 512 MB**, though YouTube allows far larger.
  Compress, or use the dashboard for bigger files.
- **CTR is only half the product.** A title that over-promises and loses the
  first 30 seconds is punished harder than a modest one. Pair every title with
  a hook that keeps it.
