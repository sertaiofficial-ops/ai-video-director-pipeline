# SERTAI AI Video Director Pipeline

Plan new music video scenes, adapt a visual reference to your own characters, and turn prepared prompts into clips with a tool of your choice.

## Easiest way to use it (no API, no code)

| I want to… | Start here | What I get |
| --- | --- | --- |
| Adapt the look of a Reel, video, or image | [Graphic DNA](01-graphic-dna/) | A reusable visual brief and, on request, new poster and motion prompts for my character |
| Plan a clip for my song | [Song-to-Clip template](02-motion-poster/prompts/song_to_clip_prompt.md) | A scene plan and matched prompt pairs based on my brief, with optional lyrics or timing |
| Make a clip from prepared prompts or frames | [Motion Poster Production](02-motion-poster/) | Manual production steps, optional official Google APIs, or a local FFmpeg motion poster |

[Follow the quick start](START_HERE.md) for a fresh prompt test. When combining the paths, the reference guides the look and the song brief guides scene ideas and pacing. [Lyric Video Engine](https://github.com/sertaiofficial-ops/lyric-video-engine) is a separate tool for displaying timed lyrics.

[![Studio: SERTAI LAB](https://img.shields.io/badge/Studio-SERTAI%20LAB-black)](https://sertaiofficial.com)
[![Website: sertaiofficial.com](https://img.shields.io/badge/Website-sertaiofficial.com-blue)](https://sertaiofficial.com)
[![Target: Song-to-Video Continuity Pipeline](https://img.shields.io/badge/Target-Song--to--Video%20Continuity%20Pipeline-purple)](#concrete-pipeline-demo-destiny-poison-echoes)
[![YouTube: @sertai.official](https://img.shields.io/badge/YouTube-%40sertai.official-red)](https://www.youtube.com/@sertai.official)

<p align="center">
  <a href="examples/echoes-led-head/"><img src="examples/echoes-led-head/poster.png" alt="Poster: Echoes, Destiny Poison (After Hours) EP" width="480"></a>
  <a href="examples/echoes-led-head/clip.mp4"><img src="examples/echoes-led-head/clip.gif" alt="Clip: Echoes" width="200"></a>
</p>

<p align="center"><em>Echoes, Destiny Poison (After Hours) EP: poster and clip (<a href="examples/echoes-led-head/clip.mp4">full MP4</a>).</em></p>

## Concrete pipeline demo: Destiny Poison, Echoes

| | |
|---|---|
| **Input** | Lyric segment and mood from *Echoes* (Destiny Poison (After Hours) EP) |
| **Output 1** | High-res poster prompt (Midjourney / Banana Pro): [`poster_prompt.txt`](examples/echoes-led-head/poster_prompt.txt) |
| **Output 2** | First-frame image-to-video motion prompt (Runway Gen-3 / Kling / Luma / Veo): [`video_prompt.txt`](examples/echoes-led-head/video_prompt.txt) |
| **Result** | [`poster.png`](examples/echoes-led-head/poster.png) + [`clip.mp4`](examples/echoes-led-head/clip.mp4) |

## Example / Demo: Destiny Poison, Echoes

| Step | File |
|---|---|
| Poster prompt | [`poster_prompt.txt`](examples/destiny-poison-echoes/poster_prompt.txt) |
| Video prompt | [`video_prompt.txt`](examples/destiny-poison-echoes/video_prompt.txt) |
| Poster | [`poster.png`](examples/destiny-poison-echoes/poster.png) |
| Motion poster | [`motion_poster.mp4`](examples/destiny-poison-echoes/motion_poster.mp4) |
| Walkthrough | [`README.md`](examples/destiny-poison-echoes/README.md) |

More: [`examples/rain-noir-series/`](examples/rain-noir-series/) (4 posters + 3 clips, one locked character), [`examples/signal-demo/`](examples/signal-demo/) (8 s vertical clip with music, from one keyframe), [`examples/mira/`](examples/mira/) (locked female character: reference card + continuity shots), [`examples/rain-street/`](examples/rain-street/) (poster + 10 s clip) and dry-run outputs in [`examples/`](examples/).

## Requirements (optional, automation only)

Only needed if you want to run the scripts. For the manual, no-API route you need none of this.


- Python 3.10+, `ffmpeg` / `ffprobe` on PATH
- `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) for Banana Pro image and Gemini Omni video
- For Veo: Google Cloud project with billing, Vertex AI API on, `gcloud auth application-default login`, `GOOGLE_CLOUD_PROJECT` / `GOOGLE_CLOUD_LOCATION`

```bash
git clone https://github.com/sertaiofficial-ops/ai-video-director-pipeline && cd ai-video-director-pipeline
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # your own values, never commit .env
```

## Repository layout

```
01-graphic-dna/     skill, DNA findings, character consistency research, reference images
02-motion-poster/   prompts (20+20, chain, split), src (automation), API skill, docs, keyframes
examples/           Echoes (poster, motion poster, prompts), Rain Noir series, Signal demo, MIRA, Rain Street, dry-run JSON
```

---

Built by **SERTAI LAB** for SERTAI's *Destiny Poison (After Hours)* EP. © 2026 SERTAI LAB — MIT License
