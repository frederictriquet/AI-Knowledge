---
tool: "Flowise"
title: "Flowise"
themes: [frameworks-tooling]
type: "Visual LLM app/agent builder (low-code) — open-source + Cloud"
url: https://flowiseai.com/
pricing_model: "Open-source (Apache 2.0) + Flowise Cloud (paid) — ⚠️ deprecated (repo archived, end of life 2026-08-31)"
llm_cost: "BYOK"
objectives: [production]
family: "Multi-agent orchestration & enterprise automation"
eco_icons: "🔓🎁"
llm_cost_icons: "🔑"
summary: "**Drag-and-drop open-source (Apache 2.0, ~54k★)** builder for LLM apps/chains/agents. BYOK. ⚠️ **Deprecated: repo archived, end of life 2026-08-31** — no maintenance or security fixes → see Sim, Dify, Langflow"
---

# Flowise

**In one sentence** — open-source **visual drag-and-drop** builder for LLM apps, chains and agents with little or no code. ⚠️ **Archived, end of life 2026-08-31.**

> ⚠️ **Deprecated** — the FlowiseAI/Flowise repo is archived (GitHub API; last push 2026-08-13; README: "Flowise has been archived"). GitHub discussion #6727 "The Future of Flowise" sets a code freeze on 2026-07-29 and end of life on 2026-08-31. The code stays available under Apache 2.0, with no maintenance or security fixes.

## Type & integration
Low-code canvas where you assemble nodes (LLM, retrievers, tools, memory, agents) into executable flows, then exposed as an API/chatbot. Deployable anywhere (Docker, AWS, Azure, GCP, Railway…). ~54k★ on GitHub.

## Pricing model
**Open-source — Apache 2.0**, self-hosting **free**; the archived code stays available under that license. **Flowise Cloud**: managed hosted alternative (paid tiers; prices not detailed at the source; status of the Cloud offering not checked on 2026-12-08).

## LLM cost
**🔑 BYOK**: you connect your own providers (OpenAI, Anthropic, local models…); Flowise does not bill tokens, you pay your providers directly.

## What it's for
Prototyping LLM apps/agents **visually**, without building all the orchestration code. A building block for an AI product (vs a code framework like LangGraph/CrewAI). For a new project, prefer a maintained neighbour: Sim, Dify, Langflow.

## Notes
- ⚠️ **End of life (2026-08-31)**: no maintenance and no security fixes. An existing self-hosted instance keeps running but accumulates unpatched dependencies; plan a migration rather than a new deployment.
- "Clean" Apache 2.0 (no restrictive clause) → forking the archived code is legally frictionless, but the maintenance burden falls on you.
- ⚠️ Low-code = complexity ceiling: beyond prototyping, debugging and versioning visual flows becomes painful; the ~54k★ say nothing about production maturity. For a custom need, a code framework remains more flexible.

## Source
https://github.com/FlowiseAI/Flowise (README, LICENSE = Apache 2.0) · https://github.com/FlowiseAI/Flowise/discussions/6727 ("The Future of Flowise") · https://flowiseai.com/. *(verified on 2026-12-08 — GitHub API: archived status, last push; README; discussion #6727; Cloud pricing not detailed at the source)*
