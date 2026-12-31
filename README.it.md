# Matteo Gasparri (@gaskb)

> **Software Engineer & Maker** · Sviluppo software pragmatico, ad alte prestazioni e local-first, con particolare attenzione a **IA applicata e MCP**, **macOS nativo (Swift)**, **Audio DSP (C++/JUCE)** e **sistemi self-hosted**.

[🇬🇧 English](README.md) · 🇮🇹 **Italiano**

---

## 👋 Chi sono

Sono un software engineer e maker appassionato di ingegneria dei sistemi, elaborazione dei segnali e intelligenza artificiale applicata.

Sviluppo software pratico ed efficiente, con particolare attenzione alla sovranità dei dati:

- **IA applicata e protocolli agentici**: server MCP nativi, grafi di conoscenza epistemici e pipeline multimodali audio e video.
- **Utility native per macOS**: strumenti leggeri in Swift e SwiftUI, integrati discretamente nella barra dei menu e con un consumo minimo di memoria.
- **Audio DSP**: algoritmi di elaborazione digitale del segnale in C++ per il trattamento della dinamica vocale e la modellazione audio analogica.
- **Sistemi self-hosted e homelab**: architetture containerizzate resilienti, basate su SQLite, senza fasi di build e con solide misure di sicurezza, tra cui protezione SSRF e hashing delle sessioni.

---

## 🚀 Progetti in evidenza

### 🧠 IA applicata, agenti e sistemi di conoscenza

* **[EngramVault](https://github.com/gaskb/engramvault)** — Sistema di memoria per l'IA, self-hosted e local-first, con grafo di conoscenza epistemico (`FACT` / `CLAIM` / `DECISION`), ricerca ibrida (FTS5 BM25, vettori semantici a 384 dimensioni e RRF) e server nativo **Model Context Protocol (MCP 2.0)** per agenti IA come Antigravity, Claude Code e Cursor.  
  *Stack: Python, SQLite (WAL e FTS5), FastAPI, MCP 2.0, PWA*

* **[CozyTabs](https://github.com/gaskb/cozytabs)** — Bot Telegram personale che utilizza l'IA multimodale (le capacità di ragionamento audio e video di Gemini) per analizzare videolezioni di chitarra da Instagram Reels, TikTok e YouTube Shorts e creare schede di studio strutturate in Notion, con tablature ASCII e accordi.  
  *Stack: Python, Google Gemini Multimodal, Notion API, Telegram Bot API*

### 🍏 Utility native per macOS

* **[AiSentry](https://github.com/gaskb/aisentry)** — Utility nativa per la barra dei menu di macOS che monitora in tempo reale consumi, quote e limiti di sessione di diversi provider IA, tra cui Claude, OpenAI, Google Gemini e Grok, con archiviazione sicura delle credenziali nel Portachiavi Apple.  
  *Stack: Swift, SwiftUI, macOS MenuBarExtra, Keychain Services*

* **[PingSentry](https://github.com/gaskb/pingsentry)** — Monitor di rete leggero e nativo per la barra dei menu di macOS, che visualizza latenza e perdita di pacchetti in tempo reale attraverso indicatori a barre in stile Wi-Fi.  
  *Stack: Swift, SwiftUI, Network.framework*

### 🎛️ Audio DSP e programmazione creativa

* **[Livellatore](https://github.com/gaskb/livellatore)** — Plugin audio VST3/AU per il livellamento automatico della voce, ispirato a TriLeveler di Sonic Anomaly. Integra regolazione automatica del guadagno verso un livello target, breath gate e limiting brickwall trasparente per podcast e produzioni voice-over.  
  *Stack: C++, JUCE, Audio DSP*

### 🔖 Sistemi self-hosted e architetture leggere

* **[Cozy-Bookmarks](https://github.com/gaskb/cozy-bookmarks)** — Gestore di segnalibri minimalista e self-hosted, con interfaccia Material 3, frontend senza fase di build, categorizzazione automatica tramite IA con supporto per più provider, rigorosa protezione SSRF e supporto PWA su Android.  
  *Stack: FastAPI, HTMX, SQLite, Material 3, Docker*

---

## 🛠️ Stack tecnologico e strumenti

```
Linguaggi      │ Swift · C++ · Python · TypeScript · SQL · Bash
Audio e DSP    │ JUCE Framework · VST3 / AU · Elaborazione del segnale audio
IA e agenti     │ Model Context Protocol (MCP) · LLM multimodali · RAG / Vector Search · FTS5
Backend e web  │ FastAPI · HTMX · SQLite (WAL/ACID) · REST APIs · Server-Sent Events
Piattaforme    │ macOS nativo · Linux / Homelab · Docker · Embedded / IoT
```

---

## 📬 Contatti e supporto

- **GitHub**: [@gaskb](https://github.com/gaskb)
- **Email**: `matteo.gasparri@gmail.com`
- **Supporto**: Se trovi utili i miei progetti open source, puoi [offrirmi un caffè su Ko-fi ☕](https://ko-fi.com/gaskb).
