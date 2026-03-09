# chat-with-youtube

> Transcribe YouTube videos, extract dense screenshots, and chat with the content using Claude (or any LLM).

No API keys. No cloud services. Just **yt-dlp** + **ffmpeg** + **claude CLI** — all free and local.

Built by [AugmentedMike](https://github.com/augmentedmike) as part of the [MiniClaw](https://miniclaw.bot) agentic OS project.

---

## What it does

1. **Downloads the transcript** from YouTube's auto-captions via yt-dlp (fast, no Whisper needed)
2. **Extracts screenshots** at regular intervals — 1 per 30 seconds by default, fully configurable
3. **Builds a `manifest.json`** linking each screenshot to its transcript segment — structured for LLM context
4. **Launches an interactive Claude session** with the full transcript + screenshot paths loaded into context

Agents and humans can use the manifest to ask questions about specific timestamps, extract knowledge, write summaries, build study guides, or anything else.

---

## Install

**Requirements:** Python 3.8+, yt-dlp, ffmpeg, claude CLI

```bash
# Install yt-dlp and ffmpeg
brew install yt-dlp ffmpeg          # macOS
# apt install yt-dlp ffmpeg         # Ubuntu/Debian

# Install claude CLI
# → https://claude.ai/download (Claude Code)

# Install chat-with-youtube
git clone https://github.com/augmentedmike/chat-with-youtube
cd chat-with-youtube
chmod +x chat-with-youtube
ln -s $(pwd)/chat-with-youtube ~/.local/bin/chat-with-youtube
```

---

## Usage

### Process a video (transcript + screenshots)

```bash
chat-with-youtube process https://youtube.com/watch?v=EKG9kX86u0s
```

For an 8-minute video this produces ~16 screenshots (1 per 30s). Adjust the interval:

```bash
# 1 screenshot every 10 seconds (denser — good for tutorials)
chat-with-youtube process https://youtube.com/watch?v=EKG9kX86u0s --interval 10

# 1 screenshot every 60 seconds (lighter — good for talks)
chat-with-youtube process https://youtube.com/watch?v=EKG9kX86u0s --interval 60
```

### Transcript only (fast — no video download)

```bash
chat-with-youtube transcribe https://youtube.com/watch?v=EKG9kX86u0s
```

Skips the video download entirely. Just yt-dlp subtitles → clean markdown transcript. Returns in seconds.

### Chat with a video

```bash
# Process + open interactive Claude session in one command
chat-with-youtube chat https://youtube.com/watch?v=EKG9kX86u0s

# Chat with an already-processed video
chat-with-youtube chat ~/am/media/youtube/EKG9kX86u0s/
```

Claude gets the full transcript and all screenshot file paths in context. Ask it anything:

```
> What's the main argument of the video?
> Summarize the section around 3:30
> What's shown in screenshot 005_02m30s.jpg?
> Write study notes from this video
```

### Agent / non-interactive mode

Pipe a question in — returns Claude's answer to stdout:

```bash
echo "What are the 5 most important takeaways?" | \
  chat-with-youtube chat https://youtube.com/watch?v=EKG9kX86u0s --agent

# Or with --question flag
chat-with-youtube chat /path/to/video/dir --agent \
  --question "List every tool mentioned in this video"
```

### Manifest

The `manifest.json` is the key artifact for agent use. Each segment links a screenshot to its transcript lines:

```bash
chat-with-youtube manifest ~/am/media/youtube/EKG9kX86u0s/
```

```json
{
  "title": "Google's New CLI Is The Missing Piece for Claude Code",
  "url": "https://www.youtube.com/watch?v=EKG9kX86u0s",
  "screenshot_count": 17,
  "transcript_lines": 479,
  "segments": [
    {
      "index": 1,
      "seconds": 0,
      "timestamp": "00:00:00",
      "screenshot": "0001_00m00s.jpg",
      "screenshot_path": "/path/to/screenshots/0001_00m00s.jpg",
      "transcript": [
        { "seconds": 0, "timestamp": "00:00:00", "text": "hey what's going on everyone..." }
      ]
    }
  ]
}
```

---

## Output structure

```
~/am/media/youtube/<video-id>/
├── transcript.md       # clean timestamped transcript (markdown)
├── transcript.txt      # tab-separated: HH:MM:SS\ttext (for piping)
├── manifest.json       # structured segments + screenshot paths for agents
├── subtitles/          # raw VTT/SRT from yt-dlp
├── video/              # downloaded mp4 (1080p max)
└── screenshots/
    ├── 0001_00m00s.jpg
    ├── 0002_00m30s.jpg
    ├── 0003_01m00s.jpg
    └── ...
```

Screenshots are 1280px wide JPEG, aspect ratio preserved, ~50-150KB each.

---

## Why not Whisper?

YouTube's auto-captions are fast, free, and already have timestamps. yt-dlp fetches them in seconds — no GPU required. For videos without captions, you can swap in Whisper as a fallback; the manifest format stays the same.

---

## Use cases

- **Learning** — dense screenshot coverage of tutorials means you never lose the visual context
- **Research** — extract all mentions of a topic across a long talk
- **Content** — generate show notes, summaries, or blog posts from videos
- **Agents** — load the manifest into an agent's context so it can reason about video content without watching it

---

## Related projects

- **[MiniClaw](https://miniclaw.bot)** — the agentic OS this was built for. Plugins, crons, agents running on a Mac Mini.
- **[OpenClaw](https://github.com/augmentedmike/openclaw)** — the open-source runtime MiniClaw is built on.
- **[AugmentedMike](https://blog.helloam.bot)** — the blog where we write about building this stuff.
- **[augmentedmike on GitHub](https://github.com/augmentedmike)** — all public repos.

---

## License

MIT
