# Odysseus  -  Local AI Research Assistant

[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved%20%7C%20Private%20Core-B71C1C)](LICENSE) [![Architecture](https://img.shields.io/badge/Architecture-Public%20Showcase%20%7C%20Private%20Core-1565C0)](ACCESS_REQUEST.md)


> 🔒 **Public Showcase & Private Core Architecture:** To protect original intellectual property against unauthorized cloning and automated AI scraping, this public repository contains **documentation, verified visual showcases, and cryptographic provenance seals ([`NOTICE`](NOTICE)) only**. Complete runnable source code is maintained in a private repository (`Odysseus-AI-Assistant-Private`). Verified PhD committees, academic researchers, and prospective employers may request private code inspection via [`ACCESS_REQUEST.md`](ACCESS_REQUEST.md) or `sk.mainuddin745@gmail.com`.

> **A full-stack, privacy-first AI assistant with deep research, email, calendar, RAG, voice I/O, YouTube, and shell capabilities  -  running entirely on local hardware with multiple LLM backends.**

---

## Overview

**Odysseus** is a production-grade, self-hosted AI assistant built in Python (Flask + WebSockets). Unlike cloud-based AI tools, every model inference, document embedding, and tool call executes locally  -  no data leaves your machine.

| Capability | Implementation |
|------------|----------------|
| 🔍 **Deep Research** | Multi-step web search + synthesis via SearXNG |
| 📧 **Email** | Read, compose, send via IMAP/SMTP |
| 📅 **Calendar** | CalDAV sync  -  read/write events |
| 🧠 **RAG** | ChromaDB vector store + FastEmbed embeddings |
| 🗣️ **Voice I/O** | STT (Whisper) + TTS (Piper/Kokoro) |
| ▶️ **YouTube** | Search, transcribe, summarise videos |
| 💻 **Shell** | Sandboxed command execution |
| 📄 **Documents** | OCR, PDF parsing, semantic search |
| 👤 **Face recognition** | Local face-ID for access control |

---

```
┌─────────────────────────────────────────────────────┐
│                    Browser Client                    │
│          (HTML/CSS/JS  -  static/, templates/)         │
└─────────────────────┬───────────────────────────────┘
                      │ WebSocket + REST
┌─────────────────────▼───────────────────────────────┐
│                   Flask Application                  │
│            src/app.py  •  routes/*.py                │
│                                                      │
│  ┌────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │ AI Engine  │  │ Chat Handler │  │  BG Monitor │  │
│  │ai_interact.│  │chat_handler. │  │bg_monitor.py│  │
│  │    py      │  │     py       │  │             │  │
│  └─────┬──────┘  └──────┬───────┘  └──────┬──────┘  │
│        │                │                  │          │
│  ┌─────▼──────────────────────────────────▼──────┐   │
│  │              Services Layer                    │   │
│  │  search/  • stt/  • tts/  • memory/           │   │
│  │  youtube/ • shell/ • docs/ • faces/            │   │
│  └────────────────────────────────────────────────┘   │
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │           Data + Storage                     │    │
│  │  ChromaDB (RAG)  •  SQLite  •  FastEmbed     │    │
│  └──────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

---

## Project Structure

### Core Application (`src/`)

| File | Lines | Description |
|------|-------|-------------|
| `ai_interaction.py` | ~1800 | LLM provider abstraction (Ollama, OpenAI, Anthropic), streaming, tool dispatch |
| `builtin_actions.py` | ~2600 | Full implementation of every built-in tool action |
| `deep_research.py` | ~900 | Multi-step research: query expansion → parallel search → synthesis |
| `chat_handler.py` | ~350 | WebSocket message routing, session management |
| `chat_processor.py` | ~370 | Streaming response processor + tool-call parser |
| `cleanup_service.py` | ~265 | Background job: prune old sessions, clear caches |
| `caldav_sync.py` | ~280 | CalDAV protocol client  -  event CRUD operations |
| `config.py` | ~240 | Centralised configuration with validation |
| `database.py` | ~80 | SQLite ORM wrapper |
| `auth_helpers.py` | ~135 | JWT-based authentication |

### Services (`services/`)

| Service | Key File | Description |
|---------|----------|-------------|
| Search | `search/service.py`, `content.py` | SearXNG query + content extraction + ranking |
| STT | `stt/stt_service.py` | Whisper/faster-whisper inference |
| TTS | `tts/tts_service.py` | Piper TTS + Kokoro + caching |
| YouTube | `youtube/youtube_handler.py` | yt-dlp + transcript extraction |
| Shell | `shell/service.py` | Sandboxed subprocess execution |
| Memory | `memory/` | ChromaDB RAG  -  embed, store, retrieve |

---

## Deep Research Pipeline

Multi-stage local research orchestration: automated query decomposition → parallel self-hosted SearXNG retrieval → local content extraction & semantic FastEmbed reranking → grounded local LLM synthesis. *(Implementation retained in Private Core; see [`ACCESS_REQUEST.md`](ACCESS_REQUEST.md).)*

---

## Private Source Access & Deployment

Full source code (`app.py`, `src/`, `routes/`, `services/`, Docker deployment manifests, and test suites) resides in `Odysseus-AI-Assistant-Private` with its cryptographic SHA-256 build seal published in [`NOTICE`](NOTICE). See [`ACCESS_REQUEST.md`](ACCESS_REQUEST.md) to request verified review access.

## Technology Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python 3.11, Flask, Flask-SocketIO, aiohttp |
| **AI/LLM** | Ollama (local), OpenAI API, Anthropic Claude API |
| **RAG** | ChromaDB, FastEmbed (sentence transformers) |
| **Voice** | OpenAI Whisper (STT), Piper TTS |
| **Email/Calendar** | imaplib, smtplib, caldav |
| **Database** | SQLite |
| **Frontend** | Vanilla JS, WebSockets, CodeMirror editor |

---

## Privacy & Security

- **Zero cloud inference:** all LLM calls route to local Ollama or user-supplied API keys - no data processed by third-party cloud without explicit configuration
- **Local embeddings:** FastEmbed runs entirely on CPU/GPU locally; documents never leave the machine
- **JWT authentication:** browser-based sessions use signed JWT tokens
- **Sandboxed shell:** command execution runs in a restricted subprocess environment with configurable command whitelist

---

## 📚 References & Documentation

- [GitHub Repository](https://github.com/skmainuddin745-spec/Odysseus-AI-Assistant)
- [Project Description](https://github.com/skmainuddin745-spec/Odysseus-AI-Assistant#readme)

---

*AI Engineering · LLM · RAG · Self-hosted · Python · Flask · Privacy-first*

---

<!-- IP-PROTECTION-NOTICE -->
## 🛡️ Copyright, Private Core & AI/TDM Opt-Out

**© 2026 SK Mainuddin — All Rights Reserved.** Protected via [`LICENSE`](LICENSE), [`ai.txt`](ai.txt), [`robots.txt`](robots.txt), [`.well-known/tdmrep.json`](.well-known/tdmrep.json), and [`NOTICE`](NOTICE).
