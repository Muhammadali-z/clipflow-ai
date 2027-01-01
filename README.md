# 🎬 ClipFlow AI — Automated 2D Animation & Video Generation Engine

![Status](https://img.shields.io/badge/Status-Public%20Beta-orange?style=flat-square)
![Version](https://img.shields.io/badge/Version-v1.0--beta-blue?style=flat-square)
![Security](https://img.shields.io/badge/Security-Hardened%20Pipeline-brightgreen?style=flat-square)

> **Note:** This repository serves as an architectural overview and showcase for **ClipFlow AI**. The production source code is kept private.

**ClipFlow AI** is an automated end-to-end video production platform built as a Telegram Bot and Mini App. It transforms a simple text prompt into a fully voiced, 1080×1920 animated 2D video (YouTube Shorts / Instagram Reels) in under 60 seconds.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U([👤 Telegram Mini App<br/>localStorage Draft Persistence]) --> API[🤖 FastAPI & Bot Gateway<br/>Auth • Balance Check • 6 scripts/hr]

    subgraph SEC [🛡️ Security & Cost-Protection Gate]
        direction TB
        API --> MOD{🛡️ Moderation & Limits<br/>NSFW • Jailbreak • SQLi}
        MOD -->|Blocked • 0 Token| X1([❌ Request Rejected])
    end

    MOD -->|Approved| Q[(⚙️ Task Queue & SQLite WAL)]

    subgraph AI [🧠 AI Generation & Sandbox Layer]
        direction TB
        Q --> LLM[🧠 DeepSeek V4.1 Flash / Hybrid AI<br/>Free Script • Claude Sonnet 5.6 Reserved]
        LLM --> RCE{🔒 RCE & Sandbox Guard<br/>Blocks Unsafe JS / Runtime}
        RCE -->|Malicious Code| X2([❌ Blocked & Logged])
        Q --> TTS[🎙️ Dual Voice Engine<br/>Standard TTS: 10 Clip • ElevenLabs: 20 Clip]
    end

    RCE -->|Sanitized JSX/SVG| REM[🎞️ Remotion + FFmpeg<br/>1080×1920 MP4 • 1 Free Retry]
    TTS -->|MP3 Audio| REM
    REM --> OUT([✅ Final Video Delivered to User])

    classDef client fill:#1e3a8a,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef gateway fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#ffffff;
    classDef security fill:#7c2d12,stroke:#fb923c,stroke-width:2px,color:#ffffff;
    classDef danger fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#ffffff;
    classDef ai fill:#4c1d95,stroke:#a78bfa,stroke-width:2px,color:#ffffff;
    classDef render fill:#14532d,stroke:#4ade80,stroke-width:2px,color:#ffffff;

    class U,OUT client;
    class API,Q gateway;
    class MOD,RCE security;
    class X1,X2 danger;
    class LLM,TTS ai;
    class REM render;
```

### 💰 Models & Resource Allocation

| Stage | Model / Engine | Cost & Token Policy |
| :--- | :--- | :--- |
| **Security Gate** | Moderation + Rate Limiter | **0 tokens** on blocked requests (max **6 scripts/hr**) |
| **Script & 2D Code** | **DeepSeek V4.1 Flash** / **Hybrid AI** | **Free** for users (OpenRouter cost-optimized routing) |
| **Pro Animation** | **Claude Sonnet 5.6** | Reserved tier (higher token budget) |
| **Voiceover** | **Standard TTS** / **ElevenLabs Pro** | **10 Clip** / **20 Clip** (charged only on video order) |
| **Video Render** | **Remotion** + **FFmpeg** | Server compute (**1 free retry** per video) |

---

## 🛡️ Cybersecurity & Cost Protection

- **Pre-Generation Gate:** Verifies user balance, enforces an hourly rate limit (**6 scripts/hour**), and filters NSFW, leetspeak bypasses, prompt injections, and SQLi before any LLM tokens are consumed.
- **RCE & Code Sandbox:** Inspects AI-generated JSX/SVG animation code prior to Remotion rendering, blocking dangerous runtime execution patterns.
- **Server-Side Billing:** Final video cost is always calculated and deducted
