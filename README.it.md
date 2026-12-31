# Matteo Gasparri (@gaskb)

> **Software Engineer & Maker** · Sviluppo software pragmatico, ad alte prestazioni e local-first negli ambiti **AI applicata e MCP**, **backend e ingegneria dei sistemi**, **macOS nativo (Swift)**, **Audio DSP (C++/JUCE)** e **sistemi embedded**.

[🇬🇧 English](README.md) · 🇮🇹 **Italiano**

---

## 👋 Chi sono

Sono un software engineer e maker appassionato di ingegneria dei sistemi, elaborazione dei segnali e intelligenza artificiale applicata.

Nel mio lavoro privilegio l'efficienza e la sovranità dei dati:

- **AI applicata e protocolli agentici**: server MCP nativi, grafi di conoscenza epistemici e pipeline multimodali audio e video.
- **Utility native per macOS**: strumenti leggeri in Swift e SwiftUI, integrati discretamente nella barra dei menu e con un consumo minimo di memoria.
- **Audio DSP**: algoritmi di elaborazione digitale del segnale in C++ per il trattamento della dinamica vocale e la modellazione audio analogica.
- **Sistemi embedded e real-time**: firmware in C, integrazione USB-MIDI e controllo bidirezionale dell'hardware.
- **Sistemi self-hosted e homelab**: architetture containerizzate resilienti, basate su SQLite, senza fasi di build e con solide misure di sicurezza, tra cui protezione SSRF e hashing delle sessioni.

---

## 🚀 Progetti in evidenza

### 🧠 AI applicata, agenti e sistemi di conoscenza

* **[EngramVault](https://github.com/gaskb/engramvault)** — Sistema di memoria per l'AI, self-hosted e local-first, con grafo di conoscenza epistemico (`FACT` / `CLAIM` / `DECISION`), ricerca ibrida (FTS5 BM25, vettori semantici a 384 dimensioni e RRF) e server nativo **Model Context Protocol (MCP 2.0)** per agenti AI come Antigravity, Claude Code e Cursor.  
  *Stack: Python, SQLite (WAL e FTS5), FastAPI, MCP 2.0, PWA*  
  [Benchmark di ricerca](https://github.com/gaskb/engramvault/tree/main/benchmarks) · [Continuous integration](https://github.com/gaskb/engramvault/actions)

* **[CozyTabs](https://github.com/gaskb/cozytabs)** — Bot Telegram personale che utilizza l'AI multimodale (le capacità di ragionamento audio e video di Gemini) per analizzare videolezioni di chitarra da Instagram Reels, TikTok e YouTube Shorts e creare schede di studio strutturate in Notion, con tablature ASCII e accordi.  
  *Stack: Python, Google Gemini Multimodal, Notion API, Telegram Bot API*

### 🔌 Sistemi embedded e real-time

* **[Cozy FM-1 Games](https://github.com/gaskb/cozy-fm1-games)** — Firmware arcade e synth per le tastiere M-VAVE FM-1 e SMK-37, con motore audio nativo in C, gestione dei controlli hardware, salvataggio persistente in memoria flash e simulatore host con test di regressione automatizzati.  
  *Stack: C, sistemi embedded, MIDI, DSP, Python, GitHub Actions*  
  [Release del firmware](https://github.com/gaskb/cozy-fm1-games/releases) · [Continuous integration](https://github.com/gaskb/cozy-fm1-games/actions)

* **[01V96 Studio](https://github.com/gaskb/01v96-studio)** — Controller remoto via web con interfaccia channel strip per mixer digitali Yamaha 01V96, comunicazione USB-MIDI diretta, sincronizzazione bidirezionale in tempo reale tramite WebSocket, simulazione hardware e gestione delle scene.  
  *Stack: TypeScript, React, Node.js, Express, WebSocket, libusb, MIDI/SysEx, Docker*  
  [Continuous integration](https://github.com/gaskb/01v96-studio/actions)

### 🍏 Utility native per macOS

* **[AiSentry](https://github.com/gaskb/aisentry)** — Utility nativa per la barra dei menu di macOS che monitora in tempo reale consumi, quote e limiti di sessione di diversi provider AI, tra cui Claude, OpenAI, Google Gemini e Grok, con archiviazione sicura delle credenziali nel Portachiavi Apple.  
  *Stack: Swift, SwiftUI, macOS MenuBarExtra, Keychain Services*

* **[PingSentry](https://github.com/gaskb/pingsentry)** — Monitor di rete leggero e nativo per la barra dei menu di macOS, che visualizza latenza e perdita di pacchetti in tempo reale attraverso indicatori a barre in stile Wi-Fi.  
  *Stack: Swift, SwiftUI, Network.framework*

### 🎛️ Audio DSP e Creative Coding

* **[Livellatore](https://github.com/gaskb/livellatore)** — Plugin audio VST3/AU per il livellamento automatico della voce, ispirato a TriLeveler di Sonic Anomaly. Integra regolazione automatica del guadagno verso un livello target, breath gate e limiting brickwall trasparente per podcast e produzioni voice-over.  
  *Stack: C++, JUCE, Audio DSP*

### 🔖 Sistemi self-hosted e architetture leggere

* **[Cozy-Bookmarks](https://github.com/gaskb/cozy-bookmarks)** — Bookmark manager minimalista e self-hosted, con interfaccia Material 3, frontend senza fase di build, tagging automatico tramite AI con supporto per più provider, rigorosa protezione SSRF e supporto PWA su Android.  
  *Stack: FastAPI, HTMX, SQLite, Material 3, Docker*

---

## 📦 Distribuzione dei progetti

| Progetto | Metrica di distribuzione |
| --- | ---: |
| [EngramVault](https://hub.docker.com/r/gaskb/engramvault) | 4.260 pull su Docker Hub |
| [Cozy FM-1 Games](https://github.com/gaskb/cozy-fm1-games/releases) | 1.763 download degli asset delle release GitHub |
| [CozyTabs](https://hub.docker.com/r/gaskb/cozytabs) | 1.601 pull su Docker Hub |
| [01V96 Studio](https://hub.docker.com/r/gaskb/01v96-studio) | 805 pull su Docker Hub |

*Dati rilevati a dicembre 2026. I contatori cumulativi possono includere download ripetuti e automatizzati.*

---

## 🛠️ Stack tecnologico e strumenti

```
Linguaggi      │ Swift · C · C++ · Python · TypeScript · SQL · Bash
Audio e DSP    │ JUCE Framework · VST3 / AU · Elaborazione del segnale audio
AI e agenti    │ Model Context Protocol (MCP) · LLM multimodali · RAG / Vector Search · FTS5
Backend e web  │ FastAPI · HTMX · SQLite (WAL/ACID) · API REST · Server-Sent Events · Node.js · React · WebSocket
Piattaforme    │ macOS nativo · Linux / Homelab · Docker · Embedded / IoT · USB-MIDI
```

---

## 📬 Contatti e supporto

- **GitHub**: [@gaskb](https://github.com/gaskb)
- **Email**: `matteo.gasparri@gmail.com`
- **Supporto**: Se trovi utili i miei progetti open source, puoi [offrirmi un caffè su Ko-fi ☕](https://ko-fi.com/gaskb).
