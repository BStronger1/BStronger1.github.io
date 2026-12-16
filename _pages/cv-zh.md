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
* **北京师范大学**，认知神经科学与学习国家重点实验室，认知神经科学硕士（2025.09 – 2028.06 预计）· 一等学业奖学金
* **天津理工大学**，信息安全工学学士（2021.09 – 2025.06）· 国家奖学金

研究兴趣
======
* 学习与记忆的认知神经科学
* 记忆增强的大语言模型与长程智能体（Memory-Augmented LLM Agents）
* 多模态 RAG、声明级核验与自适应路由 / 测试时扩展
* 大模型后训练（SFT / DPO / GRPO）与智能体安全边界

研究经历
======
### HMMEM — 面向长程对话的分层多粒度记忆系统
**第一作者 · 北京邮电大学 & 北京师范大学联合课题组 · 北京市自然科学基金项目 · AAAI 2027 在投**

* 受人类情景记忆巩固与检索门控启发，设计分层多粒度记忆索引与自适应检索机制，缓解长程多跳对话中的上下文噪声与旧事实污染问题。
* 在长程对话记忆公开基准取得显著增益：LoCoMo 达到 **90.45%**（`+4.16 pp`），LongMemEval-S 达到 **74.00%**（`+6.40 pp`）。

### 多模态心理情境判断测验生成（Multimodal PSJT）
**核心成员 · 北京师范大学认知神经科学课题组**

* 协同构建大五人格文本四智能体、OpenIE 图像场景图与 Reflexion 视频工作流，自动生成结构化多模态心理情境判断测验素材。
* 在心理测量信度与效度指标上优于 Krumm (2024) 基线。

项目经历
======
### [Yangbin AI Agent — 全栈多模态 AI Agent 工程平台]({{ '/zh/projects/yangbin-ai-agent/' | relative_url }})
**独立工程升级 · 2026 年 12 月（本地 v1.0.0 基线 / 线上 v0.5.0）**

Java 21 / Spring Boot / Spring AI · Node 24 / `pi` SDK · Python 3.12 · Vue 3 / Vite 8 · Electron · PostgreSQL / pgvector / Redis

* **级联路由与后训练实验：** 落地执行级 Speculative Cascade（120 题离线盲测 **`+18.33 pp`**，McNemar `p = 2.98e-6`，净省费 `39.75%`）与前缀稳定器（200 轮复用 `91.97%`）；独立 64M MiniMind-3 路由模型经 `SFT -> GRPO-Exact -> EU-Decode -> 2-Pass LCP` 在真实盲测达 **`94.5%`**（省费 `30.4%`，延迟 `422 ms -> 21 ms`）。
* **Coding Agent 工程闭环与 SWE-bench 校验：** 扩展 Best-of-K 隔离并发修复（60 题离线 `28.3% -> 63.3%`）、Hunk 局部 Diff + TOCTOU SHA-256、6 语言符号依赖子图压缩（`9,400 -> 269` 字符，`-97.14%`）及独立 CLI；独立 SWE-bench 500 真实实验以 Qwen3-4B LoRA 校验器在 4 个未见仓库达 **`79.4%`** OOF（静态基线 `66.4%`）。
* **多模态 RAG 2.0、自适应记忆与声明核验：** 落地原生视觉通路、5 MB 多格式入库、HMMEM-Lite 自适应检索门控（72 题多跳 Recall@3 `37.5% -> 79.2%`，旧事实零污染）与 `ClaimGroundingVerifier`（90 题真实 Java 幻觉 F1 **`94.87%`** / 跨文档矛盾 F1 `88.89%` / P95 `1.13 ms`）；独立 A5000 Qwen2.5-VL-7B 实验达 **`96.9%` R@5**（`2.0x` 于 RapidOCR，TTFT `132 ms`）。
* **跨端防火墙、在线 A/B 与混沌韧性：** 同步 Java/Node 发送前 PII 门控（`24/24` 跨端一致）与 RAG/MCP 间接提示注入防火墙（96 题红队 **TPR `91.67%` / FPR `0.00%` / F1 `95.65%` / P95 `0.36 ms`**，诚实保留 4 例绕过）；构建 Eval Studio（Paired Bootstrap 95% CI + McNemar 门禁）与 6 类混沌基准，实证复现并修复 EventBus 与 SSE 背压缺陷；全程 **0 新增外部依赖**，本地去重回归 **2,046+ PASS** 与 Doctor `14/14 PASS`。

[源代码](https://github.com/BStronger1/yangbin-ai-agent) · [线上体验 (v0.5.0)](https://www.yangbinai.homes/) · [项目详情与实拍]({{ '/zh/projects/yangbin-ai-agent/' | relative_url }})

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
* **编程语言：** Python、Java (21)、TypeScript / JavaScript、C++、SQL
* **LLM / Agent 与后训练：** SFT / DPO / GRPO / LoRA、PyTorch、vLLM、Spring AI、LangChain / LangGraph、MCP / Skills、多模态 RAG、pgvector、BM25 / RRF、HMMEM 记忆系统
* **全栈与工程可靠性：** Spring Boot、FastAPI、Vue 3 / Vite、Node 24、Electron、Playwright、PostgreSQL、Redis、Linux / Nginx / Docker、CRC32 WAL、混沌工程与统计评测（Bootstrap / McNemar）

论文
======
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

荣誉与奖项
======
* **国家奖学金**（本科期间）
* **北京师范大学一等学业奖学金**（硕士期间）
* **美国大学生数学建模竞赛（MCM/ICM）Meritorious Winner（国际一等奖）**
* **蓝桥杯全国软件和信息技术专业人才大赛 C/C++ 程序设计全国三等奖**
