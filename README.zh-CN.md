# Awesome Agent Evals

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-evals/actions/workflows/validate.yml/badge.svg)

> 给要走出 Demo 的 LLM Agent：基准、评测框架与可观测性工具合集。

Agent 评测是三个独立问题：基准决定测什么，评测框架让运行可复现，可观测性工具解释线上发生了什么。本清单把这几层分开，方便按需组装，而不是押注单一框架。

只收录公开项目或开放基准。Star 数是 2026-12-26 的热度快照，不代表推荐强度。优先选择你能真正运行环境、也能读到评分代码的基准。

**快照日期 2026-12-26** · **42 个条目** · **6 个分节** · **41 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 给 LLM 功能或 Agent 搭可重复的评测套件 | [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) |
| 评估 RAG 答案的忠实度与上下文相关性 | [Ragas](https://github.com/vibrantlabsai/ragas) |
| 把 prompt 与 Agent 断言放进 CI | [Promptfoo](https://github.com/promptfoo/promptfoo) |
| 用真实仓库 issue 测编码 Agent | [SWE-bench](https://github.com/SWE-bench/SWE-bench) |
| 端到端测命令行任务完成能力 | [Terminal-Bench](https://github.com/harbor-framework/terminal-bench) |
| 衡量函数调用准确率 | [Gorilla / BFCL](https://github.com/ShishirPatil/gorilla) |
| 测能操作桌面、浏览器或手机的 Agent | [OSWorld](https://github.com/xlang-ai/OSWorld) |
| 追踪并评估线上 LLM/Agent 调用 | [Langfuse](https://github.com/langfuse/langfuse) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [软件工程、终端与机器学习任务](#软件工程终端与机器学习任务)
- [计算机操作、Web Agent 与知识工作](#计算机操作web-agent-与知识工作)
- [工具使用、API 调用与多轮交互](#工具使用api-调用与多轮交互)
- [评测框架与组件指标](#评测框架与组件指标)
- [追踪与生产可观测性](#追踪与生产可观测性)
- [可运行的 Agent 基线](#可运行的-agent-基线)
- [收录原则](#收录原则)

## 软件工程、终端与机器学习任务

长程任务：Agent 修改真实环境，评分器检查最终仓库、命令历史或模型产物。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench) | 真实 GitHub issue 配仓库快照；Agent 提交补丁，以测试是否通过判定 resolved。 | 6.4k |
| [Multi-SWE-bench](https://github.com/multi-swe-bench/multi-swe-bench) | 把 SWE-bench 的设题方式扩展到 Python 之外的多语言 issue 修复基准。 | 368 |
| [Terminal-Bench](https://github.com/harbor-framework/terminal-bench) | 容器化的命令行任务，用来端到端衡量终端 Agent 表现，附带任务环境与运行器。 | 1.3k |
| [MLE-bench](https://github.com/openai/mle-bench) | 由 Kaggle 竞赛构建的机器学习工程基准，带时间和算力约束。 | 1.8k |
| [ASTA-Bench](https://github.com/allenai/asta-bench) | 评估 AI Agent 完成数据驱动科研任务的基准套件。 | 148 |
| [SWE-smith](https://github.com/SWE-bench/SWE-smith) | 批量生成合成软件工程任务与代码破坏，用于训练或压力测试 SWE Agent。 | 855 |

## 计算机操作、Web Agent 与知识工作

带观察、动作与目标校验的交互环境。用于 CI 前先看环境重置成本和评分器确定性。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [OSWorld](https://github.com/xlang-ai/OSWorld) | 通过屏幕、键盘和鼠标动作，在真实操作系统环境中完成开放式计算机任务。 | 3.3k |
| [WebArena](https://github.com/web-arena-x/webarena) | 可自托管的网站与真实浏览器任务，用功能正确性测试而非表层字符串匹配来评分。 | 1.7k |
| [VisualWebArena](https://github.com/web-arena-x/visualwebarena) | 视觉 Web Agent 基准，完成任务需要理解截图并进行视觉定位。 | 488 |
| [AndroidWorld](https://github.com/google-research/android_world) | 在模拟器上运行动态 Android 任务，并用程序化奖励校验自主 Agent。 | 1.1k |
| [WindowsAgentArena](https://github.com/microsoft/WindowsAgentArena) | 可扩展的 Windows 环境，用真实应用评估多模态 Agent。 | 932 |
| [WorkArena](https://github.com/ServiceNow/WorkArena) | 构建在 ServiceNow 上的浏览器 Agent 基准，任务贴近企业常见知识工作。 | 285 |
| [TheAgentCompany](https://github.com/TheAgentCompany/TheAgentCompany) | 模拟软件公司：带长程任务、同事、工具与代码库，供自主 Agent 在其中工作。 | 841 |
| [AssistantBench](https://github.com/oriyor/assistantbench) | 让 Web Agent 处理真实、耗时的助理任务，需要搜索、浏览和整合信息。 | 72 |
| [GAIA](https://huggingface.co/datasets/gaia-benchmark/GAIA) | 真实世界问题的通用助手基准，需要推理、浏览与工具使用；以 Hugging Face 数据集发布。 | — |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) | Gym 风格环境，用统一的浏览器 Agent 任务、观察与动作接口连接多个 Web 基准。 | 1.5k |

## 工具使用、API 调用与多轮交互

重点考察工具选择、参数准确率、用户模拟，以及重复试验下的可靠性。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Tau2-Bench](https://github.com/sierra-research/tau2-bench) | τ-bench 的继任者，评测真实领域里的工具—Agent—用户交互，包括 Agent 与模拟用户都能操作环境的双控场景。 | 2.7k |
| [Tau-Bench](https://github.com/sierra-research/tau-bench) | 原始工具—Agent—用户基准，带模拟用户，并用重复试验的 pass^k 衡量可靠性。 | 1.5k |
| [Gorilla / BFCL](https://github.com/ShishirPatil/gorilla) | Gorilla 是函数调用模型项目；同一仓库维护 Berkeley Function Calling Leaderboard（BFCL）做过工具调用评测。 | 13.1k |
| [AgentBench](https://github.com/THUDM/AgentBench) | 综合基准，在操作系统、数据库、知识图谱、Web 与游戏等多环境中评估作为 Agent 的 LLM。 | 3.9k |
| [ToolBench](https://github.com/OpenBMB/ToolBench) | 训练、服务与评估工具增强 LLM 的开放平台，包含 API 检索和工具使用数据。 | 5.8k |

## 评测框架与组件指标

用来做可复现运行、数据集和断言的框架。主要作为组件评估器而非端到端 Agent 模拟器的通用 LLM 评测工具也一并标注。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) | 面向 LLM 与 Agent 的评测框架，提供数据集、工具、沙箱、求解器和日志，强调可复现、可检查。 | 3.7k |
| [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) | 基于 Inspect AI 的评测集合，覆盖能力、安全与 Agent 行为。 | 796 |
| [OpenAI Evals](https://github.com/openai/evals) | 评估 LLM 与 LLM 系统的框架，附带开放的基准任务注册表。 | 20.0k |
| [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) | 广泛使用的 few-shot 与标准化 LLM 基准框架；适合检查 Agent 背后基座模型的能力。 | 14.8k |
| [LightEval](https://github.com/huggingface/lighteval) | 跨后端、跨基准的一体化评测工具包，强调模型评测的可复现性。 | 2.6k |
| [HELM](https://github.com/stanford-crfm/helm) | 语言模型整体评估框架，用多指标、可复现的方式评估基础模型。 | 3.0k |
| [DeepEval](https://github.com/confident-ai/deepeval) | Pytest 风格的 LLM 评测框架，支持 Agent、RAG 指标、合成数据和 CI 集成。 | 20.5k |
| [Ragas](https://github.com/vibrantlabsai/ragas) | RAG 管线评测工具包，提供忠实度、答案相关性、上下文质量等无参考指标。 | 16.7k |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | 声明式、CLI 优先的 prompt、Agent 与 RAG 测试，含断言、模型对比和红队探针。 | 28.9k |

## 追踪与生产可观测性

从真实会话里查看 prompt、工具调用、延迟、token 成本和评测分数的遥测平台。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Langfuse](https://github.com/langfuse/langfuse) | 开源 LLM 工程平台，提供追踪、评测、prompt 管理，基于 OpenTelemetry 采集，可自部署或用云。 | 39.1k |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | 开源 AI 可观测性与评测平台，提供 trace 检查、数据集与实验，适用于 RAG 和 Agent。 | 12.8k |
| [Opik](https://github.com/comet-ml/opik) | 开源平台，用于追踪、评估和监控 LLM 应用、RAG 系统及 Agent 工作流。 | 23.7k |
| [OpenLLMetry](https://github.com/traceloop/openllmetry) | 基于 OpenTelemetry 的 GenAI 埋点库，把 trace 发送到你现有的可观测性后端。 | 7.6k |
| [AgentOps](https://github.com/AgentOps-AI/agentops) | Python SDK，面向常见 Agent 框架提供监控、会话回放、成本追踪和基准评估。 | 6.0k |
| [Helicone](https://github.com/Helicone/helicone) | LLM 可观测性与网关层：通过代理或异步日志采集请求、成本、延迟和评测。 | 6.3k |
| [LangWatch](https://github.com/langwatch/langwatch) | 面向平台团队的开源 Agent 可观测性与评测：追踪、测试、路由和治理 Agent 流量。 | 5.1k |
| [Agenta](https://github.com/Agenta-AI/agenta) | 用于构建和运营 LLM Agent 的工作台，包含 prompt 管理、评测与可观测性。 | 5.0k |
| [OpenInference](https://github.com/Arize-ai/openinference) | 面向 LLM、RAG 与 Agent 应用的 OpenTelemetry 埋点规范及 Python/JS 包。 | 1.4k |
| [NeoMundi n8n connector](https://github.com/neomundi-io/n8n-nodes-neomundi) | 比较两次 n8n 任务中对应步骤的观测值；离线回放使用固定输入，不能独立证明供应商实际用量。 | 0 |

## 可运行的 Agent 基线

常被用作研究基线的开源 Agent，可以直接接入上面的基准。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | 面向软件工程任务的 Agent—计算机接口，是 SWE-bench 及相关 issue 修复基准上的常用基线。 | 21.0k |
| [OpenHands](https://github.com/OpenHands/OpenHands) | 开放 AI 开发 Agent 平台，可接入编码与计算机操作评测环境。 | 96.4k |

## 收录原则

- 基准 = 环境 + 评分器 + 运行协议。相信榜单数字前先把三者读清楚。
- 用重复试验的 pass^k 看可靠性，不要只看一次成功。
- 除任务成功率外，同时记录成本、延迟和工具调用次数；多解 5% 却贵 3 倍，是产品取舍而不是纯技术进步。
- 维护一份版本冻结、来自真实失败的回归集。公开基准发现能力缺口，自己的 trace 抓回归。
- 生产环境让模型调用、工具调用和重试共享一个 trace ID，失败才可归因。

## 参与贡献

每个 PR 只加一个项目或基准。给出规范仓库地址，说明它衡量什么能力或解决什么工程问题，并写出一条局限。停止维护的仓库、没有公开任务的封闭榜单和纯推广内容不收录。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
