# Copy Any Video's Editing Style (AI Editor Skill)

A portable, model-agnostic AI video editing and style-cloning skill (`copy-video-style`) configured for **Kiro CLI**, **OpenMausBot**, and **Google Antigravity**.

Paste any reference video link (YouTube, Instagram, TikTok) or local video file. The AI studies it frame-by-frame like a senior editor, extracts exact colors, typography, timing, and motion curves into a structured Style Card, transcribes speech with word-level precision via **Soniox**, and renders a brand-new sample video in that exact style.

## What You Get
- **Style Card (`.md`):** A detailed breakdown of exact hex colors, fonts, safe zones, cut pacing, easing curves, and signature motion moves.
- **Rendered Sample Video (`.mp4`):** A freshly generated example built from scratch via HyperFrames using your own topic and assets—never copying the original video's footage or branding.
- **Reusable Skill Library (`SKILL.md`):** Saved as pure, portable Markdown skills so every style preset works seamlessly across Kiro today and Google Antigravity later.

## Workspace & Stack
- **Models:** Kiro CLI (`claude-opus-5.5`, `claude-sonnet-5.5`) / Google Antigravity (Gemini)
- **Transcription Engine:** Soniox Speech-to-Text (`stt-async-v6`) for word-level timestamps (`start_ms` / `end_ms`) and speaker diarization
- **Video & Rendering Pipeline:** `ffmpeg`, `ffprobe`, `yt-dlp`, `Node.js`, `HyperFrames`, and `chrome-headless-shell`

### Folder Structure (`AI Editor/`)
- `assets/` — Reference videos, raw footage, extracted frame sheets, fonts, and overlays
- `exports/` — Rendered MP4 previews, style cards, word-timed `.words.json`, and `.srt` captions
- `skills/` — Master portable library of cloned and custom-built `SKILL.md` presets
- `required-skills/` — Environment verification scripts (`check_env.sh`), tool manifest, and `soniox_transcribe.mjs`

## Quick Start
Install the skill into your agent's skills folder (`~/.kiro/skills/`, `~/.claude/skills/`, or your Antigravity workspace):

```bash
git clone --depth 1 [https://github.com/sohanbasantani5/Copy-Any-Style.git](https://github.com/sohanbasantani5/Copy-Any-Style.git) ~/Copy-Any-Style
