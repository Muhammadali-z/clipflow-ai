# 🎬 ClipFlow AI — Automated 2D Animation & Video Generation Engine

![Status](https://img.shields.io/badge/Status-Public%20Beta-orange?style=flat-square)
![Version](https://img.shields.io/badge/Version-v1.0--beta-blue?style=flat-square)
![Security](https://img.shields.io/badge/Security-Hardened%20Pipeline-brightgreen?style=flat-square)

> **Note:** This repository serves as an architectural overview and showcase for **ClipFlow AI**. The production source code is kept private.

**ClipFlow AI** is an automated end-to-end video production platform built as a Telegram Bot and Mini App. It transforms a simple text prompt into a fully voiced, 1080×1920 animated 2D video (YouTube Shorts / Instagram Reels) in under 60 seconds.

---

## 🏗️ System Architecture & Security Pipeline

```mermaid
flowchart TD
    U[👤 User / Telegram Mini App<br/>Local Draft Persistence] -->|Prompt & Voice Selection| API[🤖 Telegram Bot & API Gateway]

    subgraph SEC_GATE [🛡️ Security & Cost-Protection Gate]
        API -->|1. Auth & Balance Check| BAL{💰 Balance >= Cost?}
        BAL -->|No| X1[❌ 403 Insufficient Balance]
        BAL -->|Yes| RL{⏱️ Rate Limiter<br/>6 scripts / hour}
        RL -->|Exceeded| X2[❌ 429 Rate Limit]
        RL -->|OK| MOD[🛡️ Moderation Layer<br/>NSFW, Jailbreak, SQLi, Bypass Filter]
        MOD -->|Blocked| X3[❌ Unsafe Content Rejected]
    end

    MOD -->|Approved| Q[(⚙️ Task Queue & Database)]
    Q -->|2. Pick Job| W[⚡ Background Worker]

    subgraph AI_PIPELINE [🧠 AI Generation & Sandbox Pipeline]
        W -->|3. Script & 2D SVG/JSX| LLM[🧠 LLM Routing<br/>DeepSeek / Hybrid / Claude]
        LLM -->|4. Code Inspection| RCE{🔒 RCE & Sandbox Filter<br/>Blocks Unsafe Runtime APIs}
        RCE -->|Malicious Code| X4[❌ Blocked & Logged]
        W -->|5. Voiceover| TTS[🎙️ Dual TTS Engine<br/>Standard TTS / Pro Voice]
    end

    RCE -->|Sanitized React/SVG| REM[🎞️ Remotion Render Engine<br/>Headless Chromium + FFmpeg]
    TTS -->|Audio Track| REM

    REM -->|6. Final 1080x1920 MP4| API
    API -->|7. Deliver Video| U
```

---

## 🛡️ Cybersecurity & Cost Protection

Because ClipFlow AI dynamically generates and renders animated 2D scenes from user prompts, the platform applies multi-layer protection before any heavy compute or paid API call runs:

- **Input Moderation:** Blocks NSFW/18+ content, obfuscated bypasses, prompt injections, and injection attempts before LLM generation.
- **RCE & Sandbox Guard:** Scans generated animation code prior to rendering to block dangerous runtime execution patterns.
- **Token & Balance Protection:** Verifies user balance upfront, enforces server-side pricing, and applies hourly generation limits to prevent abuse.
- **Client-Side Resilience:** Keeps generated script drafts in local browser storage so accidental reloads do not waste work or repeat LLM calls.

---

## ⚙️ Key Technical Highlights

- **Multi-Model LLM Routing:** Dynamically routes requests with cost-aware provider selection and token guardrails.
- **Programmatic 2D Animation:** Generates custom React/TypeScript + inline SVG animations rendered server-side using **Remotion**.
- **Flexible Voiceover Tiers:** Supports both cost-effective Standard TTS and premium Pro voices.
- **Asynchronous Processing:** Decoupled API and background worker architecture for fast responses alongside heavy rendering.
- **Built-in Economy & Admin Analytics:** Virtual coin balance management, automated moderation, and usage tracking.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Bot** | Python, FastAPI, Telegram Bot API |
| **Security & Moderation** | Content Filter, Code Sandbox Guard, Rate Limiter |
| **Video & Animation** | Remotion (React, TypeScript), Inline SVG, FFmpeg |
| **AI & Audio** | Multi-Model LLM APIs, Standard TTS, Pro Voice TTS |
| **Database & Infra** | SQLite (WAL mode), Linux VPS, Systemd, Nginx |

---

## 🚀 Live Demo

Try it directly on Telegram: **[@ClipFlow_robot](https://t.me/ClipFlow_robot)**

---

## 🗺️ Roadmap

- [x] **Core Engine (Beta):** Text-to-2D animated video generation with voiceovers (Telegram Bot + Mini App)
- [x] **Security & Cost Hardening:** Code sandbox filtering, content moderation, hourly rate-limiting, balance guardrails, and local draft persistence
- [ ] **YouTube Auto-Upload:** Direct video publishing to YouTube Shorts via YouTube Data API v3 from inside the Mini App
- [ ] **AI Video Consultant:** Built-in AI assistant for viral hooks, script optimization, and content strategy
- [ ] **AI Image Generation:** Dedicated image generation module for thumbnails, scenes, and visual assets
- [ ] **Cross-Platform Expansion:** Standalone Web platform and Android (`.apk`) application
