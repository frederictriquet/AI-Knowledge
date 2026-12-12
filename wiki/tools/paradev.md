---
tool: "Paradev"
title: "Paradev"
themes: [multi-agent, frameworks-tooling]
type: "Desktop and mobile application (coding-agent orchestrator)"
url: https://github.com/ParadevAI/Paradev
pricing_model: "Open-source (MIT) + freemium — Free $0 (1 user, local workspaces); Pro $20/user/month ($16 billed yearly); Team $60/user/month ($54 yearly, cloud workspaces 150 h/seat/month); Ultra $200/user/month (500 h/seat/month); Enterprise custom"
llm_cost: "No LLM cost of its own (🟢) — drives your existing agents (Claude Code, Codex…) that carry their own auth; no model usage listed in any tier (cloud-workspace hours are compute time); agent auth inside cloud workspaces ❓"
objectives: [code-generation]
family: "Coding orchestrators & multi-agent systems"
eco_icons: "🔓🎁🔁"
llm_cost_icons: "🟢"
summary: "Workspace app (macOS, Linux desktop; iOS, Android) that runs several CLI coding agents (Claude Code, Codex…) in parallel, each task in its own git worktree, branch and terminal, on your laptop, in the cloud or on a remote machine. **MIT**, freemium: Free tier: 1 user, local workspaces; Pro/Team/Ultra ($20–$200/user/month) add remote access, automations, cloud workspaces. **BYO agent** (no LLM key of its own)"
---

# Paradev

**In one sentence** — a desktop and mobile app that launches and drives several CLI coding agents (Claude Code, Codex, Cursor…) in parallel, each task isolated in its own git worktree, branch and terminal. README tagline: "The open-source workspace for Claude Code, Codex, and any coding agent."

The URL github.com/superset-sh/superset redirects to ParadevAI/Paradev (GitHub API).

## Type & integration
**Electron desktop application** (TypeScript 95%, React, TailwindCSS, Bun runtime, Turborepo), with downloads for **macOS, Linux, iOS and Android** (README). Works as an **orchestrator / agent manager**, not as an agent or an MCP server. **Agent-agnostic**: compatible with any coding agent that runs in a terminal (Claude Code, OpenCode, Cursor, Codex…).

Key features:
- **Parallel execution**: 10+ agents simultaneously on the machine.
- **Git worktree isolation**: every task gets its own worktree, branch and terminal (README).
- **Where agents run**: on your laptop, in the cloud, or on a remote machine — README: "Closing your laptop doesn't kill your agents". The pricing page lists remote access from the Pro tier and cloud workspaces from the Team tier.
- **Agent monitoring**, integrated **diff viewer**, **workspace presets**, open-in-editor.

## Pricing model
**Open-source, MIT** (GitHub API; LICENSE.md, copyright "Superset Inc."), not archived, last push 2026-12-08. ~17.3k★ (GitHub API: 17,288 on 2026-12-08) — a popularity signal, not a quality measure. Team based in San Francisco.

The hosted product is **freemium with per-seat subscriptions** (paradev.com/pricing, 2026-12-08):
- **Free** — $0: 1 user, local workspaces, desktop app, CLI.
- **Pro** — $20/user/month, or $16 billed yearly: up to 5 members, remote access, automations, Linear and Slack integrations, mobile.
- **Team** — $60/user/month, or $54 billed yearly: unlimited members, cloud workspaces 150 hours per seat per month.
- **Ultra** — $200/user/month, billed monthly: cloud workspaces 500 hours per seat per month.
- **Enterprise** — custom price, annual billing only.

Consequence for a reader choosing today: solo local use is free; anything multi-user, remote, mobile or cloud-hosted is paid per seat, and cloud workspaces are capped in hours.

## LLM cost
**No LLM cost of its own** 🟢 — Paradev **uses no LLM** itself: it **drives your existing agents** (Claude Code, Codex, Cursor…), which carry **their own authentication** (Claude subscription/login or key). The README (checked 2026-06-16) states "**No … third-party credentials needed**" at setup, and "**You choose which agents, providers, and integrations to connect**". So **no LLM key to give Paradev** — same logic as [Orca](orca.md), [Conductor](conductor.md), [Supacode](supacode.md); the LLM cost is that of the underlying agents.

The pricing page lists **no model/LLM usage in any tier**: the cloud-workspace hours of Team and Ultra are **compute time**, not tokens. How agents running in cloud workspaces authenticate (your subscription vs API keys) is not documented on the pricing page ❓ — check before relying on a Claude subscription in the cloud.

⚠️ Mind the cost in parallel mode: running 10+ agents simultaneously **multiplies** the token consumption of the underlying agents.

## What it's for
Coordinating the work of several autonomous agents: parallelizing tasks, avoiding context-switching cost, reviewing/merging the results. Relevant as tools move from chat to autonomous **CLI workers** run as a fleet.

## Notes
- "Coding agents & IDEs" family, but at a **meta** level: it doesn't code, it runs those who code (e.g. [Kilo Code](kilo-code.md) and other CLI agents).
- To distinguish from [MindFlight Orchestrator (MFO)](mindflight-orchestrator.md): MFO orchestrates agents for **enterprise business processes**; Paradev orchestrates **coding agents** for developers.
- Alternatives: [Orca](orca.md) (MIT, cross-platform), [Conductor](conductor.md) (Mac only, proprietary), [Supacode](supacode.md) (native macOS, FSL, paid license).
- To dig into: how agents authenticate inside cloud workspaces, cost management under massively parallel execution.

## Source
- Repo: https://github.com/ParadevAI/Paradev · Site: https://paradev.com · Docs: https://docs.paradev.com · Pricing: https://paradev.com/pricing

*(verified on 2026-12-08 — GitHub API (license, archived, redirect), LICENSE.md, README, paradev.com/pricing)*
