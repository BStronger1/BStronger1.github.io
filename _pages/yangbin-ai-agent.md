---
layout: single
lang: en
translation_url: /zh/projects/yangbin-ai-agent/
title: "Yangbin AI Agent"
permalink: /projects/yangbin-ai-agent/
author_profile: true
---

![Yangbin AI Agent v1.1.0 Flagship Banner]({{ '/images/yangbin-ai-agent/hero-banner.svg' | relative_url }})

A full-stack multimodal AI Agent engineering platform uniting **Adaptive Speculative Cascade routing, Coding Agent Best-of-K & LSP/ACP, Live Artifacts Sandbox, Visual DAG Builder, AV Subtitle RAG & 3-Tier HMMEM, Deep Research Engine, Cron/HMAC Scheduler, Cross-Stack Security Firewall, Online Eval Studio, Team RBAC Sharing, and a self-built CRC32 WAL** inside one account-isolated workspace (Vue 3 + Python Gateway + Spring Boot / Spring AI + Node 24 / `pi` SDK + Electron Desktop).

[Interactive `/demo` (Zero-Login)](https://bstronger1.github.io/yangbin-demo/) · [Source Code (GitHub)](https://github.com/BStronger1/yangbin-ai-agent) · [Live Demo (v0.5.0)](https://www.yangbinai.homes/) · [Architecture Overview](https://github.com/BStronger1/yangbin-ai-agent/blob/main/docs/ARCHITECTURE-V2.md)

*Release boundary note: the public deployment at [www.yangbinai.homes](https://www.yangbinai.homes/) runs the released `v0.5.0` build, while this page highlights the local `v1.1.0` engineering baseline spanning Round 0, 15 polish rounds (`Iter 01–15`), and **10 functional upgrade rounds (`F01–F10`)** with **0 new external dependencies**. Real-model hardware experiments and offline deterministic benchmarks are strictly separated below.*

### Product Walkthrough (`/demo`)

![Yangbin AI Agent v1.1.0 Interactive Demo Walkthrough]({{ '/images/yangbin-ai-agent/demo-walkthrough.gif' | relative_url }})
*Zero-login interactive tour live at [bstronger1.github.io/yangbin-demo](https://bstronger1.github.io/yangbin-demo/) (zero backend calls, verified at 1440px and 390px).*

### Six Engineering Pillars

- **1. Adaptive Cascade Routing & Inference Optimization:** Execution-level Speculative Cascade (`0.5 ms` deterministic quality gate + single bounded upgrade) and `PromptPrefixPlanner` prefix stabilization; **`+18.33 pp`** over static routing on a 120-task offline blind benchmark (exact McNemar `p = 2.98e-6`, `-39.75%` net cost) with `91.97%` prefix reuse over 200 turns. In an independent 64M MiniMind-3 router study (`SFT -> GRPO-Exact -> EU-Decode -> 2-Pass LCP`), real blind accuracy reached **`94.5%`** (`-30.4%` cost vs. always-strong) while cutting GPU latency from `422 ms` to `21 ms`.
- **2. Coding Agent Loop & Test-Time Scaling:** Built atop the `pi` SDK with **Best-of-K** isolated candidate execution, blind `exec-verifier-v1` ranking, **Hunk-level partial Diff + TOCTOU SHA-256 + isolated Git branches**, **6-language symbol-dependency graph compression** (`9,400 -> 269` chars, `-97.14%` on a 40-file repo), immutable checkpoint forks, and a standalone CLI (`yangbin-code.mjs`). Offline 60-task repair rose from `28.3%` to **`63.3%`** (preserving 10 abstentions and 12 misses). In an independent **SWE-bench 500** real-model verifier experiment, a Qwen3-4B-Instruct LoRA verifier achieved **`79.4%`** OOF across 4 unseen repos (vs. `66.4%` static baseline).
- **3. Multimodal RAG 2.0, Adaptive Memory & Claim Grounding:** Native vision pipeline (EXIF orientation, metadata stripping, dual OpenAI/Anthropic payloads) + 5 MB document ingestion 2.0 (`.docx/.xlsx/PDF/HTML/repos`); **HMMEM-Lite adaptive memory gating & conflict workbench** improved 72-task multi-hop Recall@3 from `37.5%` to **`79.2%`** with zero stale-fact pollution; **ClaimGroundingVerifier** achieved **`94.87%`** hallucination F1 and **`88.89%`** cross-document conflict F1 (`1.13 ms` P95 on 90 real Java tasks). In a separate A5000 GPU run, Qwen2.5-VL-7B reached **`96.9%` R@5** (`2.0x` vs. RapidOCR) at `132 ms` TTFT.
- **4. Cross-Stack Security Firewall & Atomic Budget Control:** Synchronized pre-egress PII guards across Java (`PiiGuardService`) and Node (`outbound-pii-guard.mjs`) with **`24/24 (100%)`** cross-stack rule parity, plus an indirect prompt-injection firewall for RAG/MCP (`<untrusted_evidence>` isolation and encoded exfiltration checks) reaching **TPR `91.67%` / FPR `0.00%` / F1 `95.65%` / P95 `0.36 ms`** across 96 red-team cases (retaining 4 subtle semantic evasions). A 32-thread USD cap concurrency stress test confirmed zero overcharge and zero double billing.
- **5. Eval Studio Online A/B CI & Chaos Resilience:** SHA-256 immutable WAL frozen datasets + 1,000-resample Paired Bootstrap 95% CI + exact two-sided McNemar gating (`PROMOTE / REJECT`). A stdlib `chaos_bench.py` suite injected 6 fault classes and **reproduced and fixed** real EventBus slow-subscriber blocking and SSE backpressure flaws.
- **6. Work DAG 2.0, Zero-Cost `/demo` & Desktop App:** Bounded-parallel Work DAG with custom templates, **node-level HITL review resuming with zero upstream reruns**, and `.md/.docx/.pdf` export; `Ctrl/Cmd+K` command palette, 4-tab right Inspector, zero-login `/demo`, and Electron desktop app with CRC32 WAL logging (`42/42` Node tests passing).

### Verified Benchmarks & Ablations

![Yangbin AI Agent v1.1.0 Benchmarks & Ablations]({{ '/images/yangbin-ai-agent/benchmarks-overview.svg' | relative_url }})

### `v1.1.0` Ten Functional Upgrade Rounds (F01–F10)

- **F01 Live Artifacts Canvas:** Sandboxed sidebar `iframe` (`sandbox="allow-scripts"`) rendering HTML/SVG/Mermaid/ECharts with WAL-backed version diff & hunk patches.
- **F02 Visual Work DAG Builder:** Interactive node/edge canvas with cycle validation and `.yangbin-workflow.json` export/import bundles.
- **F03 Voice & AV Timestamp RAG:** `.srt/.vtt/.lrc` subtitle & WAV duration ingestion yielding `[mm:ss-mm:ss]` citations (`app.voice.enabled=false`).
- **F04 Controlled Browser Agent:** SSRF-allowlisted Playwright DOM bounding boxes & HITL submit gate (`app.browser-agent.enabled=false`).
- **F05 Deep Research Engine:** Bounded sub-query tree, claim-contradiction matrix (`ClaimGroundingVerifier`) & POI `.docx` / iText 9 `.pdf` export.
- **F06–F10 Autonomy & Collaboration:** 5-field Cron + HMAC + DLQ replay (`F06`); Stdio LSP bridge & Issue→PR workflow (`F07`); 3-Tier HMMEM Graph Studio + Obsidian/JSON-LD export (`F08`); IDE JSON-RPC ACP + IM Bot gateway (`F09`); `OWNER/EDITOR/VIEWER` RBAC & PII-redacted `/s/:token` snapshots (`F10`).

![F01 Live Artifacts Canvas]({{ '/images/yangbin-ai-agent/v110-artifacts-canvas.png' | relative_url }})
![F05 Deep Research Matrix & Export]({{ '/images/yangbin-ai-agent/v110-deep-research.png' | relative_url }})
![F08 3-Tier HMMEM Graph Studio]({{ '/images/yangbin-ai-agent/v110-hmmem-studio.png' | relative_url }})

### Real Chrome 1440px Product Screenshots

![Speculative Cascade, Best-of-K & 4-Tab Inspector Drawer]({{ '/images/yangbin-ai-agent/demo-repair-inspector.png' | relative_url }})
*Zero-login `/demo` workspace highlighting Speculative Cascade, Coding Best-of-K, Hunk review, and the 4-tab Inspector.*

![Memory Grounding & Claim-Level Verification]({{ '/images/yangbin-ai-agent/demo-memory-grounding.png' | relative_url }})
*Claim-level 4-state grounding, cross-document conflict alerts, and memory provenance drawer.*

![HMMEM Conflict Workbench & Retrieval Comparison]({{ '/images/yangbin-ai-agent/hmmem-conflict-workbench.png' | relative_url }})
*HMMEM-Lite adaptive memory gating: flat vs. gated retrieval comparison and stale-fact conflict resolution.*

![Eval Studio Online A/B Statistical Gating]({{ '/images/yangbin-ai-agent/eval-studio-ab.png' | relative_url }})
*Eval Studio: immutable frozen datasets with Paired Bootstrap 95% CI and exact McNemar `PROMOTE / REJECT` gates.*

![Work DAG Node-Level Human-in-the-Loop Review]({{ '/images/yangbin-ai-agent/work-dag-hitl.png' | relative_url }})
*Work DAG 2.0: node-level human review checkpoints with surgical revisions and zero upstream reruns.*

![Ctrl/Cmd+K Global Command Palette]({{ '/images/yangbin-ai-agent/command-palette.png' | relative_url }})
*Unified workspace navigation via `Ctrl/Cmd+K` across Chat, Work DAG, Coding, Memory, Eval Studio, and Security.*

### Verification Scope & Honest Boundaries

- **Deduplicated Local Verification (0 New External Dependencies):** Java Maven `1,186/1,187 PASS` (1 Windows POSIX skip), Node Coding `531/536 PASS` (5 Linux `bwrap` skips), Electron Desktop `42/42 PASS`, Python `329 PASS` (2 POSIX skips) — **`2,088+` total offline passes**; Real Chrome multi-viewport `12/12` suites PASS, full-stack SHA-256 backup/restore rehearsal PASS, and `yangbin_doctor.py` `14/14 PASS`.
- **Attribution & Scope:** The repository began from the `yu-ai-agent` course project and reuses the open-source `pi` SDK runtime; the `v0.4.0–v1.0.0` architecture, WAL, Cascade router, Best-of-K, HMMEM-Lite, Multimodal RAG 2.0, Claim Verifier, Firewall, Eval Studio, Work DAG HITL, and Desktop App are independent engineering additions. Offline deterministic benchmarks are not production SLAs, and all failure cases and limitations are preserved in the repository receipts.
