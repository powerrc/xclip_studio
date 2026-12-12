# Xclip Studio

Turn a full soccer match recording into approved clips, zoomed replays and highlight reels. Xclip Studio is a Windows 11 desktop app that runs on your own PC, with an optional AI model to speed up review.

**Download and details: https://xclip.powerrc.net**

![Review screen with the match video, event timeline and an AI-flagged goal candidate](https://xclip.powerrc.net/img/02-review-ai-candidates.webp)

## What it does

You record a match with a sideline camera, including an auto-tracking one. Xclip Studio finds the likely goals, shots and saves, you confirm each one, and it exports the result as replays and reels.

- Import the camera files for each half. They are joined into one match timeline.
- Proxy files, player and ball detection, and highlight candidates run in the background, one stage after another.
- Review every candidate and approve or reject it. Only approved moments become clips.
- Render zoomed replays that follow the ball or a chosen player.
- Combine clips into a reel, or export each clip on its own.

## Workflow

| Stage | What happens |
| --- | --- |
| Import | Create a match and add the camera files for each half. |
| Analyze | Proxy, detect, candidates and optional AI review run in sequence, with progress per video. |
| Review | Approve, reject or mark clips on the match timeline. |
| Export | Build a reel, export all clips, or make player reels. |

![Library screen listing a match with two videos at different analysis stages](https://xclip.powerrc.net/img/01-library-workflow.webp)

## Features

### Review candidates quickly

Click a candidate to jump to the moment. Solo mode plays only that event so you can judge it without scrubbing.

- `A` approves, `R` rejects, `M` marks a clip at the current frame.
- Set In and Out points, then add the clip to a reel.
- Playback speed goes down to 0.25x.
- Filter by goals, shots, saves, or what still needs review.

### Zoom replays

The replay editor crops in on the action and follows the ball, or a player you pick.

- 16:9 or 9:16 output.
- Zoom, slow-motion, smoothing and deadzone controls.
- Stabilization and an optional spotlight freeze callout.
- A warning when the zoom level will soften the image.
- Draft renders for checking, Final renders for keeping.

![Replay editor following the ball with zoom, smoothing and deadzone controls](https://xclip.powerrc.net/img/03-replay-zoom-editor.webp)

### Players and jersey numbers

Tracks are grouped into two teams by shirt color, then jersey numbers are read from the video. A read is only a suggestion until you confirm it, and confirming locks its tracks.

- Review the evidence stills and source time behind every read.
- Merge duplicate numbers into one player.
- Build a roster and make player reels.

![Players workbench with jersey number reads for two teams](https://xclip.powerrc.net/img/04-players-clusters-roster.webp)

### Reels and export

Tick clips in the order you want them, set the format, and export.

- 16:9 or 9:16, with optional transitions.
- Title card and an optional music track.
- Goal plus instant slow-motion replay, and cheer stingers on goals.
- Final or fast 720p draft quality.
- Match CSV and chapters for your own archive.

![Reels screen with clip selection, format options and export buttons](https://xclip.powerrc.net/img/05-reels-export.webp)

## AI assist is optional

Without an AI model you can still import, review by hand, mark clips and export. With one, the app can:

- Explain why a moment was flagged, with a short note and a confidence score.
- Help read jersey numbers from player tracks.

The default provider is a local model served by LM Studio. You can point the app at another provider by setting a base URL, API key and model name. Cloud providers receive video frames, so choose one only if you are comfortable with that.

![VLM settings with provider, base URL, API key and model](https://xclip.powerrc.net/img/06-vlm-settings.webp)

## Requirements and performance

- Windows 11 only.
- Tested on an AMD GPU (Radeon RX 7900 XTX). NVIDIA GPUs are untested because I don't have one to verify with. It should work, but there is no guarantee. Reports are welcome.
- On a Ryzen 9 9950X3D with 64 GB RAM and an RX 7900 XTX, a 20-minute video takes about 10 minutes to process. Your times will vary with hardware and settings.
- An AI model is not required. For the default local option, install [LM Studio](https://lmstudio.ai) and load a vision model.

## Built with Rust

The core engine is written in Rust. Everything runs on your machine, and your videos, clips and match data stay in your workspace folder. Nothing is uploaded unless you choose a cloud AI provider.

## Known limits

Highlight candidates and jersey reads are suggestions and will not always be right, especially for distant or small players. Everything goes through a confirm step, and choices you confirm are not overwritten by later automatic steps.

## Feedback

Questions, bug reports, feature requests and test results (especially on NVIDIA GPUs) are welcome on Reddit: [https://www.reddit.com/r/XbotGo_Users/s/ZkekmFgpM4](https://www.reddit.com/r/XbotGo_Users/s/ZkekmFgpM4)
