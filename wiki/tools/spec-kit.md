---
tool: "GitHub Spec Kit"
title: "GitHub Spec Kit"
themes: [frameworks-tooling, prompting]
type: "CLI toolkit (spec-driven development)"
url: https://github.com/github/spec-kit
pricing_model: "Open-source (MIT)"
llm_cost: "Built-in (runs inside your existing agent)"
objectives: [code-generation]
family: "Workflow, methodology & spec-driven development"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "**Official GitHub** toolkit (MIT) for spec-driven dev: the `Specify` CLI + `/speckit.*` commands (constitution→spec→plan→tasks→implement) on top of your agent (Claude Code, Copilot, Cursor, Gemini, Codex, 24+). No LLM of its own"
---

# GitHub Spec Kit

**In one sentence** — an open-source **spec-driven development** toolkit (GitHub): a `Specify` CLI and slash commands, run by your coding agent, that turn a written spec into a plan, tasks and code; GitHub presents the spec as a living artifact, while in practice each spec lives on its own branch and drives one change (spec-first, not spec-as-source).

## Type & integration
A **Specify** CLI (installed via `uv`/`pipx`, requires Python 3.11+ and Git) that lays down a sequential slash-command workflow: `/speckit.constitution` → `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`. **Provides no LLM**: it is a methodology layer executed by an existing agent — Claude Code, GitHub Copilot, Cursor, Gemini CLI, Codex and 24+ others.

## Pricing model
**Open-source MIT**, free.

## LLM cost
**🟢 Built-in**: it runs inside your agent (Claude Code, etc.) → no key or LLM cost of its own; consumption is that of the agent you already use.

## What it's for
Structuring AI-assisted dev around written specs (constitution → spec → plan → tasks → implementation) rather than ad-hoc prompting. Same family as BMAD-METHOD, GSD, Superpowers.

## Notes
- **Official GitHub** project → good longevity a priori.
- Direct competitor to Kiro's (AWS) spec-driven methodology and to OpenSpec.
- ⚠️ **Spec-first in practice.** A hands-on review ([Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl — Birgitta Böckeler](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), tool tried in September 2025) finds one branch per spec, so a spec is tied to a change request rather than maintained with the feature; it also reports repetitive markdown that is costly to review and an agent ignoring the research notes and duplicating existing classes. See [spec-driven development levels](../concepts/spec-driven-development-levels.md).
- ⚠️ A methodology layer, not a magic gain: on simple tasks the spec→plan→tasks ceremony adds friction and tokens; mostly relevant on durable multi-step projects. Being "official GitHub" guarantees neither traction nor maintenance.

## Source
https://github.com/github/spec-kit (LICENSE = MIT). *(verified on 2026-12-08 — GitHub API: license, archived status, redirect)*
