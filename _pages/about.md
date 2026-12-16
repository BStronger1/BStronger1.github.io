---
lang: en
translation_url: /zh/
permalink: /
title: "Yangbin Zou"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a Master's student at the [State Key Laboratory of Cognitive Neuroscience and Learning](https://brain.bnu.edu.cn/), [Beijing Normal University](https://www.bnu.edu.cn/).

My research interests lie at the intersection of cognitive neuroscience and machine learning, with a particular focus on memory. I am interested in how principles of human memory can inform the design of memory systems for large language models, and vice versa.

Research Interests
======
* Cognitive neuroscience of learning and memory
* Memory-augmented large language models and long-horizon agents
* Multimodal RAG, claim-level grounding, and adaptive routing / test-time scaling
* LLM post-training (SFT / DPO / GRPO) and AI agent safety

Research Highlights
======
* **HMMEM — Hierarchical Multi-Granularity Memory for Long-Horizon Dialogues (First Author · BUPT & BNU Joint Lab · Beijing NSF Project · Under Submission to AAAI 2027):** Inspired by human episodic-to-semantic consolidation and retrieval gating; achieves **90.45%** on LoCoMo (`+4.16 pp`) and **74.00%** on LongMemEval-S (`+6.40 pp`).
* **Multimodal Psychometric Situational Judgment Test Generation (Multimodal PSJT · Core Member · BNU Cognitive Neuroscience Lab):** Combines a Big-Five 4-agent text pipeline, OpenIE visual scene graphs, and Reflexion video workflows, outperforming the Krumm (2024) baseline on psychometric reliability and validity.

Selected Projects
======
**[Yangbin AI Agent — Full-Stack Multimodal AI Agent Platform]({{ '/projects/yangbin-ai-agent/' | relative_url }})** unites adaptive Speculative Cascade routing, Coding Agent Best-of-K & LSP/ACP, Live Artifacts Sandbox, Visual DAG Builder, AV Subtitle RAG & 3-Tier HMMEM, Deep Research Engine, Cron/HMAC Scheduler, cross-stack PII/injection firewalls, Eval Studio online A/B gating, Team RBAC sharing, and a self-built CRC32 WAL inside one account-isolated workspace (Vue 3 + Python + Spring Boot / Spring AI + Node 24 / `pi` SDK + Electron). The local `v1.1.0` baseline passes **2,088+ offline full-stack tests** and 12 real-Chrome multi-viewport suites with **0 new external dependencies**, while [www.yangbinai.homes](https://www.yangbinai.homes/) serves the released `v0.5.0` build. [Interactive `/demo`](https://bstronger1.github.io/yangbin-demo/) · [Project walkthrough & screenshots]({{ '/projects/yangbin-ai-agent/' | relative_url }}) · [Source code](https://github.com/BStronger1/yangbin-ai-agent) · [Live demo (v0.5.0)](https://www.yangbinai.homes/)

**[Recall Agent — Personal AI with User-Controlled Memory]({{ '/projects/recall-agent/' | relative_url }})** combines editable long-term memory, recent conversation history and source-referenced knowledge retrieval. Users can register, bring their own model API and access the same workspace across devices. The private deployment has passed real-model memory-recall and restart-persistence checks. [Interactive demo](https://bstronger1.github.io/recall-agent/) · [Source code](https://github.com/BStronger1/recall-agent)

**[Agent Workbench](https://github.com/BStronger1/agent-workbench)** — A personal AI workspace connecting project memory, self-contained application generation, browser acceptance checks and bounded repair via LangChain/LangGraph checkpoints, pgvector hybrid retrieval, and an opt-in Agent Skill literal-edit tool (48 real-model development calls reduced total tokens by 32.8% at 81.25% acceptance, transparently retaining the 87.5% skills-off control). [Project details]({{ '/projects/agent-workbench/' | relative_url }}) · [Skill evaluation](https://github.com/BStronger1/agent-workbench/blob/main/docs/SKILL-EVALUATION.md)

**[AI PPT生成 — NarrativePPT]({{ '/projects/ai-ppt-generator/' | relative_url }})** converts project materials into editable presentation slides with outline-level source excerpts, citation invalidation, six audience presets, and persistent deployment on a private Linux server. [Project details & sample PPTX]({{ '/projects/ai-ppt-generator/' | relative_url }})

News
======
* **December 2026:** Completed the **Yangbin AI Agent `v1.1.0`** full-stack upgrade (Round 0 + 15 polish rounds + `F01–F10` functional suites & zero-API `/demo`, 0 new external dependencies, 2,088+ offline tests + real-Chrome verification), alongside real-model experiments on SWE-bench 500 LoRA verification (`79.4%` unseen-repo OOF), 64M GRPO-Exact routing (`94.5%` / `-30.4%` cost), and A5000 Qwen2.5-VL-7B multimodal RAG (`96.9%` R@5).
* **October 2026:** Added Recall Agent and AI PPT生成 to my portfolio after validating real-model calls, editable export, and persistence across private Linux server restarts.

Contact
======
Feel free to reach out via email (see the sidebar) if you would like to discuss research or potential collaborations.
