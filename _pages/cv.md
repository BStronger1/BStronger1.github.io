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
* M.S. in Cognitive Neuroscience, Beijing Normal University, State Key Laboratory of Cognitive Neuroscience and Learning (in progress)
* B.S., 20XX

Research Interests
======
* Cognitive neuroscience of learning and memory
* Memory-augmented large language models
* Retrieval and knowledge organization

Projects
======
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
* Programming: Python
* Machine learning / deep learning
* Data analysis

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Service and outreach
======
* (Add your academic service, reviewing, or volunteering here.)
