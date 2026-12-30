# Awesome Agent Evals

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-evals/actions/workflows/validate.yml/badge.svg)

> Benchmarks, evaluation frameworks and observability tools for LLM agents that have to work outside a demo.

Agent evaluation is three separate problems: a benchmark defines what to measure, a harness makes runs repeatable, and telemetry shows what happened in production. This list keeps those layers separate so you can assemble a stack instead of adopting a religion.

Every entry is a public project or open benchmark. Star counts are a popularity snapshot from 2026-12-26, not an endorsement. Prefer benchmarks whose environments you can actually run and whose grading code you can inspect.

**Snapshot 2026-12-26** · **42 entries** · **6 sections** · **41 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| Run a repeatable eval suite for an LLM feature or agent | [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) |
| Evaluate RAG answers for faithfulness and context relevance | [Ragas](https://github.com/vibrantlabsai/ragas) |
| Put prompt and agent assertions into CI | [Promptfoo](https://github.com/promptfoo/promptfoo) |
| Test a coding agent on real repository issues | [SWE-bench](https://github.com/SWE-bench/SWE-bench) |
| Test command-line task completion end to end | [Terminal-Bench](https://github.com/harbor-framework/terminal-bench) |
| Measure function-calling accuracy | [Gorilla / BFCL](https://github.com/ShishirPatil/gorilla) |
| Test agents that operate a desktop, browser or phone | [OSWorld](https://github.com/xlang-ai/OSWorld) |
| Trace and evaluate production LLM/agent calls | [Langfuse](https://github.com/langfuse/langfuse) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Software engineering, terminal and ML tasks](#software-engineering-terminal-and-ml-tasks)
- [Computer use, web agents and knowledge work](#computer-use-web-agents-and-knowledge-work)
- [Tool use, API calling and multi-turn interaction](#tool-use-api-calling-and-multi-turn-interaction)
- [Evaluation frameworks and component metrics](#evaluation-frameworks-and-component-metrics)
- [Tracing and production observability](#tracing-and-production-observability)
- [Runnable agent baselines](#runnable-agent-baselines)
- [Curation notes](#curation-notes)

## Software engineering, terminal and ML tasks

Long-horizon tasks where the agent edits an environment and the grader checks the resulting repository, command history or model artifact.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench) | Real GitHub issues paired with repository snapshots; the agent submits a patch and resolved instances are graded by tests. | 6.4k |
| [Multi-SWE-bench](https://github.com/multi-swe-bench/multi-swe-bench) | Multilingual issue-resolution benchmark extending the SWE-bench setup beyond Python. | 368 |
| [Terminal-Bench](https://github.com/harbor-framework/terminal-bench) | Containerized command-line tasks for measuring end-to-end terminal agent performance, with task environments and a runner. | 1.3k |
| [MLE-bench](https://github.com/openai/mle-bench) | Machine-learning engineering benchmark built from Kaggle competitions, with time and compute constraints. | 1.8k |
| [ASTA-Bench](https://github.com/allenai/asta-bench) | Benchmark suite for AI agents performing data-driven scientific research tasks. | 148 |
| [SWE-smith](https://github.com/SWE-bench/SWE-smith) | Generates large quantities of synthetic software-engineering tasks and breakages for training or stress-testing SWE agents. | 855 |

## Computer use, web agents and knowledge work

Interactive environments with observations, actions and goal checks. Look at reset cost and grader determinism before adopting one for CI.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [OSWorld](https://github.com/xlang-ai/OSWorld) | Open-ended computer tasks executed in real operating-system environments through screen, keyboard and mouse actions. | 3.3k |
| [WebArena](https://github.com/web-arena-x/webarena) | Self-hostable websites and realistic browser tasks with functional correctness tests rather than surface-form matching. | 1.7k |
| [VisualWebArena](https://github.com/web-arena-x/visualwebarena) | Visual web-agent benchmark where screenshots and visual grounding matter for completing tasks. | 488 |
| [AndroidWorld](https://github.com/google-research/android_world) | Dynamic Android tasks on emulators for autonomous agents, with programmatic reward checks. | 1.1k |
| [WindowsAgentArena](https://github.com/microsoft/WindowsAgentArena) | Scalable Windows OS platform for multimodal agent evaluation on real applications. | 932 |
| [WorkArena](https://github.com/ServiceNow/WorkArena) | Browser-agent benchmark built on ServiceNow; tasks mirror common enterprise knowledge work. | 285 |
| [TheAgentCompany](https://github.com/TheAgentCompany/TheAgentCompany) | Simulated software company with long-horizon tasks, coworkers, tools and codebases for autonomous agents. | 841 |
| [AssistantBench](https://github.com/oriyor/assistantbench) | Web agents on realistic, time-consuming assistant tasks that require searching, browsing and aggregating information. | 72 |
| [GAIA](https://huggingface.co/datasets/gaia-benchmark/GAIA) | General assistant benchmark of real-world questions that require reasoning, browsing and tool use; distributed as a Hugging Face dataset. | — |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) | Gym-style environment that standardizes browser-agent tasks, observations and actions across multiple web benchmarks. | 1.5k |

## Tool use, API calling and multi-turn interaction

Benchmarks that stress tool selection, argument accuracy, user simulation and reliability across repeated trials.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Tau2-Bench](https://github.com/sierra-research/tau2-bench) | Successor to τ-bench for tool-agent-user interaction in real-world domains, including dual-control settings where the agent and simulated user can both act. | 2.7k |
| [Tau-Bench](https://github.com/sierra-research/tau-bench) | Original tool-agent-user benchmark with simulated users and pass^k reliability across repeated trials. | 1.5k |
| [Gorilla / BFCL](https://github.com/ShishirPatil/gorilla) | Gorilla is an API-calling model project; the same repository hosts the Berkeley Function Calling Leaderboard (BFCL) for function-calling evaluation. | 13.1k |
| [AgentBench](https://github.com/THUDM/AgentBench) | Comprehensive benchmark evaluating LLMs as agents across operating systems, databases, knowledge graphs, web and games. | 3.9k |
| [ToolBench](https://github.com/OpenBMB/ToolBench) | Open platform for training, serving and evaluating tool-augmented LLMs, with API retrieval and tool-use data. | 5.8k |

## Evaluation frameworks and component metrics

Harnesses for reproducible runs, datasets and assertions. General LLM evaluators are marked where they are primarily components rather than end-to-end agent simulators.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) | Framework for LLM and agent evaluations with datasets, tools, sandboxes, solvers and logs designed for reproducible, inspectable runs. | 3.7k |
| [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) | Community collection of implemented evaluations for Inspect AI across capability, safety and agentic behaviour. | 796 |
| [OpenAI Evals](https://github.com/openai/evals) | Framework for evaluating LLMs and LLM systems plus an open registry of benchmark tasks. | 20.0k |
| [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) | Widely used harness for few-shot and standardized LLM benchmarks; useful for base-model capability checks behind an agent. | 14.8k |
| [LightEval](https://github.com/huggingface/lighteval) | All-in-one evaluation toolkit across backends and benchmarks, with emphasis on reproducible model evaluation. | 2.6k |
| [HELM](https://github.com/stanford-crfm/helm) | Holistic Evaluation of Language Models: open framework for multi-metric, reproducible evaluation of foundation models. | 3.0k |
| [DeepEval](https://github.com/confident-ai/deepeval) | Pytest-style LLM evaluation framework with agents, RAG metrics, synthetic data and CI integration. | 20.5k |
| [Ragas](https://github.com/vibrantlabsai/ragas) | Evaluation toolkit for RAG pipelines with reference-free metrics for faithfulness, answer relevance and context quality. | 16.7k |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Declarative, CLI-first testing for prompts, agents and RAG, including assertions, model comparisons and red-team probes. | 28.9k |

## Tracing and production observability

Telemetry platforms for inspecting prompts, tool calls, latency, token cost and evaluation scores from real sessions.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Langfuse](https://github.com/langfuse/langfuse) | Open-source LLM engineering platform with tracing, evals, prompt management and an OpenTelemetry-based ingest path; self-host or cloud. | 39.1k |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | Open-source AI observability and evaluation with trace inspection, datasets and experiments for RAG and agents. | 12.8k |
| [Opik](https://github.com/comet-ml/opik) | Open-source platform to trace, evaluate and monitor LLM applications, RAG systems and agentic workflows. | 23.7k |
| [OpenLLMetry](https://github.com/traceloop/openllmetry) | OpenTelemetry-based instrumentation for GenAI applications; sends traces to your existing observability backend. | 7.6k |
| [AgentOps](https://github.com/AgentOps-AI/agentops) | Python SDK for agent monitoring, session replay, cost tracking and benchmarking across common agent frameworks. | 6.0k |
| [Helicone](https://github.com/Helicone/helicone) | LLM observability and gateway layer: one-line proxy or async logging for requests, cost, latency and evaluations. | 6.3k |
| [LangWatch](https://github.com/langwatch/langwatch) | Open-source agent observability and evaluation for platform teams: trace, test, route and govern agent traffic. | 5.1k |
| [Agenta](https://github.com/Agenta-AI/agenta) | Workspace for building and operating LLM agents with prompt management, evaluation and observability. | 5.0k |
| [OpenInference](https://github.com/Arize-ai/openinference) | OpenTelemetry instrumentation specs and Python/JS packages for tracing LLM, RAG and agent applications. | 1.4k |
| [NeoMundi n8n connector](https://github.com/neomundi-io/n8n-nodes-neomundi) | Compare reported signals at matching steps across n8n missions; offline replay uses fixed inputs and does not attest the provider usage. | 0 |

## Runnable agent baselines

Open agents that are widely used as research baselines and can be pointed at the benchmarks above.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Agent-computer interface for software engineering tasks; a widely used baseline on SWE-bench and related issue-resolution suites. | 21.0k |
| [OpenHands](https://github.com/OpenHands/OpenHands) | Open AI-driven development agent platform that can be run against coding and computer-use evaluation environments. | 96.4k |

## Curation notes

- A benchmark is an environment plus a grader plus a protocol. Read all three before trusting a leaderboard number.
- Measure pass^k reliability on repeated trials, not only one successful run.
- Track cost, latency and tool-call count alongside task success; an agent that solves 5% more tasks at 3× cost is a product decision.
- Keep a frozen, versioned regression set drawn from real failures. Public benchmarks find capability gaps; your own traces find regressions.
- For production, propagate one trace ID through model calls, tool calls and retries so failures are attributable.

## Contributing

One project or benchmark per PR. Link the canonical repository, state the capability it measures or the job it does, and name one limitation. Dead repositories, closed leaderboards without public tasks and pure SEO submissions are out of scope.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
