# Matteo Gasparri (@gaskb)

> **Software Engineer & Maker** · Building practical, high-performance, local-first software across **Applied AI & MCP**, **Backend & Systems Engineering**, **Native macOS (Swift)**, **Audio DSP (C++/JUCE)**, and **Embedded Systems**.

🇬🇧 **English** · [🇮🇹 Italiano](README.it.md)

---

## 👋 About Me

I'm a software engineer and maker with a passion for systems engineering, signal processing, and applied artificial intelligence.

In my work, I prioritize efficiency and data sovereignty:

- **Applied AI & Agentic Protocols**: native MCP servers, epistemic knowledge graphs, and multimodal audio and video pipelines.
- **Native macOS Utilities**: lightweight Swift and SwiftUI tools that run unobtrusively in the menu bar with a minimal memory footprint.
- **Audio DSP**: digital signal processing algorithms written in C++ for voice dynamics processing and analog audio modeling.
- **Embedded & Real-Time Systems**: firmware in C, USB-MIDI integration, and bidirectional hardware control.
- **Self-Hosted Systems & Homelab**: resilient, containerized architectures built around SQLite, with zero build steps and robust security measures, including SSRF protection and session hashing.

---

## 🚀 Featured Projects

### 🧠 Applied AI, Agents & Knowledge Systems

* **[EngramVault](https://github.com/gaskb/engramvault)** — A self-hosted, local-first AI memory vault featuring an epistemic knowledge graph (`FACT` / `CLAIM` / `DECISION`), hybrid search (FTS5 BM25, 384-dimensional semantic vectors, and RRF), and a native **Model Context Protocol (MCP 2.0)** server for AI agents such as Antigravity, Claude Code, and Cursor.  
  *Stack: Python, SQLite (WAL & FTS5), FastAPI, MCP 2.0, PWA*  
  [Retrieval benchmarks](https://github.com/gaskb/engramvault/tree/main/benchmarks) · [Continuous integration](https://github.com/gaskb/engramvault/actions)

* **[CozyTabs](https://github.com/gaskb/cozytabs)** — A personal Telegram bot that uses multimodal AI (Gemini's audio and video reasoning capabilities) to analyze guitar video lessons from Instagram Reels, TikTok, and YouTube Shorts, and create structured study cards in Notion with ASCII tablature and chords.  
  *Stack: Python, Google Gemini Multimodal, Notion API, Telegram Bot API*

### 🔌 Embedded & Real-Time Systems

* **[Cozy FM-1 Games](https://github.com/gaskb/cozy-fm1-games)** — An arcade and synth firmware for the M-VAVE FM-1 and SMK-37 keyboard family, featuring a native C audio engine, hardware input handling, persistent flash storage, and a host simulator with automated regression tests.  
  *Stack: C, Embedded Systems, MIDI, DSP, Python, GitHub Actions*  
  [Firmware releases](https://github.com/gaskb/cozy-fm1-games/releases) · [Continuous integration](https://github.com/gaskb/cozy-fm1-games/actions)

* **[01V96 Studio](https://github.com/gaskb/01v96-studio)** — A web-based remote controller and channel strip interface for Yamaha 01V96 digital mixers, with direct USB-MIDI communication, real-time bidirectional synchronization over WebSockets, hardware simulation, and scene management.  
  *Stack: TypeScript, React, Node.js, Express, WebSockets, libusb, MIDI/SysEx, Docker*  
  [Continuous integration](https://github.com/gaskb/01v96-studio/actions)

### 🍏 Native macOS Utilities

* **[AiSentry](https://github.com/gaskb/aisentry)** — A native macOS menu bar utility that tracks usage, quotas, and session limits in real time across multiple AI providers, including Claude, OpenAI, Google Gemini, and Grok, with secure credential storage in the Apple Keychain.  
  *Stack: Swift, SwiftUI, macOS MenuBarExtra, Keychain Services*

* **[PingSentry](https://github.com/gaskb/pingsentry)** — A lightweight, native macOS menu bar network monitor that displays latency and packet loss in real time using Wi-Fi-style indicator bars.  
  *Stack: Swift, SwiftUI, Network.framework*

### 🎛️ Audio DSP & Creative Code

* **[Livellatore](https://github.com/gaskb/livellatore)** — A VST3/AU audio plugin for automatic voice leveling, inspired by Sonic Anomaly's TriLeveler. It features automatic gain adjustment to a specified target level, a breath gate, and transparent brickwall limiting for podcasting and voice-over production.  
  *Stack: C++, JUCE, Audio DSP*

### 🔖 Self-Hosted & Lightweight Architecture

* **[Cozy-Bookmarks](https://github.com/gaskb/cozy-bookmarks)** — A minimalist, self-hosted bookmark manager with a clean Material 3 interface, a frontend that requires no build step, automated AI-powered tagging across multiple providers, strict SSRF protection, and PWA support on Android.  
  *Stack: FastAPI, HTMX, SQLite, Material 3, Docker*

---

## 📦 Project Distribution

| Project | Distribution metric |
| --- | ---: |
| [EngramVault](https://hub.docker.com/r/gaskb/engramvault) | 4,260 Docker Hub pulls |
| [Cozy FM-1 Games](https://github.com/gaskb/cozy-fm1-games/releases) | 1,763 GitHub release asset downloads |
| [CozyTabs](https://hub.docker.com/r/gaskb/cozytabs) | 1,601 Docker Hub pulls |
| [01V96 Studio](https://hub.docker.com/r/gaskb/01v96-studio) | 805 Docker Hub pulls |

*Snapshot from December 2026. Cumulative distribution counts may include repeat and automated downloads.*

---

## 🛠️ Tech Stack & Tooling

```
Languages      │ Swift · C · C++ · Python · TypeScript · SQL · Bash
Audio & DSP    │ JUCE Framework · VST3 / AU · Audio Signal Processing
AI & Agents    │ Model Context Protocol (MCP) · Multimodal LLMs · RAG / Vector Search · FTS5
Backend & Web  │ FastAPI · HTMX · SQLite (WAL/ACID) · REST APIs · Server-Sent Events · Node.js · React · WebSockets
Platforms      │ Native macOS · Linux / Homelab · Docker · Embedded / IoT · USB-MIDI
```

---

## 📬 Contact & Support

- **GitHub**: [@gaskb](https://github.com/gaskb)
- **Email**: `matteo.gasparri@gmail.com`
- **Support**: If you find my open-source projects useful, you can [buy me a coffee on Ko-fi ☕](https://ko-fi.com/gaskb).
