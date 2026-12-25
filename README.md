# FFmpeg 9:16 Vertical Auto-Cropper (Free Starter)

A tiny zero-cost script to convert any horizontal 16:9 video into a 1080×1920 vertical Short/Reel with burned-in `.srt` subtitles using `ffmpeg`.

## Usage

```bash
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih:(iw-ih*9/16)/2:0,scale=1080:1920,subtitles=subs.srt" -c:v libx264 -preset fast -crf 23 -c:a aac short.mp4
```

## Want Full End-to-End Automation?

Upgrade to the **Automated Faceless Clipping Factory ($39)** on Gumroad to get:
- Automatic transcription via local **faster-whisper** ($0 API cost)
- Smart highlight picker + **Ollama** viral title & hashtag generator
- 2 ready-to-import **n8n workflows** with **1-Click Telegram Approval Gate**
- Ready-to-post `manifest.json` queue

> **Get the Full Factory ($39):** https://redabuzz.gumroad.com/l/faceless-clipping-factory
> **Or grab the Complete Self-Hosted AI Factory Bundle ($69 — includes the Zero-Cost Local AI Stack):** https://redabuzz.gumroad.com/l/complete-ai-factory-bundle
