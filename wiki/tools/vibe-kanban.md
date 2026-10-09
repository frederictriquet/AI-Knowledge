---
tool: "Vibe Kanban"
title: "Vibe Kanban"
themes: [multi-agent, frameworks-tooling]
type: "Kanban platform / coding-agent orchestration (web)"
url: https://www.vibekanban.com/
pricing_model: "Open-source (Apache-2.0, verified), free — vendor Bloop AI shut down (2026-04-10), paid plans terminated, hosted cloud removed; community-maintained"
llm_cost: "No LLM cost of its own (🟢) — BYO agent; you only pay the underlying AI services (Claude Code, Codex…)"
objectives: [code-generation]
family: "Coding orchestrators & multi-agent systems"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Coding-agent orchestrator (**Apache-2.0**, Rust, ~28k★): kanban issues + workspaces (branch, terminal, dev server) in git worktrees, inline diff review, integrated browser; 10 agents (Claude Code, Codex, Gemini CLI, Copilot, Cursor, OpenCode…). Free, BYO agent. ⚠️ Vendor **Bloop AI shut down (2026-04-10)**: hosted cloud (team kanban, comments, orgs) removed, now local-only & community-maintained, low activity (1 release in 5 months)"
---

# Vibe Kanban

**In one sentence** — a Kanban board that orchestrates AI coding agents: you plan tasks, hand them to agents that work in parallel (each in its own git worktree), then review and merge — the human moves to a planning/review role.

## Type & integration
**Local web app** launched with `npx vibe-kanban` (Rust backend + web UI; repo `BloopAI/vibe-kanban`, ~28k★, ~3k forks), originally built by **Bloop AI Limited**. Workflow: plan **kanban issues**, then open **workspaces** where an agent gets a branch (its own **git worktree**), a terminal and a dev server; review diffs with **inline comments** sent back to the agent; preview the app in an **integrated browser** (devtools, inspect mode, device emulation); open PRs and merge. Supported agents (docs): **Claude Code, Codex, GitHub Copilot, Gemini CLI, Amp, Cursor Agent CLI, OpenCode, Factory Droid, Claude Code Router, Qwen Code**. Vendor-reported traction (site, not independently verified): ~100,000 PRs created.

## Pricing model
**Open-source, Apache-2.0 license** (verified via the GitHub API — a true OSI license, unlike [Multica](multica.md) under a *modified* Apache). **Free**. ⚠️ **Status**: **Bloop AI, the company behind it, shut down on 2026-04-10** ("Goodbye bloop" announcement): subscriptions terminated and refunded, **remote services (kanban issues, comments, projects, organisations) removed after 30 days** → **fully local architecture**; local workspaces keep working. The project continues as **open-source, community-maintained**. The /pricing page still lists Free / Pro $30/user/month / Enterprise — a leftover, not a purchasable offer per the announcement. Docs still describe the Cloud section (organisations, team kanban) and a Docker Compose self-hosting guide without saying what remains supported post-shutdown.

## LLM cost
**No LLM cost of its own** 🟢 — Vibe Kanban is an orchestrator: you **plug in your own agent** (Claude Code, Codex…) and **pay only the underlying AI services** you use. Vibe Kanban itself is free and adds no model cost (AI-generated PR descriptions also go through your agent). Like the other 1b orchestrators, the LLM cost = that of your agents/subscriptions.

## What it's for
Reorganizing the dev cycle around parallel agents: planning tasks, launching several agents simultaneously in isolation, tracking/reviewing/merging from a single board. For developers who want to supervise a "team" of agents rather than drive a single agent at a time.

## Notes
- **Family 1b (coding orchestrators & multi-agent systems)**: very close to [Multica](multica.md) (board + teammate-agents), [Orca](orca.md), [Conductor](conductor.md), [Superset (superset-sh)](superset.md) — parallel execution in git worktrees. Vibe Kanban stands out for its **true Apache-2.0 license** (vs the open-core/source-available of Multica/Superset/Supacode) and its **integrated browser** for testing.
- ⚠️ **Post-shutdown maintenance is thin**: 10 commits from 2026-05-01 to 2026-10-09 (top contributors include former core-team members), one release in five months (v0.1.44 on 2026-04-24 → v0.1.45 on 2026-09-19), 544 open issues; the announced "roadmap for the community edition" was not found. Not dead, but not a base to build a team process on.
- ❓ **Team/collaborative features**: the shared kanban, comments and organisations were remote services and are gone from the hosted offer; whether the self-hosted Docker deployment still provides them is not documented → treat Vibe Kanban as a **single-developer local tool** until verified. For a maintained team board, see [Multica](multica.md) (source-available, not OSI).
- The "coding-agent orchestrators" sub-cluster is very crowded (Superset, Conductor, Supacode, Orca, Multica, Vibe Kanban) — a market in strong ferment and consolidation.

## Source
- Site: https://www.vibekanban.com/ (+ /pricing, /docs) · repo: https://github.com/BloopAI/vibe-kanban (Apache-2.0, ~28k★, not archived, last push 2026-09-19, verified via GitHub API) · npm `vibe-kanban` (latest 0.1.45, 2026-09-19)
- Shutdown announcement: https://www.vibekanban.com/blog/shutdown ("Goodbye bloop", 2026-04-10)

*(verified on 2026-10-09 — official site + pricing + docs + shutdown announcement + GitHub API [Apache-2.0] + README + npm registry)*
