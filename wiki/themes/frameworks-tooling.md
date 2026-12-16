---
type: index
title: "Theme — Frameworks & tooling"
theme: frameworks-tooling
---

# 🛠️ Frameworks & tooling

> ⚙️ **Generated file** by `tools/build_index.py` — do not edit by hand.

_Frameworks and libraries for building agents._

## Concepts (11)

### 🟡 Tradeoff / intermediate
- **[RAISE](../concepts/raise.md)** — a variant of ReAct enriched with a memory component to retain context across steps.
- **[Swarm behaviors (flocking / swarming)](../concepts/flocking-swarming.md)** — coordinate a crowd of agents through a few bio-inspired local rules, with no central controller.

### 🟢 Overview / introductory
- **[AutoGen & AG2](../concepts/autogen-ag2.md)** — Microsoft's multi-agent framework for asynchronous conversations between agents (an AssistantAgent that "thinks," a UserProxyAgent that executes), extended by a community fork, AG2.
- **[BeeAI](../concepts/beeai.md)** — a framework-agnostic orchestration layer from IBM, built on the ACP protocol, that discovers, runs and shares agents regardless of their frameworks, isolating each agent in its own container.
- **[CrewAI](../concepts/crewai.md)** — a multi-agent framework built on LangChain that organises agents into a "crew" via roles, tasks and processes (sequential or hierarchical with an auto-generated manager).
- **[LangChain](../concepts/langchain.md)** — an open-source orchestration framework that provides modular abstractions (chains, indexes, memory, tools, agents) to build LLM-driven applications, pluggable onto almost any model.
- **[LangFlow](../concepts/langflow.md)** — a low/no-code drag-and-drop GUI to assemble agents, LLMs, and RAG systems by connecting modular components, with flows exportable as JSON.
- **[LangGraph](../concepts/langgraph.md)** — LangChain's orchestration framework that models an agent workflow as a state graph (nodes, edges, cycles) with explicit state management and human-in-the-loop.
- **[LlamaIndex](../concepts/llamaindex.md)** — an agent orchestration framework whose basic unit is the event-driven *workflow*: steps triggered by events and connected by a shared context, with no predefined paths between them.
- **[OpenAI Swarm](../concepts/openai-swarm.md)** — an OpenAI framework where each agent is a specialized unit and control is passed from one agent to another (handoff) over the course of the conversation.
- **[Semantic Kernel](../concepts/semantic-kernel.md)** — Microsoft's agent SDK, with two built-in agent types (chat-completion and assistant) and a Process Framework to orchestrate step-based workflows.

## Tools (42)

- **[Aider](../tools/aider.md)** — _CLI_
- **[Archify](../tools/archify.md)** — _Skill + CLI (Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Devin…)_
- **[AutoGen / AG2](../tools/autogen-ag2.md)** — _Python conversational multi-agent framework (two lineages + a successor)_
- **[BMAD-METHOD](../tools/bmad-method.md)** — _Framework / methodology (AI agents for the IDE)_
- **[Cavekit](../tools/cavekit.md)** — _Plugin (Claude Code) + skills_
- **[cinetic](../tools/cinetic.md)** — _Skill / Plugin (motion design, Remotion) + Node scripts_
- **[Codex CLI](../tools/codex-cli.md)** — _CLI_
- **[Conductor](../tools/conductor.md)** — _Mac desktop app (coding-agent orchestrator)_
- **[Continue](../tools/continue.md)** — _IDE extension (VS Code / JetBrains) + CLI_
- **[CrewAI](../tools/crewai.md)** — _Framework (Python library) + cloud platform_
- **[Crystal](../tools/crystal.md)** — _Desktop application (Electron) — agent orchestrator_
- **[deepagents (Deep Agents)](../tools/deepagents.md)** — _Python library (+ JS/TS) — agent harness_
- **[ECC](../tools/ecc.md)** — _Agent harness system (skills/agents/hooks/rules) — multi-platform, OSS + GitHub App_
- **[Factory (Droid + Workstreams)](../tools/factory-droid.md)** — _Application_
- **[FastMCP](../tools/fastmcp.md)** — _Python library (MCP server/client/apps framework) + CLI; TypeScript counterpart; FastMCP Gateway web service_
- **[Flowise](../tools/flowise.md)** — _Visual LLM app/agent builder (low-code) — open-source + Cloud_
- **[GitHub Spec Kit](../tools/spec-kit.md)** — _CLI toolkit (spec-driven development)_
- **[gstack](../tools/gstack.md)** — _Open-source skill/workflow suite for AI coding agents (Claude Code and compatibles)_
- **[Gumloop](../tools/gumloop.md)** — _No-code AI automation builder (SaaS)_
- **[Kilo Code](../tools/kilo-code.md)** — _IDE extension / CLI_
- **[LangGraph](../tools/langgraph.md)** — _Python + JS/TS library (stateful agent graphs) + deployment platform_
- **[LlamaIndex](../tools/llamaindex.md)** — _Python + TS framework (data/RAG + agents) + managed LlamaCloud/LlamaParse platform_
- **[Mastra](../tools/mastra.md)** — _TypeScript/JS agent framework + Mastra Cloud (deployment)_
- **[Multica](../tools/multica.md)** — _\"Managed agents\" platform (coding-agent orchestration)_
- **[n8n](../tools/n8n.md)** — _Workflow automation platform with AI agent nodes (visual editor + code steps): self-hosted or n8n Cloud_
- **[Neo-AI](../tools/neo-ai.md)** — _CLI — AI assistant for the Linux terminal_
- **[oh-my-pi (omp)](../tools/oh-my-pi.md)** — _CLI / TUI (terminal coding agent)_
- **[OpenAI Agents SDK](../tools/openai-agents-sdk.md)** — _Python + TypeScript SDK (lightweight agents)_
- **[Orca](../tools/orca.md)** — _Desktop app (Mac/Win/Linux) + mobile — Agent Development Environment (ADE)_
- **[Paradev](../tools/paradev.md)** — _Desktop and mobile application (coding-agent orchestrator)_
- **[Pydantic AI](../tools/pydantic-ai.md)** — _Type-safe Python agent framework_
- **[Relay.app](../tools/relay-app.md)** — _AI workflow automation + human-in-the-loop (SaaS)_
- **[Sculptor](../tools/sculptor.md)** — _Desktop app (Mac Apple Silicon, Linux) — agent orchestrator_
- **[Serena](../tools/serena.md)** — _MCP server / coding-agent toolkit_
- **[Sim (Sim Studio)](../tools/sim.md)** — _Visual agent-workflow builder — open-source + Cloud_
- **[Supacode](../tools/supacode.md)** — _Native macOS desktop application (coding-agent orchestrator)_
- **[Superpowers](../tools/superpowers.md)** — _Agentic-skills plugin / framework (cross-platform)_
- **[Task Master (Taskmaster)](../tools/task-master.md)** — _CLI + MCP server (task management for agents)_
- **[Trae](../tools/trae.md)** — _Application (IDE)_
- **[TRIP-workflow](../tools/trip-workflow.md)** — _Skills pack / dev workflow (SKILL.md) for AI coding agents_
- **[Vibe Kanban](../tools/vibe-kanban.md)** — _Kanban platform / coding-agent orchestration (web)_
- **[WhisperX](../tools/whisperx.md)** — _Library + CLI (Python)_
