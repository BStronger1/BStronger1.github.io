---
lang: en
translation_url: /zh/cv/
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **M.S. in Cognitive Neuroscience**, Beijing Normal University, State Key Laboratory of Cognitive Neuroscience and Learning (2025.09 – 2028.06 expected) · First-Class Academic Scholarship
* **B.Eng. in Information Security**, Tianjin University of Technology (2021.09 – 2025.06) · National Scholarship

Research Interests
======
* Cognitive neuroscience of learning and memory
* Memory-augmented large language models and long-horizon agents
* Multimodal RAG, claim-level grounding, and adaptive routing / test-time scaling
* LLM post-training (SFT / DPO / GRPO) and AI agent safety

Research Experience
======
### HMMEM — Hierarchical Multi-Granularity Memory for Long-Horizon Dialogues
**First Author · BUPT & BNU Joint Lab · Beijing NSF Project · Under Submission to AAAI 2027**

* Inspired by human episodic-to-semantic consolidation and retrieval gating, designed a hierarchical multi-granularity memory index and adaptive retrieval pipeline to mitigate context noise and stale-fact interference.
* Achieved **90.45%** on LoCoMo (`+4.16 pp`) and **74.00%** on LongMemEval-S (`+6.40 pp`).

### Multimodal Psychometric Situational Judgment Test Generation (Multimodal PSJT)
**Core Member · BNU Cognitive Neuroscience Lab**

* Co-designed a Big-Five 4-agent text workflow, OpenIE visual scene-graph builder, and Reflexion video pipeline for structured multimodal psychometric test generation.
* Outperformed the Krumm (2024) baseline on psychometric reliability and validity metrics.

Projects
======
### [Yangbin AI Agent — Full-Stack Multimodal AI Agent Platform]({{ '/projects/yangbin-ai-agent/' | relative_url }})
**Independent Engineering Upgrade · December 2026 (Local v1.0.0 Baseline / Live v0.5.0)**

Java 21 / Spring Boot / Spring AI · Node 24 / `pi` SDK · Python 3.12 · Vue 3 / Vite 8 · Electron · PostgreSQL / pgvector / Redis

* **Adaptive Cascade & Router Post-Training:** Built execution-level Speculative Cascade (`+18.33 pp` vs. static on 120-task blind benchmark, McNemar `p = 2.98e-6`, `-39.75%` net cost) and prefix stabilizer (`91.97%` reuse over 200 turns); in an independent 64M MiniMind-3 study (`SFT -> GRPO-Exact -> EU-Decode -> 2-Pass LCP`), reached **`94.5%`** blind accuracy (`-30.4%` cost, GPU latency `422 ms -> 21 ms`).
* **Coding Agent Loop & SWE-bench Verifier:** Added isolated Best-of-K repair (`28.3% -> 63.3%` on 60 offline tasks), Hunk-level partial Diff + TOCTOU SHA-256, 6-language symbol-dependency graph compression (`9,400 -> 269` chars, `-97.14%`), and standalone CLI; in an independent SWE-bench 500 real-model study, a Qwen3-4B LoRA verifier reached **`79.4%`** OOF across 4 unseen repos (vs. `66.4%` static).
* **Multimodal RAG 2.0, Adaptive Memory & Grounding:** Shipped native vision pipeline, 5 MB multi-format ingestion, HMMEM-Lite adaptive memory gating (`37.5% -> 79.2%` Recall@3 on 72 multi-hop tasks, zero stale-fact pollution), and `ClaimGroundingVerifier` (`94.87%` hallucination F1, `88.89%` cross-doc conflict F1, `1.13 ms` P95 across 90 Java tasks); independent A5000 Qwen2.5-VL-7B run achieved **`96.9%` R@5** (`2.0x` vs. RapidOCR, `132 ms` TTFT).
* **Security Firewall, Eval Studio & Chaos Resilience:** Unified Java/Node pre-egress PII guards (`24/24` rule parity) and RAG/MCP prompt-injection firewall (96 red-team cases: **TPR `91.67%` / FPR `0.00%` / F1 `95.65%` / P95 `0.36 ms`**, retaining 4 subtle evasions); built Eval Studio (Paired Bootstrap 95% CI + McNemar gates) and 6-fault chaos suite fixing real EventBus/SSE backpressure bugs; **0 new external dependencies**, **2,046+ offline tests PASS** and `14/14` Doctor PASS.

