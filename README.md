# Xclip Studio

Turn a full football match into a highlight reel on **Windows 11 (64-bit)**. Mark the plays you want, add a cover and a running score, then export locally. Direct Export works without AI models.

**[Download for Windows](https://github.com/powerrc/xclip_studio/releases)** · [Website](https://xclip.powerrc.net/) · [Questions and feedback on Reddit](https://www.reddit.com/r/XbotGo_Users/comments/1yp9j9l/i_rebuilt_my_free_xbotgo_highlight_editor_xclip/)

Xclip Studio is free to use, with no watermark, subscription, or account required.

![Clips workspace with a 4K match preview, timeline, and clip list](https://xclip.powerrc.net/assets/shots/clips-workspace.webp)

## Make a match highlight reel

1. Open your match footage in **1. Clips**. Press <kbd>I</kbd> at the start of a play and <kbd>O</kbd> at the end. Step through individual frames to fine-tune the cut.
2. Choose which clips to include. Select **Direct Export** to jump straight to **3. Export**.
3. Under **Title Card**, upload a team photo or poster, use **Auto-Pick from Clip**, or choose **Clean Glass**. Adjust the title, duration, and transition into the first clip.
4. Under **Scoreboard**, set the team names, colors, and corner position. Enter a score only when it changes. If a goal makes it 1–0 in clip 3, later clips keep that score until your next update.
5. Under **Output**, choose **Direct Clips Only** and export to MP4, MOV, or MKV. You can keep the source resolution, frame rate, and bitrate.

| Title Card | Scoreboard |
| --- | --- |
| ![Opening cover with a custom match title](https://xclip.powerrc.net/assets/shots/title-card-preview.webp) | ![Corner scoreboard and per-clip score controls](https://xclip.powerrc.net/assets/shots/export-scoreboard.webp) |

### Hardware acceleration

Xclip Studio checks for D3D11VA hardware decoding and tries H.264 encoders in this order — AMD AMF, NVIDIA NVENC, Intel Quick Sync, then Windows Media Foundation. It can copy compatible AAC audio without re-encoding. Actual export speed depends on your hardware, source footage, and effects.

<details>
<summary>View export settings in Dark Frost</summary>

![Output panel with video, audio, and encoder settings](https://xclip.powerrc.net/assets/shots/export-dark-output.webp)

</details>

## Follow a player across clips

Use **2. Player's Reels** when you want viewers to spot one player in a wide shot. You can zoom up to 2.5× and mark the player with a star, ring, or arrow.

![Player Effects workspace with a live preview and marker controls](https://xclip.powerrc.net/assets/shots/player-effects.webp)

1. **Team Grouping** — Label sample crops with keys <kbd>1</kbd>–<kbd>5</kbd>, then review the team assignments for players tracked by RF-DETR and ByteTrack.
2. **Jersey Numbers** — Use a vision model in LM Studio or an external OpenAI-compatible vision API to read jersey numbers. Check uncertain tracks in the 2× follow-cam and fill in unreadable numbers marked `#?`.
3. **Player Effects** — Apply effects by team and jersey number across clips, or adjust a single play. Add transitions and timed subtitles, then choose **Player's Reels Full** in **3. Export**.

> **Review jersey numbers before exporting.** Motion blur, distance, and players blocking one another can lead to incorrect or missing numbers. Local detection and recognition also take extra time and GPU memory. [Read about model options and recognition limits](https://xclip.powerrc.net/players-reels.html#limits).

<details>
<summary>View team confirmation, jersey recognition, and follow-cam screenshots</summary>

![Team confirmation board for reviewing tracked players](https://xclip.powerrc.net/assets/shots/team-confirm.webp)

![Jersey number recognition results and confidence scores](https://xclip.powerrc.net/assets/shots/jersey-ocr.webp)

![Follow-cam viewer for checking a player frame by frame](https://xclip.powerrc.net/assets/shots/jersey-follow-cam.webp)

</details>

## Platform and licensing

Xclip Studio is closed-source freeware for Windows 11 64-bit. It uses Rust, Tauri v2, React, and LGPL FFmpeg sidecars. There are no macOS or Linux builds.
