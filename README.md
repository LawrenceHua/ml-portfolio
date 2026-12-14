# ML / AI Portfolio (Lawrence Hua)

**Status:** Live portfolio index | **Last reviewed:** 2026-12-14 (all 6 linked repositories verified public with `HTTP 200`; no CI workflows or automated test suite are committed in this index repository).

This repo is a curated map of my best work across **LLM apps, ML engineering, and product-focused software**.

## Pinned highlights (start here)
| Project | What it is | Stack | Why it matters |
|---|---|---|---|
| **BBW_POC** | GenAI decision-support chatbot prototype | Python | Impact-focused LLM app + practical framing |
| **Reddit-Mastermind** | End-to-end product/agent-style app *(retired standalone project)* | TypeScript | Shipping real software, not just notebooks |
| **ReadEase** | Reading assistance concept prototype | TypeScript | Product thinking + UX + AI potential |
| **Valohai-AI-tutorial** | MLOps/workflow write-up | Python | Reproducibility + ML workflow discipline |
| **The-Netwrk-Google-Chrome-Extension** | Chrome extension | JavaScript | Distribution, iteration, user-facing delivery |
| **modern-portfolio-template** | Portfolio template | Next.js/TS | UI/UX polish + engineering quality |

> **Status notes (last reviewed 2026-12-14):** `Reddit-Mastermind` is retired as a standalone project (`main` last committed `2025-12-18`; repository remains public and unarchived on GitHub for reference). `Valohai-AI-tutorial` is a completed tutorial snapshot (`2025-06`), and `ReadEase` hosts the standalone React + Vite reading-assistance concept prototype (`main` updated `2026-12-14`).

## Architecture patterns I use
```mermaid
flowchart TD
  User[User] --> UI[WebUI_or_Extension]
  UI --> API[BackendAPI]
  API --> Model[Model_or_LLM]
  API --> Data[(DataStore)]
  Model --> API
```

## Repo index (links)
- `https://github.com/LawrenceHua/BBW_POC`
- `https://github.com/LawrenceHua/Reddit-Mastermind`
- `https://github.com/LawrenceHua/ReadEase`
- `https://github.com/LawrenceHua/Valohai-AI-tutorial`
- `https://github.com/LawrenceHua/The-Netwrk-Google-Chrome-Extension`
- `https://github.com/LawrenceHua/modern-portfolio-template`

## How I document projects (standard)
Each showcased repo aims to include:
- **README**: problem → approach → results/impact → how to run
- **Architecture**: Mermaid diagram + short component description
- **Reproducibility**: dependency file + clear setup steps
- **Security**: no secrets committed; `.env.example` when needed
- **Quality**: minimal CI (lint/tests) where appropriate

