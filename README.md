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
    U[👤 User / Telegram Mini App<br/>localStorage Draft Persistence] -->|Prompt & Voice Selection| API[🤖 Telegram Bot & FastAPI Backend]
    
    subgraph SEC_GATE [🛡️ Security & Cost-Protection Gate]
        API -->|1. Auth & Balance Check| BAL{💰 Balance >= Cost?}
        BAL -->|No| X1[❌ 403 Insufficient Balance]
        BAL -->|Yes| RL{⏱️ Rate Limiter<br/>6 scripts / hour}
        RL -->|Exceeded| X2[❌ 429 Rate Limit]
        RL -->|OK| MOD[🛡️ Moderation Layer<br/>18+, Jailbreak, SQLi, Leetspeak]
        MOD -->|Blocked| X3[❌ Unsafe Content Rejected]
    end

    MOD -->|Approved| Q[(⚙️ Task Queue & SQLite WAL)]
    Q -->|2. Pick Job| W[⚡ Background Worker]

    subgraph AI_PIPELINE [🧠 AI Generation & Sandbox Pipeline]
        W -->|3. Script & 2D SVG/JSX| LLM[🧠 OpenRouter LLMs<br/>DeepSeek V4.1 Flash / Hybrid / Claude]
        LLM -->|4. AST / Regex Scan| RCE{🔒 RCE & Sandbox Filter<br/>Blocks process.env, eval, require, Function}
        RCE -->|Malicious Code| X4[❌ Blocked & Logged]
        W -->|5. Voiceover| TTS[🎙️ Dual TTS Engine<br/>Standard TTS / ElevenLabs Pro]
    end

    RCE -->|Sanitized React/SVG| REM[🎞️ Remotion Render Engine<br/>Headless Chromium + FFmpeg]
    TTS -->|MP3 Audio Track| REM

    REM -->|6. Final 1080x1920 MP4| API
    API -->|7. Deliver Video| U
```

---

## 🛡️ Cybersecurity & Cost Protection

Because ClipFlow AI dynamically generates and renders executable React/JSX animation code from user prompts, the backend enforces a multi-layered defense pipeline:

- **Input Moderation (`moderation.py`):** Multi-language filter blocking NSFW/18+ content, leetspeak bypasses, prompt injection (jailbreaks), and SQLi attempts before any LLM tokens are spent.
- **RCE & Sandbox Guard (`security.py`):** Inspects AI-generated JSX/SVG code prior to Remotion rendering, strictly blocking dangerous runtime primitives (`process.env`, `require()`, `eval()`, `new Function`).
- **Token & Balance Protection (`api.py`):** Enforces pre-generation balance verification, server-side pricing calculation (preventing client-side tampering), and an hourly rate limit (**6 script generations/hour**) to prevent API abuse.
- **Client-Side Resilience (`localStorage`):** Automatically persists generated script drafts in the Telegram Mini App so accidental page reloads do not lose work or waste redundant LLM calls.

---

## ⚙️ Key Technical Highlights

- **Multi-Model LLM Routing:** Dynamically routes requests via OpenRouter (DeepSeek V4.1 Flash, Hybrid AI, Claude) with cost-optimized provider sorting (`sort: price`) and token guardrails.
- **Programmatic 2D Animation:** Generates custom React/TypeScript + inline SVG animations rendered server-side using **Remotion**.
- **Flexible Voiceover Tiers:** Supports both cost-effective Standard TTS and premium **ElevenLabs Pro** voices with curated Uzbek voice profiles.
- **Asynchronous Processing:** Decoupled FastAPI backend and background worker architecture for fast API responses (`< 0.2s`) while handling heavy video rendering asynchronously.
- **Built-in Economy & Admin Analytics:** Virtual Clip Coin balance management, automated moderation, and real-time usage tracking.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Bot** | Python, FastAPI, Aiogram / Telegram Bot API |
| **Security & Moderation** | Custom Regex/AST RCE Sandbox, Prompt Injection & Content Filter, Rate Limiter |
| **Video & Animation** | Remotion (React, TypeScript), Inline SVG, FFmpeg |
| **AI & Audio** | OpenRouter API (DeepSeek V4.1 Flash, Claude, Gemini), ElevenLabs TTS, Edge TTS |
| **Database & Infra** | SQLite (WAL mode), Linux VPS, Systemd, Nginx |

---

## 🚀 Live Demo

Try it directly on Telegram: **[@ClipFlow_robot](https://t.me/ClipFlow_robot)**

---

## 🗺️ Roadmap

- [x] **Core Engine (Beta):** Text-to-2D animated video generation with Uzbek TTS (Telegram Bot + Mini App)
- [x] **Security & Cost Hardening:** RCE sandbox filtering, content moderation, hourly rate-limiting, balance guardrails, and `localStorage` draft persistence
- [ ] **YouTube Auto-Upload:** Direct video publishing to YouTube Shorts via YouTube Data API v3 from inside the Mini App
- [ ] **AI Video Consultant:** Built-in AI assistant for viral hooks, script optimization, and content strategy
- [ ] **AI Image Generation:** Dedicated image generation module for thumbnails, scenes, and visual assets
- [ ] **Cross-Platform Expansion:** Standalone Web platform and Android (`.apk`) application
