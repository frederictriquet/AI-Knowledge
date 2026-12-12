---
tool: "Task Master (Taskmaster)"
title: "Task Master (Taskmaster)"
themes: [frameworks-tooling, reasoning-planning]
type: "CLI + MCP server (task management for agents)"
url: https://github.com/eyaltoledano/claude-task-master
pricing_model: "Source-available (MIT with the Commons Clause, not OSI open source) + Hamster team platform (Free $0 / Team $40 per creator per month / Enterprise $200)"
llm_cost: "BYOK (15+ providers) — or hosted via Hamster"
objectives: [code-generation]
family: "Workflow, methodology & spec-driven development"
eco_icons: "🔓🔒🎁🔁"
llm_cost_icons: "🟢🔑"
summary: "Turns a PRD into **structured tasks** (dependencies, priorities); CLI + MCP integrated with Claude Code, Cursor, Windsurf (~25k★). Free source-available core (MIT + Commons Clause: no right to sell the software; BYOK 15+ providers); team platform **Hamster Studio** (Free / Team $40 per creator per month / Enterprise $200; + hosted, key-free mode)"
---

# Task Master (Taskmaster)

**In one sentence** — a tool (CLI + MCP server, by eyaltoledano) that turns a PRD into a **list of structured tasks** (dependencies, priorities, acceptance criteria) to move from "vibe coding" to predictable execution by agents.

## Type & integration
Works as a standalone **CLI** **and** as an **MCP server**: native integration with Claude Code, plus support for Cursor, Windsurf, VS Code via MCP — the agent directly calls the commands (generate/break down/order tasks). ~25k★ on GitHub.

## Pricing model
**Source-available core**: MIT license with the **Commons Clause**, which withholds the right to sell the software → not OSI open source. Free to use for solo dev. Team offering: **Hamster Studio** (a team platform: collaborative briefs, real-time editing, team plans, issue-tracker sync), priced on tryhamster.com/pricing:
- **Free**: $0.
- **Team**: $40 per creator per month ($400/year).
- **Enterprise**: $200 (billing unit not recorded).

## LLM cost
- **🔑 BYOK** (local mode): your own keys, 15+ providers (Anthropic, OpenAI, Gemini, Perplexity, Ollama…).
- **🟢 Hosted** ("connected to Hamster" mode): hosted inference without a key.

## What it's for
Giving the agent a **disciplined task plan** derived from a spec/PRD, and keeping it on track on multi-step projects. A complement to spec-driven methodologies (Spec Kit, BMAD).

## Notes
- Distinguish the free CLI/MCP core (MIT + Commons Clause, source-available) from the Hamster platform (paid team tiers).
- The Commons Clause rules out selling the software itself; check the `LICENSE` before building a commercial offering on it.
- Very popular in the Cursor/Claude Code ecosystem.
- ⚠️ Heavily overlaps Spec Kit / BMAD (planning from a PRD): an overlap to arbitrate rather than stack; unjustified overhead on short tasks.

## Source
https://github.com/eyaltoledano/claude-task-master (`LICENSE`: MIT with the Commons Clause) · https://tryhamster.com/product/taskmaster · https://tryhamster.com/pricing. Other facts checked 2026-06-17. *(verified on 2026-12-08 — LICENSE, tryhamster.com/pricing)*
