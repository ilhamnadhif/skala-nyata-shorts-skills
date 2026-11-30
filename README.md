# Skala Nyata — YouTube Shorts Automation Skills

End-to-end **100% code-driven** YouTube Shorts documentary production & publishing skills (zero CapCut required), built for Node.js + FFmpeg + Gemini TTS + TernaryCode browser automation.

## Included Skills

### 1. `skills/real-footage-shorts-director/`
Full vertical (`9:16`, `55–76s`) real-footage documentary production pipeline:
- **Strict `"TES WAH! 2-of-4"` Topic Gate & 12-Source Legal 4K Footage Library** (CERN, NASA/SVS, ESA, ESO, NOAA/PMEL, USGS, NPS/USFWS, DVIDS U.S. DoD Public Domain, Wikimedia Commons, Internet Archive, Pexels/Pixabay, YouTube CC-BY with foreign-text QA gate).
- **Calm Authoritative Indonesian Gemini TTS (`125–135 WPM`)** + multi-model word alignment + `silencedetect` drift check (`scripts/tts_gemini.mjs`).
- **Smart Hybrid Framing** (`scripts/render_episode.mjs`): full-bleed `9:16` + `fitWide` (16:9 preserve), `dualSplit` (uncropped dual `1080×608` comparison), and native 4K virtual `pan`.
- **Anti-AI-Slop Graphics & Optional Mixed-Media Photo Collages:**
  - `scripts/build_infographic.mjs` — code-validated `split` & `scale` overlays (hard-rejects text essays, eyebrows, footnotes, pitch-black voids).
  - `scripts/build_scale_collage.mjs` — optional story-driven Vox/Johnny Harris tactile archival photo collage (`height`, `balance`, `height_to_balance`, `size_pair` with curated CC0/PD assets in `assets/editorial/`, 10fps paper boil, zero neon/glow).
- **Frameless Editorial Karaoke Subtitles** (`scripts/build_captions.mjs`) via `opentype.js` + `Montserrat-Black.ttf`.
- **4-Track Cinema Audio (`-14 LUFS`)** (`scripts/build_audio.mjs`): broadcast-EQ voice + real clip foley + sidechain-ducked BGM + organic SFX (`boom`, `whoosh`, `tick`, `riser`, `paper_slide`, `scale_clack`, `scale_lock`).
- **Hardened Anti-Decay QA Gate** (`scripts/qa_storyboard.mjs`): verifies `1080×1920`, audio, real `blackdetect`, and `ebur128` LUFS (fails fast with exit code `1` on defects) + generates BOTH a 25-frame chronological storyboard and a high-res 6-frame Start–Middle–End anti-decay audit strip (`_decay6.jpg`).
- **Daily Packager & Anti-Duplicate Ledger** (`scripts/package_daily.mjs`) + optional official YouTube Data API v3 uploader (`scripts/upload_youtube.mjs`).

### 2. `skills/youtube-shorts-browser-uploader/`
Idempotent YouTube Studio browser uploader skill for TernaryCode MCP (`ternarycode_ternarycode`):
- Uploads packaged `output/<DD-MM-YYYY>/<video1|video2>/` bundles (`video.mp4` + `youtube_shorts.json`).
- Fills bilingual (ID/EN) Title, Description, Audience, AI disclosure (`No`), Tags, waits for copyright checks, publishes (`Public` / `Unlisted` / `Schedule`), auto-posts & pins the first 2-camp debate comment, and writes an idempotent `upload_receipt.json`.
- Enforces the **Zero-Compromise 10/10 Quality Gate Lock** (never force-uploads unverified or decaying videos).

## Prerequisites
- **Node.js 22+** (uses built-in `fetch` & `WebSocket`)
- **FFmpeg 7+** (`ffmpeg` & `ffprobe` in `PATH`)
- **yt-dlp** (optional fallback for verified CC-BY clips)
- **Chrome / Edge / Chromium** (only needed when an episode uses `build_scale_collage.mjs`)
- **Environment variable:** `GEMINI_API_KEY` (set in your OS environment — never commit API keys!)

## Installation
1. Copy both skill folders into your local Gemini/Antigravity skills directory:
   ```powershell
   Copy-Item -Recurse .\skills\real-footage-shorts-director "$env:USERPROFILE\.gemini\config\skills\"
   Copy-Item -Recurse .\skills\youtube-shorts-browser-uploader "$env:USERPROFILE\.gemini\config\skills\"
   ```
2. In your video workspace directory, install `opentype.js` and initialize your episode ledger:
   ```powershell
   npm install opentype.js
   Copy-Item .\templates\episodes_history.template.json .\episodes_history.json
   ```
3. Set `GEMINI_API_KEY` in your user environment variables.
