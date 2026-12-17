# Video QC, EBU R128 Loudness & Contact Sheet MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hojicha39-video-qc-loudness-mcp-e20381f8/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hojicha39-video-qc-loudness-mcp-e20381f8)

[![Apify Store](https://img.shields.io/badge/Apify%20Store-Listed-00C853?logo=apify)](https://apify.com/alpery/video-qc-loudness-mcp)
[![MCP Remote](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://mcp.apify.com/?tools=alpery/video-qc-loudness-mcp)
[![Video QC, EBU R128 Loudness & Contact Sheet MCP connector](https://glama.ai/mcp/connectors/com.apify.mcp/video-qc-ebu-r128-loudness-and-contact-sheet/badges/score.svg)](https://glama.ai/mcp/connectors/com.apify.mcp/video-qc-ebu-r128-loudness-and-contact-sheet)
[![License: MIT](https://img.shields.io/badge/Docs%20License-MIT-yellow.svg)](LICENSE)

Deterministic **FFprobe / FFmpeg Video & Audio Delivery QC, EBU R128 Loudness (LUFS / True Peak), Anomaly Detection, and Visual Contact-Sheet Generator** exposed as a hosted remote **Model Context Protocol (MCP)** server and REST API on Apify.

Built for **AI video pipelines (Veo, Sora, Kling, Remotion)**, **YouTube/TikTok/Reels automation**, **4K microstock contributors**, **broadcast engineers**, and **podcast automation** — 0% web scraping, deterministic `PASS / WARN / FAIL` grading.

- **Apify Store Page:** https://apify.com/alpery/video-qc-loudness-mcp
- **Remote MCP Endpoint:** `https://mcp.apify.com/?tools=alpery/video-qc-loudness-mcp`

---

## Quick Connect (MCP)

### Claude Code
```bash
claude mcp add --transport http video-qc-loudness "https://mcp.apify.com/?tools=alpery/video-qc-loudness-mcp"
```

### Cursor / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "video-qc-loudness": {
      "url": "https://mcp.apify.com/?tools=alpery/video-qc-loudness-mcp"
    }
  }
}
```
*(Authenticate via Apify OAuth or pass `Authorization: Bearer <APIFY_TOKEN>`.)*

---

## Key Capabilities

- **FFprobe Technical Inspection:** container, video/audio codecs, resolution, aspect ratio, pixel format (`yuv420p` / `yuv422p`), CFR/VFR frame rate, bitrate, duration.
- **EBU R128 Loudness Measurement:** Integrated LUFS, Loudness Range (LRA), True Peak (dBTP), and threshold compliance checks.
- **Anomaly Detection:** dead-air silence segments, black frames, freeze frames, and scene-cut timestamps.
- **Multimodal Visual Contact Sheet:** generates a signed JPEG frame grid (`3x3`, `4x3`, `4x4`) stored in Key-Value Store so vision LLMs can review an entire video in 1 call.
- **9 Built-in Delivery Profiles:** `youtube_shorts`, `youtube_long`, `tiktok`, `instagram_reels`, `adobe_stock_4k`, `shutterstock_4k`, `broadcast_ebu_r128`, `podcast_audio`, and `custom`.
- **Zero-Input Synthetic Self-Test:** leave `mediaUrls` empty with `syntheticSelfTest: true` to verify the full pipeline immediately.

---

## Live One-Click Presets (Apify Saved Tasks)

1. [YouTube Shorts & Reels -14 LUFS Video QC Auditor](https://apify.com/alpery/video-qc-loudness-mcp/examples/video-qc-loudness-mcp-task)
2. [TikTok & Instagram Reels Delivery QC Auditor](https://apify.com/alpery/video-qc-loudness-mcp/examples/tiktok-instagram-reels-delivery-qc-auditor)
3. [Adobe Stock 4K Loop & Artifact QC Checker](https://apify.com/alpery/video-qc-loudness-mcp/examples/adobe-stock-4k-loop-artifact-qc-checker)
4. [Broadcast EBU R128 -23 LUFS Loudness Auditor](https://apify.com/alpery/video-qc-loudness-mcp/examples/broadcast-ebu-r128-23-lufs-loudness-auditor)
5. [Podcast Audio -16 LUFS & Silence QC Auditor](https://apify.com/alpery/video-qc-loudness-mcp/examples/podcast-audio-16-lufs-silence-qc-auditor)

---

## Pricing (Pay-Per-Event on Apify)

No monthly subscription — pay only per media file audited (works on Apify's free tier for testing):
- **Media QC & Loudness Audit (`media-qc-audit`):** `$15.00 / 1,000` (`$0.015` per file)
- **Visual Contact-Sheet Render (`contact-sheet-render`):** `$10.00 / 1,000` (`$0.01` per grid)
- **Actor Start (`apify-actor-start`):** `$0.005` per run
