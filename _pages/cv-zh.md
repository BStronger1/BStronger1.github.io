---
layout: archive
lang: zh-CN
translation_url: /cv/
title: "简历"
permalink: /zh/cv/
author_profile: true
---

教育背景
======
* 北京师范大学，认知神经科学与学习国家重点实验室，认知神经科学硕士（在读）
* 理学学士，20XX

研究兴趣
======
* 学习与记忆的认知神经科学
* 记忆增强的大语言模型
* 信息检索与知识组织

项目经历
======
### [Recall Agent — 用户可控记忆的个人 AI 助手]({{ '/zh/projects/recall-agent/' | relative_url }})
**个人项目 · 2026 年 10 月 · AI 辅助开发**

Java 21 · Spring Boot · Vue 3 · Chat Completions 兼容 API

* 构建记忆辅助对话流程，结合近期消息、用户显式保存的偏好 / 事实 / 项目背景与检索知识，并在回答旁展示召回记忆及来源引用。
* 增加自助注册、持久登录和账号绑定工作区，支持跨设备访问与已有浏览器工作区绑定。新账号使用用户自己的模型 API，密钥采用 AES-GCM 加密存储。
* 实现本地关键词检索及 Dify / RAGFlow 适配器；账号工作区目前使用独立的本地知识库。外部适配器已通过固定响应测试，仍需对接真实服务单独验证。
* 将前后端一体化部署到私有 Linux 服务器，配置持久化存储和进程守护；通过 19 项后端测试，以及记忆召回、账号登录、凭据隔离和重启持久化的真实模型验证。

[源代码](https://github.com/BStronger1/recall-agent) · [交互演示](https://bstronger1.github.io/recall-agent/) · [实现与验证]({{ '/zh/projects/recall-agent/' | relative_url }})

### [AI PPT生成]({{ '/zh/projects/ai-ppt-generator/' | relative_url }})
**AI 产品 · 2026 年 10 月**

React / TypeScript · FastAPI · PostgreSQL · Redis / ARQ · LangGraph · python-pptx

* 增加账号级模型选择、API 密钥加密、模型发现和连接测试，实现用户间的凭据隔离。
* 实现六类受众预设与 AI 叙事规划，参考认知负荷、多媒体学习和精加工原则，将规划应用到页面角色、视觉结构、时长分配和演讲备注中。
* 增加大纲级原文摘录、引用校验和编辑后的引用失效处理，在编辑器中展示证据供审查，并将其保留在 PPTX 演讲备注中。
* 在隔离的 Linux 用户环境中部署应用、工作进程、数据库和队列，配置持久化存储与进程守护；验证六页幻灯片的真实模型生成 / 导出流程，以及服务重启后的数据保留。

完整服务仅限授权内网访问；公开页面提供[项目介绍与示例 PPTX]({{ '/zh/projects/ai-ppt-generator/' | relative_url }})。

### Agent Workbench — Agent Harness、Skills 与 RAG 应用开发工作台
**个人项目 · 2026 年 10 月**

[源代码](https://github.com/BStronger1/agent-workbench) · [项目概览]({{ '/zh/projects/agent-workbench/' | relative_url }})

LangChain · LangGraph · Agent Skills · PostgreSQL / pgvector · Embedding / RAG · Playwright · Python / FastAPI · Spring Boot · Vue / TypeScript

* 基于 LangChain/LangGraph 构建规划、编码、验收、评审与有界修复流程，结合 SQLite 检查点、调用账本、人工确认和 Token 预算实现任务执行 Harness，复用已完成响应并阻止不确定付费请求自动重放。
* 设计页面交互修复 Skill，实现按错误类型路由、按需注入参考资料和技能版本固定；接入结构化局部补丁工具，校验唯一锚点与非重叠修改，保留原 HTML、补丁及验收轨迹。
* 使用本地 384 维多语言 Embedding 与 pgvector 构建 RAG，融合中文关键词与向量召回，通过 RRF 排序、空间/项目隔离及来源 ID 校验提供带引用回答。
* 完成 48 次真实模型调用的开发评测。在 8 个固定场景、每方案 16 次修复的 Skill 迭代中，总 Token 从 47,346 降至 31,814（减少 32.8%），总体通过率同为 81.25%；保留全部失败和关闭技能的对照。
* 部署内网 HTTPS，支持用户自选模型及 AES-256-GCM 加密密钥；通过 31 项 Java、48 项 Python 测试及浏览器验证，覆盖真实 pgvector/Embedding、技能路由、补丁边界与状态恢复。

关闭 Skill 的基线通过率为 87.5%，因此技能默认关闭、可选启用。以上是开发场景的非同期对照，未证明质量提升或泛化效果；未进行模型微调。[Skill 评测与取舍](https://github.com/BStronger1/agent-workbench/blob/main/docs/SKILL-EVALUATION.md) · [工作流与 RAG 验证](https://github.com/BStronger1/agent-workbench/blob/main/docs/GRAPH-LIVE-RESULTS.md)


技能
======
* 编程：Python
* 机器学习 / 深度学习
* 数据分析

论文
======
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

学术服务与社会活动
======
* （请补充学术服务、审稿或志愿活动。）
