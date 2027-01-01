# 🎬 ClipFlow AI — Automated 2D Video Generator

![Status](https://img.shields.io/badge/Status-Public%20Beta-orange?style=flat-square)
![Version](https://img.shields.io/badge/Version-v1.0--beta-blue?style=flat-square)

> **Note:** This repository shows the system architecture of **ClipFlow AI**. The source code is private.

**ClipFlow AI** is a Telegram Bot and Mini App that turns a short text idea into a 1080×1920 animated 2D video (for YouTube Shorts & Reels) with voiceover in under 60 seconds.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U([👤 Telegram Mini App<br/>Auto-saves drafts in localStorage]) --> API[🤖 FastAPI Backend & Bot<br/>Checks Balance & 6/hr Limit]

    API --> CHECK{🛡️ Prompt Safety Check<br/>Blocks bad or unsafe topics}
    CHECK -->|Blocked| X1([❌ Rejected • 0 Tokens Used])
    CHECK -->|OK| Q[(⚙️ Task Queue • SQLite)]

    subgraph AI [🧠 AI & Voice APIs]
        direction TB
        Q --> LLM[🧠 OpenRouter API<br/>DeepSeek V4.1 Flash • Hybrid AI<br/>Claude Sonnet 5.6 reserved]
        LLM --> CODE{🔒 Safe Code Check<br/>Blocks unsafe JS code}
        CODE -->|Unsafe| X2([❌ Blocked])
        Q --> TTS[🎙️ Voice APIs<br/>Standard TTS • ElevenLabs API]
    end

    CODE -->|Clean Code| REM[🎞️ Remotion + FFmpeg<br/>Renders 1080×1920 MP4]
    TTS -->|Audio MP3| REM
    REM --> OUT([✅ Video Sent to User])

    classDef client fill:#1e3a8a,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef gateway fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#ffffff;
    classDef check fill:#7c2d12,stroke:#fb923c,stroke-width:2px,color:#ffffff;
    classDef danger fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#ffffff;
    classDef ai fill:#4c1d95,stroke:#a78bfa,stroke-width:2px,color:#ffffff;
    classDef render fill:#14532d,stroke:#4ade80,stroke-width:2px,color:#ffffff;

    class U,OUT client;
    class API,Q gateway;
    class CHECK,CODE check;
    class X1,X2 danger;
    class LLM,TTS ai;
    class REM render;
```

### 💰 Models & Pricing

| Step | Model / API | Cost |
| :--- | :--- | :--- |
| **Script & 2D Code** | **DeepSeek V4.1 Flash** / **Hybrid AI** (OpenRouter API) | **Free** for users (max 6 scripts/hour) |
| **Pro Animation** | **Claude Sonnet 5.6** (OpenRouter API) | Reserved tier |
| **Voiceover** | **Standard TTS** / **ElevenLabs API** | **10 Clip** / **20 Clip** |
| **Video Render** | **Remotion** + **FFmpeg** | Included (**1 free retry** per video) |

---

## 🛡️ Safety & Cost Control

- **Bad Prompt Filter:** Blocks inappropriate topics before calling any AI API, so no tokens are wasted.
- **Safe Code Check:** Scans AI-generated animation code before rendering to make sure it cannot harm the server.
- **Balance & Hourly Limit:** Checks user balance on the backend and limits script generation to **6 per hour**.
- **Auto-Save Drafts:** Saves scripts in `localStorage` so reloading the Mini App does not erase the user's work.

---

## ⚙️ Key Features

- **Smart AI Routing:** Uses OpenRouter API to pick fast, low-cost models (**DeepSeek V4.1 Flash**, **Hybrid AI**, **Claude Sonnet 5.6**).
- **2D Code Animation:** AI writes React + SVG animations, and **Remotion** renders them into HD video on the server.
- **Two Voice Options:** Affordable Standard TTS (10 Clip) and natural **ElevenLabs** voices (20 Clip).
- **Fast Background Worker:** The API responds immediately while a separate worker renders the video in the background.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Bot** | Python, FastAPI, Aiogram / Telegram Bot API |
| **Video Rendering** | Remotion (React, TypeScript), SVG, FFmpeg |
| **AI & Voice APIs** | OpenRouter API (DeepSeek V4.1 Flash, Claude Sonnet 5.6), ElevenLabs API, Edge TTS |
| **Database & Server** | SQLite (WAL mode), Linux VPS, Systemd, Nginx |

---

## 🚀 Live Demo

Try it on Telegram: **[@ClipFlow_robot](https://t.me/ClipFlow_robot)**

---

## 🗺️ Roadmap

- [x] **Core Engine (Beta):** Text-to-2D animated video with Uzbek voiceovers (Telegram Bot + Mini App)
- [x] **Safety & Cost Control:** Prompt filter, safe code check, 6/hr limit, and `localStorage` draft saving
- [ ] **YouTube Auto-Upload:** Publish videos directly to YouTube Shorts via YouTube Data API v3
- [ ] **AI Video Consultant:** Built-in assistant for better hooks, scripts, and video ideas
- [ ] **AI Image Generation:** Generate custom images and thumbnails for scenes
- [ ] **Web & Android App:** Standalone website and `.apk` mobile app
