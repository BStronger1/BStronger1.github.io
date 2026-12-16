---
lang: zh-CN
translation_url: /
permalink: /zh/
title: "Yangbin Zou"
author_profile: true
---

我目前是[北京师范大学](https://www.bnu.edu.cn/)[认知神经科学与学习国家重点实验室](https://brain.bnu.edu.cn/)的硕士研究生。

我的研究兴趣位于认知神经科学与机器学习的交叉领域，尤其关注记忆。我希望探索人类记忆的原理如何启发大语言模型的记忆系统设计，以及模型研究如何反过来帮助理解人类记忆。

研究兴趣
======
* 学习与记忆的认知神经科学
* 记忆增强的大语言模型与长程智能体（Memory-Augmented LLM Agents）
* 多模态检索增强生成（RAG）、声明级核验与自适应路由 / 测试时扩展
* 大模型后训练（SFT / DPO / GRPO）与智能体安全边界

研究进展
======
* **HMMEM — 面向长程对话的分层多粒度记忆系统（第一作者 · 北邮 & 北师大联合课题组 · 北京市自然科学基金项目 · AAAI 2027 在投）**：受人类情景记忆向语义记忆巩固与检索门控启发，构建分层多粒度记忆索引与检索机制；在 LoCoMo 基准达到 **90.45%**（较强基线 `+4.16 pp`），在 LongMemEval-S 达到 **74.00%**（`+6.40 pp`）。
* **多模态心理情境判断测验生成（Multimodal PSJT · 核心成员 · 北师大认知神经科学课题组）**：融合大五人格文本四智能体、OpenIE 图像场景图与 Reflexion 视频生成工作流，在心理测量信度与效度指标上优于 Krumm (2024) 基线。

精选项目
======
**[Yangbin AI Agent — 全栈多模态 AI Agent 工程平台]({{ '/zh/projects/yangbin-ai-agent/' | relative_url }})** 将自适应级联路由、Coding Agent Best-of-K & LSP/ACP、Artifacts 沙箱画布、Visual DAG、音视频字幕 RAG 与三层 HMMEM、Deep Research 引擎、Cron 自治调度、跨端安全防火墙、在线 A/B 评测台、团队 RBAC 与自研 CRC32 WAL 统一在账号隔离体系内（Vue 3 + Python + Spring Boot / Spring AI + Node 24 / `pi` SDK + Electron）。本地 `v1.1.0` 基线在 **0 新增外部依赖**下完成 2,088+ 离线全栈测试与真实 Chrome 12 套件验收；公网 [www.yangbinai.homes](https://www.yangbinai.homes/) 运行已发布的 `v0.5.0`。[免登录交互 `/demo`](https://bstronger1.github.io/yangbin-demo/) · [项目详情与实拍]({{ '/zh/projects/yangbin-ai-agent/' | relative_url }}) · [源代码](https://github.com/BStronger1/yangbin-ai-agent) · [线上体验 (v0.5.0)](https://www.yangbinai.homes/)

**[Recall Agent — 用户可控记忆的个人 AI 助手]({{ '/zh/projects/recall-agent/' | relative_url }})** 将可编辑的长期记忆、近期会话和带来源引用的知识检索结合起来。用户可自助注册、配置自己的模型 API，并跨设备访问同一工作区。私有部署已通过真实模型记忆召回与重启持久化验证。[交互演示](https://bstronger1.github.io/recall-agent/) · [源代码](https://github.com/BStronger1/recall-agent)

**[Agent Workbench](https://github.com/BStronger1/agent-workbench)** 是一个个人 AI 工作台，连接项目记忆、自包含应用生成、浏览器交互检查和有限次数修复。支持基于 LangChain / LangGraph 的角色工作流、检查点恢复、pgvector 混合检索与可选 Agent Skill 局部补丁（48 次真实模型开发评测总 Token 降低 32.8%，总体通过率 81.25%，诚实保留 87.5% 关闭对照）。[项目详情]({{ '/zh/projects/agent-workbench/' | relative_url }}) · [Skill 评测报告](https://github.com/BStronger1/agent-workbench/blob/main/docs/SKILL-EVALUATION.md)

**[AI PPT生成（NarrativePPT）]({{ '/zh/projects/ai-ppt-generator/' | relative_url }})** 将项目材料转化为可编辑幻灯片，并为大纲要点提供原文摘录与引用校验。应用包含六类受众叙事规划、证据审查和私有 Linux 服务器上的持久化部署。[项目详情与示例 PPTX]({{ '/zh/projects/ai-ppt-generator/' | relative_url }})

动态
======
* **2026 年 12 月：** 完成 **Yangbin AI Agent `v1.1.0`** 全栈升级（Round 0 底座 + 15 轮工程打磨 + `F01–F10` 十轮产品功能升级与纯静态在线 `/demo`，0 新增外部依赖，2,088+ 离线全栈测试与真实 Chrome 验收），并完成 SWE-bench 500 LoRA 校验器（未见仓 OOF 79.4%）、64M GRPO-Exact 路由（94.5% / 省费 30.4%）与 A5000 Qwen2.5-VL-7B 多模态检索（96.9% R@5）真机实验。
* **2026 年 10 月：** 将 Recall Agent 与 AI PPT生成加入项目集，完成真实模型调用、可编辑导出与私有 Linux 服务器重启持久化验证。

联系
======
欢迎通过电子邮件联系我（见侧栏），交流研究或潜在合作。
