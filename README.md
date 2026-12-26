# Anmol Maniyar

<p align="right">
  <a href="https://www.credly.com/badges/823729e8-e01d-41a6-982a-15a6899c48f8">
    <img src="badges/AWS%20Certified%20ML%20Associate.png" width="130" alt="AWS Certified Machine Learning – Associate" align="right" />
  </a>
</p>

**Rust · Neural Networks (Burn) · Decision LLMs · AI Infrastructure · Deterministic Agentic Systems**

Systems & AI engineer building pure-Rust neural nets (Burn), decision LLMs, AI memory allocators & deterministic local-first agent runtimes.

[Website](https://finsentry.app) · [FinSentry Labs](https://github.com/FinSentry-Labs) · [LinkedIn](https://linkedin.com/in/anmol-maniyar) · [Credly](https://www.credly.com/badges/823729e8-e01d-41a6-982a-15a6899c48f8) · [Email](mailto:amaniyar000@gmail.com)

---

### How My Systems Fit Together

> *Neural layers propose; exact engines verify; deterministic runtimes execute close to the machine.*

```mermaid
flowchart LR
    M["Neural & LLM Layer<br/>(Burn · Decision LLMs)"] -->|"scores / candidate steps"| V["Exact Verification<br/>(Rust Rules · Checked Math)"]
    V -->|"validated decisions"| R["Agentic Runtime<br/>(Epoch Fencing · WAL · HITL)"]
    R --> I["AI Infra & Memory<br/>(Pure-Rust Allocator · RAG/Serving)"]
    R --> E["Local-First Edge<br/>(Whisper · OVOS · Linux)"]
```

---

### Featured Open-Source Work

| Focus | Repository | Summary | Stack |
| :--- | :--- | :--- | :--- |
| **Burn · Neural Nets** | [axiom-forge-m4](https://github.com/Anmol-M-0/axiom-forge-m4) | Neuro-symbolic POC pairing Burn `0.22.1` decision policies (`Flex` CPU, `#![forbid(unsafe_code)]`) with a zero-dependency exact rule engine (`foundry-exec`, 256-bit checked arithmetic). | `Rust · Burn · Neural Nets` |
| **Rust · LLM** | [llm-foundry-m3](https://github.com/Anmol-M-0/llm-foundry-m3) | Pure-Rust decision-model LLM archive comparing direct option scoring vs decoder-LM generation, with 7 non-overlapping splits, calibration, and `fslabsallocator` training benchmarks. | `Rust · LLM · CPU ML` |
| **AI Infra · RAG** | [fslabsallocator](https://github.com/Anmol-M-0/fslabsallocator) | Pure-Rust successor to `tikv-jemallocator` (no C toolchain or `build.rs`), built for inference engines, serving pipelines, tokenizers, vector/RAG backends, and agentic runtimes. | `Rust · Systems · Memory` |
| **Agentic AI** | [splitbus](https://github.com/Anmol-M-0/splitbus) | Decoupled dual-substrate bus for reliable desktop agents: ephemeral interaction IPC + SQLite WAL durable job broker with HITL checkpoints and monotonic epoch fencing. | `Python · SQLite WAL · IPC` |
| **Local Voice AI** | [VirindaAI](https://github.com/Anmol-M-0/VirindaAI) | Local-first ambient desktop assistant for Linux built on OpenVoiceOS with wake word/VAD/STT/TTS lifecycle, monotonic generation cancellation, SQLite event log, and Rust audio boundary. | `Python · OVOS · SQLite · Rust` |
| **Ambient AI** | [MarinaAI](https://github.com/Anmol-M-0/MarinaAI) | Zero-UI ambient voice assistant featuring local Whisper STT, sub-200ms voice streaming, clipboard-on-demand context, and native GNOME/Wayland hotkey integration. | `Python · Whisper · Wayland` |
| **Deterministic Runtime** | [theta-project](https://github.com/Anmol-M-0/theta-project) | Zero-dependency schema-driven intake runtime and progressive question engine (pure ESM, universal across Node.js, Deno, and Bun). | `JavaScript · ESM · Runtime` |

---

### Verified Engineering Signals

- **[axiom-forge-m4](https://github.com/Anmol-M-0/axiom-forge-m4) — Neural policies verified by exact Rust:** A ~179k-param Burn 0.22.1 MLP (`#![forbid(unsafe_code)]`, Flex CPU backend) scores candidate steps inside an exact engine, hitting **85.2%–86.2%** at 100 engine calls and **99.5%** at 1,000 calls (vs 40.9% closest-first baseline) on 1,000-task splits — with explicit wall-clock caveats against brute-force search on tiny worlds.
- **[llm-foundry-m3](https://github.com/Anmol-M-0/llm-foundry-m3) — Direct-scoring decision LLM in Rust:** Scoring candidate options directly instead of generating option letters raised macro accuracy from **35.8% → 59.4%** (test) and **24.8% → 46.4%** (OOD) across 3 seeds, with **100%** option-order invariance (vs 26.9%), 68 passing workspace tests, and 12 sealed runs.
- **[fslabsallocator](https://github.com/Anmol-M-0/fslabsallocator) — Pure-Rust memory layer for AI workloads:** No C compiler, `build.rs`, or `unsafe extern` symbols. Designed for inference engines, tokenizers, and vector/RAG backends with `mremap`-backed buffer growth; recorded **23% faster** M2 CPU training than the system allocator in `llm-foundry-m3` benchmarks.
- **[splitbus](https://github.com/Anmol-M-0/splitbus) — Head-of-line-free agent communication:** Separates ephemeral low-latency interaction IPC from SQLite WAL-backed durable job execution, using monotonic epoch fencing so stale background completions cannot corrupt active turns.

---

### Currently Building

* **[FinSentry](https://finsentry.app)** ([`FinSentry-Labs`](https://github.com/FinSentry-Labs)) — Personal and small-business finance platform focused on deterministic correctness, clear workflows, and privacy-first data boundaries.

---

### Technical Focus

```text
Rust & ML Systems   → Burn (Flex CPU) · decision LLMs · #![forbid(unsafe_code)] engines · pure-Rust allocators
AI Infrastructure   → inference serving · vector / RAG memory backends · reproducible evaluation & calibration
Agentic AI          → decoupled IPC / SQLite WAL buses · epoch fencing · HITL checkpoints · local-first orchestration
Speech & Edge AI    → Whisper STT · Silero VAD · OpenVoiceOS · streaming neural TTS · Wayland / D-Bus
Data & Cloud        → PostgreSQL · SQLite · Snowflake · Redis · AWS (ML Associate) · Azure · Linux · Docker
Languages           → Rust · Python · TypeScript / JS · C++ · SQL · Bash
```

---

### Guiding Question

> *Can this system be made more local, deterministic, observable, and efficient?*

---

[GitHub](https://github.com/Anmol-M-0) · [FinSentry](https://finsentry.app) · [FinSentry Labs](https://github.com/FinSentry-Labs) · [LinkedIn](https://linkedin.com/in/anmol-maniyar) · [Credly](https://www.credly.com/badges/823729e8-e01d-41a6-982a-15a6899c48f8) · [Email](mailto:amaniyar000@gmail.com)

