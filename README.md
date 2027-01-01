# clipflow-ai
![Status](https://img.shields.io/badge/Status-Public%20Beta-orange?style=flat-square)
![Version](https://img.shields.io/badge/Version-v1.0--beta-blue?style=flat-square)
Automated AI 2D Animation &amp; Video Generation Platform (Telegram Bot + Mini App)
# 🎬 ClipFlow AI — Automated 2D Animation & Video Generation Engine

> **Note:** This repository serves as an architectural overview and showcase for **ClipFlow AI**. The production source code is kept private.

**ClipFlow AI** is an automated end-to-end video production platform built as a Telegram Bot and Mini App. It transforms a simple text prompt into a fully voiced, 1080×1920 animated 2D video (YouTube Shorts / Instagram Reels) in under 60 seconds.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U[👤 User / Telegram Mini App] -->|Prompt & Voice Selection| BOT[🤖 Telegram Bot & FastAPI Backend]
    BOT -->|1. Content Safety Check| MOD[🛡️ Moderation Layer<br/>Gemini Flash Lite]
    MOD -->|Approved| Q[(⚙️ Task Queue & SQLite DB)]
    
    Q -->|2. Pick Job| W[⚡ Background Worker]
    
    subgraph AI_PIPELINE [AI Generation Pipeline]
        W -->|3. Script & 2D SVG/JSX Code| LLM[🧠 OpenRouter LLMs<br/>Claude / DeepSeek]
        W -->|4. Natural Voiceover| TTS[🎙️ ElevenLabs TTS]
    end
    
    LLM -->|Validated React/SVG Code| REM[🎞️ Remotion Render Engine<br/>Headless Chromium + FFmpeg]
    TTS -->|MP3 Audio Track| REM
    
    REM -->|5. Final 1080x1920 MP4| BOT
    BOT -->|6. Deliver Video| U
```

---

## ⚙️ Key Technical Highlights

* **Multi-Model LLM Routing:** Dynamically routes requests via OpenRouter with cost-optimized provider sorting (`sort: price`) and token guardrails.
* **Programmatic 2D Animation:** Generates custom React/TypeScript + inline SVG animations rendered server-side using **Remotion**.
* **Natural Uzbek Voiceovers:** Integrated with **ElevenLabs TTS** with multiple curated voice profiles.
* **Asynchronous Processing:** Decoupled FastAPI backend and background worker architecture for fast API responses (`< 0.2s`) while handling heavy video rendering asynchronously.
* **Built-in Economy & Admin Analytics:** Virtual coin balance management, automated moderation, and real-time usage tracking.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Bot** | Python, FastAPI, Aiogram / Telegram Bot API |
| **Video & Animation** | Remotion (React, TypeScript), Inline SVG, FFmpeg |
| **AI & Audio** | OpenRouter API (Claude, DeepSeek, Gemini), ElevenLabs TTS |
| **Database & Infra** | SQLite (WAL mode), Linux VPS, Systemd, Nginx |

---

## 🚀 Live Demo

Try it directly on Telegram: **[@ClipFlow_robot](https://t.me/ClipFlow_robot)**
---

## 🗺️ Roadmap (Upcoming Features)

- [x] **Core Engine (Beta):** Text-to-2D animated video generation with Uzbek TTS (Telegram Bot + Mini App)
- [ ] **YouTube Auto-Upload:** Direct video publishing to YouTube Shorts via YouTube Data API v3 from inside the Mini App
- [ ] **AI Video Consultant:** Built-in AI assistant for viral hooks, script optimization, and content strategy
- [ ] **AI Image Generation:** Dedicated image generation module for thumbnails, scenes, and visual assets
- [ ] **Cross-Platform Expansion:** Standalone Web platform and Android (`.apk`) application
