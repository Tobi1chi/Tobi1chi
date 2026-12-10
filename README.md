<p align="center">
  <img src="./assets/cyrene-banner.png" alt="Tobi1chi — Building things, one idea at a time. A pink and lavender banner featuring Cyrene." width="100%">
</p>

<div align="center">

### AI Engineer & Systems Builder, rooted in hardware & embedded systems.

Building an always-on personal agent ecosystem, wearable & physical AI interfaces, and progressive architecture tooling.

[Ecosystem](#the-ecosystem) · [OpenPA](#dsh-openpa--the-symbiosis-personal-agent-ecosystem) · [Edge Combo](#wearable--ambient-edge) · [Arch-Grower](#how-it-all-grows--arch-grower) · [For fun](#for-fun) · [Open source](#open-source--community) · [LinkedIn](https://www.linkedin.com/in/guanlun-sun-3b3681301/)

</div>

---

### About me

I'm an AI engineer with a hardware and embedded-systems background. Instead of stopping at single-turn chat wrappers, I build **end-to-end agent ecosystems**—spanning resident memory, prompt-injection gates, multi-channel gateways, native macOS/Android companions, and ESP32-based hardware endpoints.

I care deeply about the seam between models and real engineering: how context, memory, explicit approval boundaries, and clean architecture keep complex agent systems dependable rather than collapsing under their own weight.

---

### The Ecosystem

My recent projects aren't isolated demos—they fit together as a personal agent stack, from ambient hardware sensing to wearable UI and the architecture engine that keeps the whole codebase sane:

```mermaid
flowchart TB
  subgraph Edge["Wearable & Ambient Edge"]
    OR["OpenRayneo (macOS / Android)<br/>Smart Glasses · Local ASR & Voiceprint · DSH Go"]
    ET["EchoTrigger (ESP32-S3)<br/>UDP 16 kHz PCM · Rolling Buffer · MCP"]
  end

  subgraph Core["DSH-OpenPA Ecosystem · DeepSeek Harness"]
    IN["pa-sense · pa-mail · pa-agenda<br/>pa-policy (Prompt-Injection Gate)"]
    PA["Main PA · pa-mem (Dreaming)<br/>pa-agentmsg (Attention Bus)"]
    ACT["pa-browser (Chrome + noVNC)<br/>pa-ui · pa-imgateway · pa-voice"]
    MOB["pa-mobile · pa-remote (Noise IK + WebRTC)"]
    IN --> PA --> ACT
    PA <-->|"E2EE P2P / Relay"| MOB
  end

  AG["arch-grower<br/>Progressive Graph IR · .arch/ Truth · export-ui"]

  ET -->|"MCP audio context"| PA
  OR <-->|"Local pairing (HUD / voice / camera)"| MOB
  AG -->|"123-step design · 16+ modules"| Core
  AG -->|"Architecture refactor & .arch/"| OR
```

---

#### [DSH-OpenPA](https://github.com/Tobi1chi/DSH-OpenPA) · The Symbiosis Personal Agent Ecosystem

An always-on personal agent built on [DeepSeek Harness](https://github.com/Tobi1chi/deepseek-harness), decomposed into **modular repositories** and assembled via [pa-app](https://github.com/Tobi1chi/pa-app). The guiding principle is **symbiosis with clear boundaries**: PA quietly archives, tracks, and prepares drafts on a local Linux host, surfacing only when worth your attention and gating consequential actions behind explicit approval.

| Layer | Key Repositories | What It Handles |
| :--- | :--- | :--- |
| **Memory & Benchmarks** | [pa-mem](https://github.com/Tobi1chi/pa-mem) · [pa-mem-bench](https://github.com/Tobi1chi/pa-mem-bench) | SQLite storage, hybrid recall, nightly *Dreaming* consolidation with next-morning user correction, plus a Chinese personal-memory benchmark harness. |
| **Sensing & Trust Gate** | [pa-sense](https://github.com/Tobi1chi/pa-sense) · [pa-mail](https://github.com/Tobi1chi/pa-mail) · [pa-agenda](https://github.com/Tobi1chi/pa-agenda) · [pa-policy](https://github.com/Tobi1chi/pa-policy) · [pa-policy-eval](https://github.com/Tobi1chi/pa-policy-eval) | Read-only source contracts, IMAP archive & approved SMTP delivery, local calendar/todos, and an indirect prompt-injection ingest gate with a bilingual eval suite. |
| **Attention & Execution** | [pa-agentmsg](https://github.com/Tobi1chi/pa-agentmsg) · [pa-browser](https://github.com/Tobi1chi/pa-browser) | Inter-agent bus, status cards, notification budgets, and a resident Chrome sub-agent with live noVNC human takeover for logins and payments. |
| **Surfaces & Multimodal** | [pa-ui](https://github.com/Tobi1chi/pa-ui) · [pa-imgateway](https://github.com/Tobi1chi/pa-imgateway) · [pa-mobile](https://github.com/Tobi1chi/pa-mobile) · `pa-remote` *(upcoming)* · [pa-voice](https://github.com/Tobi1chi/pa-voice) | Web board/timeline/chat UI, shared IM gateway ([Feishu](https://github.com/Tobi1chi/pa-imgateway-feishu) · [Telegram](https://github.com/Tobi1chi/pa-imgateway-telegram) · [WeCom](https://github.com/Tobi1chi/pa-imgateway-wecom) · [Weixin](https://github.com/Tobi1chi/pa-imgateway-weixin)), Flutter mobile client + pure-Go E2EE remote edge (LAN pinned TLS / WebRTC P2P / zero-knowledge relay over `Noise_IK`, no VPN/Tailscale needed, live browser takeover, voice calls & OpenRayneo pairing), and a full-duplex voice prototype. |

---

#### Wearable & Ambient Edge

An always-on agent shouldn't live only inside a browser tab—[OpenRayneo](https://github.com/Tobi1chi/OpenRayneo) and [EchoTrigger](https://github.com/Tobi1chi/EchoTrigger) extend the loop to smart glasses and physical microphones:

- **[OpenRayneo](https://github.com/Tobi1chi/OpenRayneo)** (`v1.2.0` · Swift / Kotlin) — Open-source macOS (`OpenRayneoBridge`, SceneKit, CoreAudio HAL virtual mic) & Android (Filament 3D stage) companion for **RayNeo iO** smart glasses. Handles BLE/RFCOMM/SPP transport, dual-channel audio capture, Opus decoding, local ASR & self-learning voiceprint, teleprompter/HUD, hardened localhost HTTP API, an Agent Skill, and mobile DSH Go integration (alongside early iOS exploration in [Turbo-IO](https://github.com/Tobi1chi/Turbo-IO)).
- **[EchoTrigger](https://github.com/Tobi1chi/EchoTrigger)** (ESP32-S3 / ESP-IDF / Python / MCP) — A local-first, time-aware electronic ear. An ESP32-S3 + I2S mic streams 16 kHz PCM over UDP under an MQTT control plane to a PC rolling ring buffer and async ASR worker, exposing recent audio context to agents via **MCP**.
- **How they pair with OpenPA:** `EchoTrigger` turns physical room audio into replayable, on-demand MCP context without cloud streaming; `OpenRayneo` pairs directly with [pa-mobile](https://github.com/Tobi1chi/pa-mobile) over local HTTP (`displayText`, notifications, voice commands, camera), bridging everyday smart glasses with the OpenPA host over E2EE WebRTC/`Noise_IK`.

---

#### How It All Grows · [arch-grower](https://github.com/Tobi1chi/arch-grower)

A zero-dependency Python **autoregressive architecture engine** (CLI + MCP) built for AI-assisted engineering. Instead of heavy upfront PRDs or chaotic vibe-coding that breaks module boundaries, `arch-grower` sits between human intuition and coding agents via a lightweight **Graph IR**:
- Guides decisions through incremental binary trade-offs, **Typed Holes** (`?`), a **Fog** parking lot for tangential ideas, and **Walking Skeleton** end-to-end slices.
- Isolates context so the main conversation stays focused on architecture while temporary sub-agents implement scoped slices, and exports zero-dependency interactive HTML dashboards (`export-ui`).
- **Battle-tested on my own stack:** It drove `DSH-OpenPA` across **123 evolution steps** (16 modules across 6 stages, with 8 drill-down subsystems) and served as `.arch/` ground truth while refactoring `OpenRayneo` from a 2,978-line monolith into cohesive modules.

---

### For fun

Curiosity-driven experiments, hardware-tool prototypes, and playful contributions:

- **[OpenCircuitLoop](https://github.com/Tobi1chi/open-circuit-loop)** *(Experimental `v0.1.0`)* — A hardware engineering toolkit for AI agents: describe circuits in Python-compatible declarative `.cdls`, compile into inspectable Design IR, compare component facts against provenance records, run ngspice scenarios or export EasyEDA ENET, and expose the workflow via 5 skills and 14 stdio MCP tools.
  - **Strengths:** Explicit `PASS` / `FAIL` / `UNKNOWN` / `NOT_RUN` readiness gating (refusing silent passes on unverified stages), provenance-tracked evidence checks, and clean separation between modeling and simulator/EDA backends.
  - **Limitations:** Still an experimental `v0.1.0` foundation—live primary-source fetching isn't wired (`component.resolve_sources` returns `NOT_RUN`), electrical and USB-C protocol rule coverage is partial, the KiCad adapter emits structured handoff JSON rather than a writable `.kicad_sch`, and it provides feedback to an engineer or host agent rather than autonomous repair or physical certification.
- **[Cyrene-Agent · PR #40](https://github.com/Playa-Cyrene/Cyrene-Agent/pull/40)** *(Merged)* — Added NapCat / OneBot channel support (reverse WebSocket, adapter, action client, message normalization, media handling, tests, and docs) to the Live2D AI desktop companion.
- **[spank · Hajimi Mode](https://github.com/Tobi1chi/spank)** *(Fork of `taigrr/spank` · [PR #51](https://github.com/taigrr/spank/pull/51))* — *"Slap your MacBook, it yells back"* via Apple Silicon's IOKit HID accelerometer. Implemented `--hajimi` audio reaction mode in my fork and submitted upstream PR #51.

---

### Open source & community

- **Maintainer:** Cross-community PR review, architecture governance, bilingual i18n, and release curation for [OpenRayneo](https://github.com/Tobi1chi/OpenRayneo) and [arch-grower](https://github.com/Tobi1chi/arch-grower).
- **Upstream contributions:** [catbus · PR #25](https://github.com/cv-cat/catbus/pull/25) *(Merged — Bilibili video/article/dynamic nested-comment cursor pagination & 49 tests)*, plus reusable agent skills and scripts in [Skills-and-SmallTools](https://github.com/Tobi1chi/Skills-and-SmallTools).

---

### What I work with

**AI engineering** · Agent harnesses / long-term memory & Dreaming / prompt-injection defense / MCP & tool orchestration<br>
**Software** · Python / TypeScript / Go / Swift (macOS) / Kotlin (Android) / Flutter (Dart) / React / Electron<br>
**Hardware & networking** · ESP32-S3 / ESP-IDF / STM32 / C & C++ / BLE & RFCOMM / WebRTC & Noise IK / JLCEDA / ngspice

---

<div align="center">
  <img src="./assets/cyrene-hello.jpg" alt="Cyrene waving hello" width="80"><br>
  <sub>The finest blessing in this world — tomorrow, we meet.</sub><br>
  <sub>明天见，桃子</sub>
</div>

<p align="center"><sub>Cyrene / 昔涟 · Honkai: Star Rail · HoYoverse. <a href="https://space.bilibili.com/1833882">Avatar reference · Bilibili</a> · <a href="./ASSETS.md">Artwork sources</a>.</sub></p>
