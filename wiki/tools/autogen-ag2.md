---
tool: "AutoGen / AG2"
title: "AutoGen / AG2"
themes: [multi-agent, frameworks-tooling]
type: "Python conversational multi-agent framework (two lineages + a successor)"
url: https://microsoft.github.io/autogen/
pricing_model: "Open-source (AutoGen MIT, AG2 Apache 2.0)"
llm_cost: "🔑 BYOK — orchestrates, does not bill tokens"
objectives: [production]
family: "General-purpose multi-agent frameworks (for developers)"
eco_icons: "🔓"
llm_cost_icons: "🔑"
summary: "**Conversational** agents (GroupChat). ⚠️ **3 lineages**: AutoGen (Microsoft, MIT, ⚠️ **repo archived**) → successor **Microsoft Agent Framework** (microsoft/agent-framework, MIT); **AG2** (community fork, Apache 2.0, active). Choose based on your ecosystem. Concept: [📄 note](../concepts/autogen-ag2.md)"
---

# AutoGen / AG2

**In one sentence** — Python framework for **conversational** agents (LLM agents that talk to each other and to the human via GroupChat) — but the project has **split into three lineages** that must be untangled before choosing.

> 📄 Detailed concept: [AutoGen/AG2 concept note](../concepts/autogen-ag2.md). Here: the state of the project, licenses and cost (product angle).

## ⚠️ Three lineages not to confuse
- **AutoGen (Microsoft)** — ⚠️ **repo archived** (GitHub API, 2026-12-08); README: "Project archived and no longer maintained", pointing to **microsoft/agent-framework** (MIT). Last release python-v0.7.5, Sept 2025 (checked 2026-06-16). PyPI: `autogen-agentchat`/`-core`/`-ext` + `pyautogen`.
- **Microsoft Agent Framework (MAF)** — Microsoft's **official successor** (github.com/microsoft/agent-framework, MIT; merging Semantic Kernel + AutoGen), **GA on April 3, 2026** (.NET + Python, long-term support; checked 2026-06-16). This is Microsoft's "production" path.
- **AG2** — the **community fork** by the original creators (Chi Wang, Qingyun Wu), **active**: ag2ai/ag2 not archived, last push 2026-12-08 (GitHub API); v0.13.4, June 2026, "toward v1.0" (checked 2026-06-16). PyPI: `ag2` (and the `autogen` alias).

## Pricing model
Everything is open-source: **AutoGen (Microsoft) = MIT** (code); **AG2 = Apache 2.0** (keeps AutoGen's MIT history). No self-service commercial offering; AG2 announces a hosted **AgentOS** platform on a **waitlist** (price/GA not published).

## LLM cost
**🔑 BYOK** for both: neither bundles nor bills LLM usage. Config via env variables / `OAI_CONFIG_LIST` (OpenAI, Azure, Anthropic, Gemini, Mistral, Groq… + local models Ollama/LM Studio/LiteLLM).

## What it's for
Inherited patterns: conversational agents (`ConversableAgent`/`AssistantAgent`), `UserProxyAgent` (human-in-the-loop), and especially **GroupChat** (multiple agents, a manager picks who speaks). The **AutoGen v0.4** rewrite (Jan 2025) introduced an **event-driven/async** architecture in 3 layers (`autogen-core` actor runtime + OTel tracing, `autogen-agentchat` high-level, `autogen-ext`), RoundRobin/Selector/Magentic-One teams, and **AutoGen Studio** (low-code, prototyping only).

## Notes
- **The real risk = fragmentation**: microsoft/autogen is archived (no maintenance, no security fixes) → for a new Microsoft-ecosystem project, aim for **MAF**; to stay close to the original community spirit, **AG2** (active). The PyPI name confusion (`autogen` = AG2, `pyautogen` = Microsoft) is a trap.
- GitHub stars: microsoft/autogen ~59k (the historical base stayed there), ag2ai/ag2 ~4–5k (few stars followed the fork).
- Vs [LangGraph](langgraph.md) (graph/state) and [CrewAI](crewai.md) (roles): the distinctive axis = **conversational orchestration**.

## Source
github.com/microsoft/autogen (LICENSE-CODE MIT; README archival notice) · github.com/microsoft/agent-framework (MIT) · github.com/ag2ai/ag2 (LICENSE Apache 2.0) · devblogs.microsoft.com (Microsoft Agent Framework 1.0 GA, 2026-04-03; checked 2026-06-16). *(verified on 2026-12-08 — GitHub API: microsoft/autogen archived, ag2ai/ag2 not archived + last push + license; microsoft/autogen README; AG2 AgentOS price not published as of 2026-06-16)*
