---
lang: en
translation_url: /zh/projects/
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

## [Yangbin AI Agent — Full-Stack Multimodal AI Agent Platform]({{ '/projects/yangbin-ai-agent/' | relative_url }})

Unites execution-level **Speculative Cascade** routing, **Coding Agent Best-of-K & Hunk Diff**, Multimodal RAG 2.0, **HMMEM-Lite adaptive memory & conflict workbench**, claim-level grounding, cross-stack PII/prompt-injection firewalls, **Eval Studio online A/B CI**, Work DAG 2.0 (node-level HITL review), and a self-built CRC32 WAL inside one account-isolated workspace.

**Stack:** Vue 3 / Vite 8, Python 3.12, Java 21 / Spring Boot / Spring AI, Node 24 / `pi` SDK, Electron, PostgreSQL / pgvector / Redis.

The local `v1.1.0` baseline passes **2,088+ offline tests** (Java `1,186` / Node `573` / Python `329`), completes ten functional upgrade rounds (`F01–F10`: Live Artifacts, Visual DAG, AV RAG, Browser Agent, Deep Research, Cron Scheduler, LSP/PR, 3-Tier HMMEM, IDE ACP/Bot Gateway, Team RBAC), `12/12` real-Chrome multi-viewport suites, and `14/14` `yangbin_doctor.py` checks with **0 new external dependencies**; [www.yangbinai.homes](https://www.yangbinai.homes/) runs the released `v0.5.0` build.

[Interactive `/demo`](https://bstronger1.github.io/yangbin-demo/) · [Project walkthrough, benchmarks & screenshots]({{ '/projects/yangbin-ai-agent/' | relative_url }}) · [Source code](https://github.com/BStronger1/yangbin-ai-agent) · [Live demo (v0.5.0)](https://www.yangbinai.homes/)

[![Yangbin AI Agent v1.1.0 Flagship Banner]({{ '/images/yangbin-ai-agent/hero-banner.svg' | relative_url }})]({{ '/projects/yangbin-ai-agent/' | relative_url }})

## [Recall Agent — Personal AI with User-Controlled Memory]({{ '/projects/recall-agent/' | relative_url }})

Manage long-term preferences, facts and project context, combine them with recent conversations and retrieved knowledge, and inspect the evidence used in each answer. Self-service accounts keep memory and personal model settings available across devices.

**Stack:** Java 21, Spring Boot, Vue 3, Vite, Chat Completions-compatible APIs.

Verified 19 backend tests and live-model checks for memory recall, personal API configuration, login across devices and persistence after application restarts. The public demo uses sample content; the full service is available on an authorized campus/VPN network.

[Project details and verification]({{ '/projects/recall-agent/' | relative_url }}) · [Interactive demo](https://bstronger1.github.io/recall-agent/) · [Source code](https://github.com/BStronger1/recall-agent)

[![Recall Agent demo workspace with sample memory and context panels]({{ '/images/recall-agent.png' | relative_url }})]({{ '/projects/recall-agent/' | relative_url }})

## [Agent Workbench — Project Memory & Browser-Validated Repair]({{ '/projects/agent-workbench/' | relative_url }})

Connect requirements and retrieved memory to LLM-generated HTML, browser acceptance checks and error-feedback repair. Includes three context strategies, token budgets, run evidence and encrypted user model configuration.

**Stack:** LangChain, LangGraph, Agent Skills, FastAPI, pgvector, Embedding / RAG, Playwright, Spring Boot, Vue / TypeScript.

LangChain/LangGraph role workflows, checkpoint recovery, pgvector hybrid retrieval and cited RAG; verified with 31 Java tests, 48 Python tests and browser checks. The upgrade is deployed on private HTTPS. Six paired real-model tasks with DMXAPI-deepseek-v4-flash made 15 calls with 4/6 accepted, plus 2/2 cited RAG probes passed. All failures are retained; these are development scenarios, not a general benchmark.

Added an Agent Skill and controlled literal-edit tool with error-based routing, on-demand reference context and pinned versions. Across 48 real-model development calls, skill iteration reduced total tokens from 47,346 to 31,814 (32.8%) while aggregate acceptance stayed at 81.25%. The skills-off control accepted 87.5%, so the feature remains opt-in; this is not an independent benchmark. [Skill evaluation](https://github.com/BStronger1/agent-workbench/blob/main/docs/SKILL-EVALUATION.md)

[View project and evidence]({{ '/projects/agent-workbench/' | relative_url }}) · [Source code](https://github.com/BStronger1/agent-workbench)

[![Agent Workbench interface]({{ '/images/agent-workbench.png' | relative_url }})]({{ '/projects/agent-workbench/' | relative_url }})

## [AI PPT生成 — AI Presentation Generator]({{ '/projects/ai-ppt-generator/' | relative_url }})

Turn project materials into editable presentation slides and review the source excerpts behind outline claims. The application includes a project-defense workflow, evidence review, and deployment on a private Linux server.

**Stack:** React / TypeScript, FastAPI, PostgreSQL, Redis / ARQ, LangGraph, python-pptx.

[View project and validation results]({{ '/projects/ai-ppt-generator/' | relative_url }}) · [Download example PPTX]({{ '/files/ai-ppt-generator-demo.pptx' | relative_url }})

[![AI PPT生成 editor with source excerpts and missing-evidence indicators]({{ '/images/ai-ppt-generator-editor.jpg' | relative_url }})]({{ '/projects/ai-ppt-generator/' | relative_url }})
