---
layout: single
lang: zh-CN
translation_url: /projects/yangbin-ai-agent/
title: "Yangbin AI Agent"
permalink: /zh/projects/yangbin-ai-agent/
author_profile: true
---

![Yangbin AI Agent v1.1.0 旗舰横幅]({{ '/images/yangbin-ai-agent/hero-banner.svg' | relative_url }})

一个将**自适应级联路由、Coding Agent Best-of-K & LSP/ACP、Artifacts 沙箱画布、Visual DAG、音视频字幕 RAG 与 3-Tier HMMEM、Deep Research 引擎、Cron/HMAC 自治调度、跨端安全防火墙、在线 A/B 评测台、团队 RBAC 与自研 CRC32 WAL** 统一在账号隔离体系内的全栈多模态 AI Agent 工程平台（Vue 3 + Python 网关 + Spring Boot / Spring AI + Node 24 / `pi` SDK + Electron 桌面端）。

[免登录交互 `/demo` (纯静态零 API)](https://bstronger1.github.io/yangbin-demo/) · [源代码 (GitHub)](https://github.com/BStronger1/yangbin-ai-agent) · [线上体验 (v0.5.0)](https://www.yangbinai.homes/) · [架构文档](https://github.com/BStronger1/yangbin-ai-agent/blob/main/docs/ARCHITECTURE-V2.md)

*版本边界说明：公网 [www.yangbinai.homes](https://www.yangbinai.homes/) 当前稳定运行已发布的 `v0.5.0`；本页重点展示本地已完成架构升级（Round 0）、15 轮工程打磨（Iter 01–15）与 **10 轮产品功能扩展（F01–F10）** 的 `v1.1.0` 全栈工程基线（全程保持 **0 新增外部依赖**）。所有指标严格区分真实模型实测与离线确定性基准。*

### 产品实录演示 (`/demo` Walkthrough)

![Yangbin AI Agent v1.1.0 在线交互演示实录动图]({{ '/images/yangbin-ai-agent/demo-walkthrough.gif' | relative_url }})
*无需登录或密钥即可体验 [bstronger1.github.io/yangbin-demo](https://bstronger1.github.io/yangbin-demo/)（零外部请求、1440px/390px 双视口验收）。*

### 六大核心工程模块

- **1. 自适应级联路由与推理优化：** 实现执行级 Speculative Cascade（`0.5 ms` 规则质量门 + 单次有界升档）与 `PromptPrefixPlanner` 前缀稳定化；120 题离线盲测较静态路由 **`+18.33 pp`**（精确 McNemar `p = 2.98e-6`，净省费 `39.75%`），200 轮前缀复用率 `91.97%`。在独立 64M MiniMind-3 路由模型实验中，通过 `SFT -> GRPO-Exact -> EU-Decode -> 2-Pass LCP` 将真实盲测准确率提升至 **`94.5%`**（较纯强模型省费 `30.4%`），GPU 延迟从 `422 ms` 降至 `21 ms`。
- **2. Coding Agent 工程闭环与 Test-Time Scaling：** 复用 `pi` SDK 并扩展 **Best-of-K** 隔离并发修复、`exec-verifier-v1` 盲臂验证、**Hunk 级局部 Diff + TOCTOU SHA-256 + 隔离 Git 分支**、**6 语言符号依赖子图压缩**（40 文件仓 `9,400 -> 269` 字符，压缩 `97.14%`）、不可变 Checkpoint Fork 与独立 CLI（`yangbin-code.mjs`）。60 题离线基准通过率 `28.3% -> 63.3%`（保留 10 例拒答与 12 例未通过）；在独立 **SWE-bench 500** 真实任务实验中，基于 Qwen3-4B-Instruct LoRA 校验证实现 4 个未见仓库 OOF **`79.4%`**（静态基线 `66.4%`）。
- **3. 多模态 RAG 2.0、自适应记忆与声明核验：** 原生视觉通路（EXIF 校正/去元数据/OpenAI & Anthropic 双协议）+ `.docx/.xlsx/PDF/HTML/代码仓` 5 MB 入库 2.0；**HMMEM-Lite 自适应检索门控与记忆冲突裁决台**在 72 题多跳盲测中将 Recall@3 从 `37.5%` 提升至 **`79.2%`**（旧事实零污染）；**ClaimGroundingVerifier** 在 90 题真实 Java 基准实现幻觉 F1 **`94.87%`**、跨文档矛盾 F1 **`88.89%`**（P95 `1.13 ms`）。在独立 A5000 GPU 真实多模态实验中，Qwen2.5-VL-7B 达到 **`96.9%` R@5**（`2.0x` 于 RapidOCR）、TTFT **`132 ms`**。
- **4. 跨端安全防火墙与账本防超扣：** Java `PiiGuardService` 与 Node `outbound-pii-guard.mjs` 在发送前执行 8 类核心规则四态门控（跨端一致率 **`24/24 = 100%`**）；RAG/MCP 间接提示注入防火墙采用 `<untrusted_evidence>` 隔离与编码外泄检测，96 题真实跨端红队基准 **TPR `91.67%` / FPR `0.00%` / F1 `95.65%` / P95 `0.36 ms`**（诚实保留 4 例隐晦语义绕过）。32 线程并发 USD 预算争抢零超扣、零重复计费。
- **5. Eval Studio 在线 A/B 门禁与混沌韧性：** 结合自研 CRC32 WAL 不可变 SHA-256 冻结集、1000 次 Paired Bootstrap 95% CI 与精确双侧 McNemar 检验自动输出 `PROMOTE / REJECT` 门禁。纯标准库 `chaos_bench.py` 注入 6 类故障，**实证复现并修复**了 EventBus 慢订阅阻塞主路径与 SSE 上游背压缺陷。
- **6. Work DAG 2.0、免登录 `/demo` 与桌面端：** 有界并行 Work DAG 支持自定义模板、**节点级人工审阅（HITL）上游零重跑恢复**及 `.md/.docx/.pdf` 导出；前端提供 `Ctrl/Cmd+K` 命令面板、四标签右侧 Inspector 与免登录零成本 `/demo`；Electron 桌面端接入 CRC32 本地日志与系统托盘（Node 回归 `42/42 PASS`）。

### 实证基准与消融总览

![Yangbin AI Agent v1.1.0 基准与消融总览]({{ '/images/yangbin-ai-agent/benchmarks-overview.svg' | relative_url }})

### `v1.1.0` 十轮产品能力升级（F01–F10）

- **F01 Live Artifacts 画布：** 对话侧栏 CSP 沙箱 `iframe` 实时渲染 HTML/SVG/Mermaid/ECharts，支持版本历史、逐行 Diff 与局部 Hunk 修订（WAL 持久化）。
- **F02 Visual Work DAG：** 拖拽节点编排与 `.yangbin-workflow.json` 无环校验导出/导入，支持节点级模型/预算/HITL 检查点配置。
- **F03 语音交互 & AV 时间戳 RAG：** `.srt/.vtt/.lrc` 字幕与 WAV 时长入库，输出 `[mm:ss-mm:ss]` 时间戳引用（`app.voice.enabled=false`）。
- **F04 受控 Browser Use + HITL：** SSRF 白名单、`DOM Box` 标注与表单填充提交门禁（`app.browser-agent.enabled=false`）。
- **F05 Deep Research 引擎：** 有界研究树、多源矛盾矩阵、`ClaimGroundingVerifier` 交叉核验及 POI `.docx` / iText `.pdf` 导出。
- **F06–F10 自治与协作闭环：** 5 字段 Cron + HMAC + 死信重放（`F06`）；Stdio LSP 桥接 & Issue→PR（`F07`）；3-Tier HMMEM & Obsidian/JSON-LD（`F08`）；IDE ACP + IM Bot 安全网关（`F09`）；`OWNER/EDITOR/VIEWER` RBAC 与 PII 脱敏 `/s/:token` 只读分享（`F10`）。

![F01 Artifacts 画布与 F02 Visual DAG 编排]({{ '/images/yangbin-ai-agent/v110-artifacts-canvas.png' | relative_url }})
![F05 Deep Research 深度研究矩阵与导出]({{ '/images/yangbin-ai-agent/v110-deep-research.png' | relative_url }})
![F08 三层 HMMEM 记忆图谱工作室]({{ '/images/yangbin-ai-agent/v110-hmmem-studio.png' | relative_url }})

### 真实 Chrome 1440px 界面实拍

![级联路由、Best-of-K 与四标签 Inspector 抽屉]({{ '/images/yangbin-ai-agent/demo-repair-inspector.png' | relative_url }})
*免登录 `/demo` 工作区：展示 Speculative Cascade、Coding Best-of-K、Hunk 审阅与四标签 Inspector。*

![记忆溯源、声明级核验与证据定位]({{ '/images/yangbin-ai-agent/demo-memory-grounding.png' | relative_url }})
*声明级四态核验、跨文档矛盾标注与记忆证据溯源抽屉。*

![HMMEM 冲突裁决台与检索对比]({{ '/images/yangbin-ai-agent/hmmem-conflict-workbench.png' | relative_url }})
*HMMEM-Lite 自适应门控：平铺检索 vs 分层门控对比与旧事实冲突裁决面板。*

![Eval Studio 在线 A/B 统计门禁]({{ '/images/yangbin-ai-agent/eval-studio-ab.png' | relative_url }})
*Eval Studio：不可变冻结集 Paired Bootstrap 95% CI 与精确 McNemar `PROMOTE / REJECT` 门禁。*

![Work DAG 节点级人工审阅（HITL）]({{ '/images/yangbin-ai-agent/work-dag-hitl.png' | relative_url }})
*Work DAG 2.0：节点级人工审阅暂停、局部修订与上游零重跑继续执行。*

![Ctrl/Cmd+K 全局命令面板]({{ '/images/yangbin-ai-agent/command-palette.png' | relative_url }})
*统一工作台交互：`Ctrl/Cmd+K` 快速切换模式、工具、评测与安全诊断。*

### 验证规模与诚实边界

- **本地去重全量回归（0 新增外部依赖）：** Java Maven `1,186/1,187 PASS`（1 项 Windows POSIX skip）、Node Coding `531/536 PASS`（5 项 Linux `bwrap` skip）、Electron Desktop `42/42 PASS`、Python `329 PASS`（2 项 POSIX skip），**共 `2,088+` 离线测试全绿**；真实 Chrome 多视口 `12/12` 套件全绿、全栈 SHA-256 备份恢复演练 `PASS`、环境与公开安全体检 `yangbin_doctor.py` `14/14 PASS`。
- **来源署名与诚实边界：** 仓库起步于课程项目 `yu-ai-agent`，Coding Runtime 复用开源 `pi` SDK；其余 v0.4.0–v1.0.0 全栈架构与评测体系均为独立工程扩展。离线确定性基准不代表真实生产 SLA，所有负例与未解决边界均在仓库文档与回执中完整公开。
