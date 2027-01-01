# 🎬 ClipFlow AI — Automated 2D Animation & Video Generation Engine

![Status](https://img.shields.io/badge/Status-Public%20Beta-orange?style=flat-square)
![Version](https://img.shields.io/badge/Version-v1.0--beta-blue?style=flat-square)
![Security](https://img.shields.io/badge/Security-Hardened-brightgreen?style=flat-square)

> Architectural overview for **ClipFlow AI** (Telegram Bot + Mini App). Production source code is private.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    U[Mini App<br/>localStorage draft] --> API[FastAPI + Bot<br/>Balance & 6/hr limit]
    API --> MOD[Moderation<br/>0 token / block]
    MOD --> LLM[LLM: DeepSeek V4.1 Flash / Hybrid<br/>Free script • Sonnet 5.6 reserved]
    LLM --> RCE[RCE & Sandbox Guard<br/>Local filter]
    RCE --> TTS[TTS: Standard 10 Clip<br/>ElevenLabs 20 Clip]
    TTS --> REM[Remotion + FFmpeg<br/>1080×1920 MP4]
    REM --> U
```

| Stage | Model / Layer | Token / Cost |
| :--- | :--- | :--- |
| **Guard** | Moderation + Rate Limit | 0 token (6 scripts/hr) |
| **Script & 2D** | DeepSeek V4.1 Flash / Hybrid | Free (OpenRouter tokens) |
| **Pro Code** | Claude Sonnet 5.6 | Reserved / higher token |
| **Voice** | Standard TTS / ElevenLabs | 10 Clip / 20 Clip (on order) |
| **Render** | Remotion + FFmpeg | Server compute (1 free retry) |

---

## 🛡️ Security & Cost Highlights

- **Pre-check gate:** Blocks insufficient balance, rate-limit abuse, NSFW/jailbreak prompts, and unsafe code before generation.
- **Draft persistence:** Keeps scripts in `localStorage` across reloads to avoid wasting LLM tokens.
- **Server billing:** Charges Clip balance only when a video job is submitted.

---

## 🚀 Live Demo

**[@ClipFlow_robot](https://t.me/ClipFlow_robot)**
