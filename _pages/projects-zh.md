---
layout: archive
lang: zh-CN
translation_url: /projects/
title: "项目"
permalink: /zh/projects/
author_profile: true
---

## [Yangbin AI Agent — 全栈多模态 AI Agent 工程平台]({{ '/zh/projects/yangbin-ai-agent/' | relative_url }})

将执行级 **Speculative Cascade** 级联路由、**Coding Agent Best-of-K & Hunk Diff**、多模态 RAG 2.0、**HMMEM-Lite 自适应图记忆与冲突裁决台**、声明级四态核验、跨端 PII/注入防火墙、**Eval Studio 在线 A/B 门禁**、Work DAG 2.0（HITL 节点审阅）与自研 CRC32 WAL 统一在账号隔离体系内。

**技术栈：** Vue 3 / Vite 8、Python 3.12、Java 21 / Spring Boot / Spring AI、Node 24 / `pi` SDK、Electron、PostgreSQL / pgvector / Redis。

本地 `v1.1.0` 基线在 **0 新增外部依赖**下完成 **2,088+ 离线测试**（Java `1,186` / Node `573` / Python `329`）、`F01–F10` 十轮产品能力闭环、真实 Chrome 三视口 `12/12` 套件及 `yangbin_doctor.py` `14/14` 体检；公网 [www.yangbinai.homes](https://www.yangbinai.homes/) 运行已发布的 `v0.5.0`。

[免登录交互 `/demo`](https://bstronger1.github.io/yangbin-demo/) · [项目详情、基准与实拍]({{ '/zh/projects/yangbin-ai-agent/' | relative_url }}) · [源代码](https://github.com/BStronger1/yangbin-ai-agent) · [线上体验 (v0.5.0)](https://www.yangbinai.homes/)

[![Yangbin AI Agent v1.1.0 旗舰横幅]({{ '/images/yangbin-ai-agent/hero-banner.svg' | relative_url }})]({{ '/zh/projects/yangbin-ai-agent/' | relative_url }})

## [Recall Agent — 用户可控记忆的个人 AI 助手]({{ '/zh/projects/recall-agent/' | relative_url }})

管理长期偏好、事实和项目背景，将其与近期对话和检索知识结合，并查看回答所使用的依据。自助账号让记忆和个人模型配置能够跨设备使用。

**技术栈：** Java 21、Spring Boot、Vue 3、Vite、Chat Completions 兼容 API。

通过 19 项后端测试，以及记忆召回、个人 API 配置、跨设备登录和应用重启后持久化的真实模型验证。公开演示使用示例内容；完整服务需要授权校园网 / VPN 访问。

[项目详情与验证]({{ '/zh/projects/recall-agent/' | relative_url }}) · [交互演示](https://bstronger1.github.io/recall-agent/) · [源代码](https://github.com/BStronger1/recall-agent)

[![Recall Agent 演示工作区，展示示例记忆与上下文面板]({{ '/images/recall-agent.png' | relative_url }})]({{ '/zh/projects/recall-agent/' | relative_url }})

## [Agent Workbench — 项目记忆与浏览器验证修复]({{ '/zh/projects/agent-workbench/' | relative_url }})

实现“需求与记忆上下文 → 模型生成 HTML → 浏览器验收 → 错误反馈修复”的 AI 应用工作流，支持三种上下文策略、Token 预算、运行证据和加密保存的用户模型配置。

**技术栈：** Java 21、Spring Boot、Vue 3、TypeScript、Playwright。

基于 LangChain / LangGraph 的角色工作流、检查点恢复、pgvector 混合检索和带引用 RAG；通过 31 项 Java、48 项 Python 测试与实际浏览器验证。新版已部署内网 HTTPS；使用 DMXAPI-deepseek-v4-flash 完成 6 项同契约单角色/多角色真实任务（15 次调用，4/6 验收通过）及 2/2 项带引用 RAG 验证。失败记录完整保留，结果仅适用于这些开发场景。

新增 Agent Skill 与受控局部补丁工具，支持按错误路由、按需参考资料及版本固定。48 次真实模型调用的开发评测中，Skill 迭代将总 Token 从 47,346 降至 31,814（减少 32.8%），总体通过率同为 81.25%；关闭 Skill 的基线为 87.5%，因此保持可选启用。不是独立泛化基准。 [Skill 评测报告](https://github.com/BStronger1/agent-workbench/blob/main/docs/SKILL-EVALUATION.md)

[查看项目与验证依据]({{ '/zh/projects/agent-workbench/' | relative_url }}) · [源代码](https://github.com/BStronger1/agent-workbench)

[![Agent Workbench 界面]({{ '/images/agent-workbench.png' | relative_url }})]({{ '/zh/projects/agent-workbench/' | relative_url }})

## [AI PPT生成]({{ '/zh/projects/ai-ppt-generator/' | relative_url }})

将项目材料转化为可编辑幻灯片，并查看大纲要点所依据的原文摘录。应用包含项目答辩流程、证据审查和私有 Linux 服务器部署。

**技术栈：** React / TypeScript、FastAPI、PostgreSQL、Redis / ARQ、LangGraph、python-pptx。

[查看项目与验证结果]({{ '/zh/projects/ai-ppt-generator/' | relative_url }}) · [下载示例 PPTX]({{ '/files/ai-ppt-generator-demo.pptx' | relative_url }})

[![AI PPT生成编辑器，展示来源摘录与缺失证据提示]({{ '/images/ai-ppt-generator-editor.jpg' | relative_url }})]({{ '/zh/projects/ai-ppt-generator/' | relative_url }})
