---
tool: "Crystal"
title: "Crystal"
themes: [multi-agent, frameworks-tooling]
type: "Desktop application (Electron) — agent orchestrator"
url: https://github.com/stravu/crystal
pricing_model: "Open-source (MIT) — ⚠️ deprecated, successor Nimbalyst"
llm_cost: "Built-in (BYO agent: your Claude Code / Codex)"
objectives: [code-generation]
family: "Coding orchestrators & multi-agent systems"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Electron app (Stravu, **MIT**) running several **Claude Code / Codex sessions in parallel** in isolated git worktrees; test/compare/merge. BYO agent. ⚠️ **Deprecated (Feb. 2026)** → successor **Nimbalyst**"
---

# Crystal

**In one sentence** — Desktop app (Electron, Stravu) to launch and compare **several Claude Code / Codex sessions in parallel** in isolated git worktrees, then merge the best approach.

## Type & integration
Local desktop application: you create several agent sessions on distinct git worktrees, have them work in parallel on variants, inspect/test, and merge. ⚠️ **Deprecated (Feb. 2026)**: replaced by **Nimbalyst** (active successor — adds session kanban, visual markdown/mockup/diagram editors, iOS app). Crystal remains usable but is no longer maintained.

## Pricing model
**Open-source MIT**, free. Crystal adds no cost of its own; you use your existing Claude Code or Codex subscriptions/keys.

## LLM cost
**🟢 BYO agent**: Crystal drives agents you supply (Claude Code, Codex) with their own auth → no LLM key nor billing of its own.

## What it's for
Parallelize the work of a coding agent (testing several approaches at once rather than sequentially) without managing worktrees by hand. Same family as Conductor, Orca, Vibe Kanban.

## Notes
- ⚠️ Prefer **Nimbalyst** for long-term use (Crystal is no longer updated).
- Maintained competitors: Conductor, Orca, Supacode; [Vibe Kanban](vibe-kanban.md) is community-maintained with low activity since its vendor shut down (2026-04).

## Source
https://github.com/stravu/crystal · https://nimbalyst.com/crystal/ (succession announcement). *(verified on 2026-12-08 — GitHub API: license, archived status, redirect)*
