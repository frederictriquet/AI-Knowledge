---
tool: "Inspect (UK AI Security Institute)"
title: "Inspect (UK AI Security Institute)"
themes: [evaluation, benchmarks]
type: "Library + CLI (Python), with a log viewer and a VS Code extension"
url: https://inspect.aisi.org.uk/
pricing_model: "Open-source (MIT), free"
llm_cost: "BYOK — every model call (tested model, judge, simulated user) goes to your provider key; local inference (Hugging Face, vLLM, SGLang, Ollama) costs only your compute"
objectives: [reliability]
family: "LLMOps — evaluation & observability"
eco_icons: "🔓"
llm_cost_icons: "🔑"
summary: "Python framework (MIT) from the UK AI Security Institute and Meridian Labs to write and run model and agent evals: datasets, solvers, scorers, tool use, sandboxes (Docker, Kubernetes, Modal…), external agents such as Claude Code or Codex CLI, 200+ pre-built benchmarks, log viewer. Free; tokens billed by your provider. Offline evals only, no production tracing. Petri, an alignment-auditing agent built on it, is MIT too"
---

# Inspect (UK AI Security Institute)

**In one sentence** — open-source Python framework for writing, running and reading evaluations of models and agents, from multiple-choice benchmarks to multi-turn agent tasks in a sandbox, with every model call billed to your own provider key.

## Type & integration
- **Install**: `pip install inspect-ai`, plus the SDK of each model provider and its API key in the environment; `inspect eval task.py --model <provider>/<model>`.
- **Building blocks**: a task combines a dataset, a solver (prompting, tool use, an agent) and a scorer (exact match, model-graded, custom). Built-in tools: bash, python, text editor, web search, computer use, custom and MCP tools.
- **Agents**: built-in agents, multi-agent primitives, and external agents (Claude Code, Codex CLI, Gemini CLI) run as the system under test.
- **Sandboxes** for untrusted model code: Docker, Kubernetes, Modal, Proxmox, Vagrant, and others through an extension API.
- **Models**: more than 20 hosted providers, plus local inference with Hugging Face, vLLM, SGLang and Ollama.
- **Reading results**: Inspect View (web log viewer) and a VS Code extension for authoring and debugging; an `inspect-skills` plugin teaches a coding agent to monitor runs and read logs.
- **Catalogue**: over 200 pre-built evaluations of public benchmarks.

## Pricing model
**Open-source, MIT** (GitHub API), free. Maintained by the UK AI Security Institute with Meridian Labs.

## LLM cost
- **🔑 BYOK**: Inspect calls no model of its own; the tested model, any model-graded scorer and any simulated user run on your keys, at your provider's prices.
- Cost scales with samples × epochs × turns × models involved; nothing is published per eval. Levers in the framework: connection limits, provider batch or flex tiers where the provider offers them (OpenAI flex is documented), and local models.

## What it's for
Reproducible offline evals: comparing models or prompts on your own tasks, re-running public benchmarks with one harness, testing agents in a sandbox, and safety or behaviour evaluations where logs must be kept and shared.

## Notes
- **Not production monitoring**: it evaluates fixed datasets; it does not trace live traffic or alert. For that, see [Langfuse](langfuse.md), [Phoenix](phoenix-arize.md), [LangSmith](langsmith.md) or [Braintrust](braintrust.md), which also offer datasets and experiments in a web UI that suits product teams better than Python code.
- **Code first**: tasks are Python; there is no hosted UI to build evals, only to read logs.
- **Grader quality is yours**: model-graded scorers inherit every judge bias; validate them against human labels (see [safety evaluation design](../concepts/safety-evaluation-design.md) and [LLM-as-a-judge](../concepts/llm-as-a-judge.md)).
- **Pre-built benchmarks are public**, so contamination applies; scores from the catalogue do not replace tasks built from your own data.
- **Petri** (`meridianlabs-ai/inspect_petri`, MIT, 1,458 stars on 2026-12-16, version 3.0): an alignment-auditing agent built on Inspect. An auditor model drives multi-turn conversations with the target model from seed instructions (over 170 built in), simulates tools and rolls back when the target pushes back; a judge model scores each transcript on behaviour dimensions. Three models per audit, so three token bills; no cost figure is published. Developed by Meridian Labs and the UK AISI Red Team from work by Anthropic's Alignment team; Anthropic presents it as tooling for multi-turn behavioural testing.
- **Activity**: 3,550 stars, last push 2026-12-16, not archived.

## Source
https://inspect.aisi.org.uk/ (index, Model Providers, Sandboxing, Evals pages, read as Markdown) · https://github.com/UKGovernmentBEIS/inspect_ai (README; GitHub API: MIT, 3,550 stars, last push 2026-12-16) · https://github.com/meridianlabs-ai/inspect_petri (README; GitHub API: MIT, 1,458 stars) · https://meridianlabs-ai.github.io/inspect_petri · Anthropic, "Building strong safety evaluations" (`sources/anthropic-engineering/`). *(verified on 2026-12-16)*
