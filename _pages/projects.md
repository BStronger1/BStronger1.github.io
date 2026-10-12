---
lang: en
translation_url: /zh/projects/
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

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