[Source code](https://github.com/BStronger1/yangbin-ai-agent) · [Live demo (v0.5.0)](https://www.yangbinai.homes/) · [Project details & screenshots]({{ '/projects/yangbin-ai-agent/' | relative_url }})

### [Recall Agent — Personal AI with User-Controlled Memory]({{ '/projects/recall-agent/' | relative_url }})
**Personal project · October 2026 · AI-assisted development**

Java 21 · Spring Boot · Vue 3 · Chat Completions-compatible APIs

* Built a memory-assisted conversation workflow combining recent messages, explicitly saved preferences/facts/project context, and retrieved knowledge; exposed recalled memory and source references alongside answers.
* Added self-service registration, persistent login and account-bound workspaces, with cross-device access and a binding flow for existing browser workspaces. New accounts use their own model API credentials, encrypted at rest with AES-GCM.
* Implemented local keyword retrieval and adapters for Dify / RAGFlow; account workspaces currently use isolated local knowledge. External adapters have fixture-based tests and require separate live-service validation.
* Deployed the combined frontend/backend on a private Linux server with persistent storage and process supervision; passed 19 backend tests and live-model checks for memory recall, account login, credential isolation and restart persistence.

[Source code](https://github.com/BStronger1/recall-agent) · [Interactive demo](https://bstronger1.github.io/recall-agent/) · [Implementation and verification]({{ '/projects/recall-agent/' | relative_url }})

### [AI PPT生成 — AI Presentation Generator]({{ '/projects/ai-ppt-generator/' | relative_url }})
**AI Product · October 2026**

React / TypeScript · FastAPI · PostgreSQL · Redis / ARQ · LangGraph · python-pptx

* Added account-specific model selection, API key encryption, model discovery and connection testing, with isolated credentials across users.
* Implemented six audience presets and AI narrative planning informed by cognitive-load, multimedia-learning, and elaboration principles; carried the plan into page roles, visual structure, timing, and speaker notes.
* Added outline-level source excerpts, reference validation, and invalidation of citations after edits; exposed evidence for review in the editor and preserved it in PPTX speaker notes.
* Deployed the application, worker, database, and queue in an isolated Linux user environment with persistent storage and process supervision; verified a six-slide real-model generation/export workflow and data retention after service restarts.

Live access is restricted to the authorized internal network; a [project walkthrough and sample PPTX]({{ '/projects/ai-ppt-generator/' | relative_url }}) are publicly available.

### Agent Workbench — Agent Harness, Skills and RAG
**Personal project · October 2026**

[Source](https://github.com/BStronger1/agent-workbench) · [Project overview](/projects/agent-workbench/)

LangChain · LangGraph · Agent Skills · PostgreSQL / pgvector · Embedding / RAG · Playwright · Python / FastAPI · Spring Boot · Vue / TypeScript

* Built a LangChain/LangGraph harness for planning, coding, browser acceptance, review and bounded repair, with SQLite checkpoints, a call journal, human approval and token-budget checks. Reuses completed replies and blocks automatic replay of uncertain paid requests.
* Designed a UI-repair Agent Skill with error-based routing, on-demand reference context and pinned versions. Added a structured literal-edit tool with unique-anchor and non-overlap checks, preserving original HTML, proposed edits and validation traces.
* Implemented RAG with local 384-dimensional multilingual embeddings and pgvector, combining Chinese-keyword and vector retrieval through RRF, workspace/project isolation and source-ID validation.
* Conducted 48 real-model calls across development evaluations. On eight fixed scenarios with 16 repairs per variant, skill iteration reduced total tokens from 47,346 to 31,814 (32.8%) while aggregate acceptance stayed at 81.25%; retained failures and a skills-off control.
* Deployed on private HTTPS with user-configured models and AES-256-GCM encrypted keys; verified 31 Java and 48 Python tests plus browser checks, covering real pgvector/embeddings, skill routing, edit boundaries and recovery.

The skills-off control accepted 87.5%, so the experimental skill remains opt-in. These non-contemporaneous development comparisons do not establish quality or generalization gains; no fine-tuning was performed. [Skill evaluation and tradeoffs](https://github.com/BStronger1/agent-workbench/blob/main/docs/SKILL-EVALUATION.md) · [Workflow and RAG verification](https://github.com/BStronger1/agent-workbench/blob/main/docs/GRAPH-LIVE-RESULTS.md)


Skills
======
* **Languages:** Python, Java (21), TypeScript / JavaScript, C++, SQL
* **LLM / Agents & Post-Training:** SFT / DPO / GRPO / LoRA, PyTorch, vLLM, Spring AI, LangChain / LangGraph, MCP / Skills, Multimodal RAG, pgvector, BM25 / RRF, Memory-Augmented Agents
* **Systems & Reliability:** Spring Boot, FastAPI, Vue 3 / Vite, Node 24, Electron, Playwright, PostgreSQL, Redis, Linux / Nginx / Docker, CRC32 WAL, Chaos Testing & Statistical Evaluation (Bootstrap / McNemar)

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Honors & Awards
======
* **National Scholarship** (Undergraduate, China)
* **First-Class Academic Scholarship**, Beijing Normal University (Graduate)
* **MCM/ICM Meritorious Winner** (Mathematical Contest in Modeling, International First Prize)
* **Lanqiao Cup National Software & IT Competition**, C/C++ National Third Prize
