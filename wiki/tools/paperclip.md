---
tool: "Paperclip"
title: "Paperclip"
themes: [multi-agent, governance-alignment-ops]
type: "Open-source AI-agent orchestration and governance platform (\"zero-human companies\")"
url: https://github.com/paperclipai/paperclip
pricing_model: "Open-source (MIT), self-hosted, free — no account or paid tier; a hosted version is on a waitlist (no public pricing). Vendor: Paperclip Labs, Inc."
llm_cost: "No resold LLM (🟢🔑) — \"Bring Your Own Agent\": drives your existing agents (Claude Code, Codex, Cursor…) on their own auth/subscription, or model-provider connectors store a Claude/OpenAI subscription or an Anthropic/OpenAI/OpenRouter API key (per-token) for agent runs. Company/agent/project budgets on reported spend"
objectives: [production]
family: "Multi-agent orchestration & enterprise automation"
eco_icons: "🔓"
llm_cost_icons: "🟢🔑"
summary: "Open-source platform (MIT, ~99k★) modeling a team of AI agents as a company — org chart, goals, budgets, approval gates, heartbeats — under human control. **BYO Agent** (Claude Code, Codex, Cursor, Gemini CLI, OpenClaw…) on their own subscription, or API keys stored in model-provider connectors (Anthropic/OpenAI/OpenRouter); 40+ app connectors (GitHub, Gmail, Slack, Jira, Notion…). Self-hosted; hosted version on waitlist. ⚠️ Very young (created 2026-03), ~6k open issues"
---

# Paperclip

**In one sentence** — Open-source platform that models a team of AI agents as a company (org chart, roles, budgets, approval governance) to run "zero-human companies" under human control.

## Type & integration
Self-hosted multi-agent orchestration platform (Node.js server + React UI, TypeScript; Node.js ≥ 24.11; one process with embedded Postgres + local file storage locally, your own Postgres in production). Install: `npx paperclipai@latest onboard --yes`. "Agent-agnostic": it does not provide the model, it coordinates external agents (vendor list: OpenClaw, Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Pi, Hermes, Grok Build, Kimi Code) around a shared org chart, goals, tasks/threads and heartbeats (scheduled or event-driven wake-ups). Multi-organization (one deployment, isolated organizations). **Connectors**: model providers (Anthropic, OpenAI, OpenRouter) plus 40+ app connectors (GitHub, Gmail/Google Workspace, Slack, Jira, Linear, Notion, PagerDuty, Cloudflare, Netlify…) and your own MCP servers; credentials can be personal or company-shared, each run bound to a responsible user. Also: versioned shared skills, routines, installable "ready-made teams".

## Pricing model
Open-source project under MIT license (LICENSE file + GitHub API), free and self-hosted. No Paperclip account required for the self-hosted version. The vendor is now **Paperclip Labs, Inc.**; the homepage offers to **"join the waitlist"** (hosted version) or install the local one — **no pricing page** (/pricing 404s), so the business model of the hosted offer is unknown. Official site: https://paperclip.ing — canonical repo: https://github.com/paperclipai/paperclip.

## LLM cost
**No resold LLM** 🟢🔑 — Paperclip neither resells nor embeds a model. Two ways to pay for the model:
- 🟢 **Bring Your Own Agent** (README): it drives your existing agents (Claude Code, Codex, Cursor, OpenClaw…) on **their own auth/subscription** — same logic as [Superset (superset-sh)](superset.md) / [Multica](multica.md). The Anthropic and OpenAI connectors can also hold a **Claude / OpenAI subscription** sign-in.
- 🔑 **Model-provider connectors** store an **Anthropic, OpenAI or OpenRouter API key** (per-token) that agent runs on the Claude, Codex or OpenCode runtime use; a key can be **company-shared** across users.

Cost control: **company, agent and project budgets** with threshold alerts and pause at the limit. ⚠️ Budgets apply to **reported spend** (vendor wording) — they are only as accurate as what each agent runtime reports, not a metered hard cap at the provider. Multi-agent "companies" with heartbeats and delegation chains can burn tokens continuously; set provider-side limits too. *(LLM cost 🟢🔑 verified on 2026-10-09.)*

## What it's for
Run near-autonomous AI-agent companies while keeping the human as the "board of directors". Product core: org charts and hierarchical roles, alignment on goals, work tracking via tickets (atomic checkout to avoid duplicates), recurring heartbeats, and above all a governance layer — hard budget caps, approval gates (an agent cannot "hire" another or execute a strategy without validation), agent lifecycle (pause/resume/stop) and an append-only audit log.

## Notes
- Very homonymous name: not to be confused with the "Paperclip" clipboard manager, the `paperclip` Rails ActiveStorage gem, etc. The intended identity here is indeed the AI-agent platform for business operations (verified).
- On stars: the Liza comparison cites "~14k★ … 14k stars in days" (snapshot at launch). The canonical repo `paperclipai/paperclip` (created 2026-03-02) shows ≈99k★ / ≈16.7k forks (2026-10-09) — stars measure attention, not production adoption; the homepage testimonials are hand-picked social posts. ⚠️ **≈6.3k open issues** and near-weekly date-versioned releases (v2026.1005.0 on 2026-10-06): fast-moving, expect churn. A repo `agencyenterprise/paperclip-ai` also exists (≈17★, MIT, last push 2026-04-27, same homepage) — probably the publisher's origin/mirror (Agency Enterprise / Ry Walker).
- **Positioning drift**: the GitHub description and homepage now pitch "the app people use to manage AI agents for work" ("a team of agents for every person"); the "zero-human companies" framing survives in the docs (example goal: "$1M MRR"). The governance layer (approvals, budgets, audit) is the substantive part; the autonomy narrative is marketing.
- **Security exposure**: company-shared model keys plus 40+ (many write-capable) app connectors (mail drafts, Jira/Linear updates, Cloudflare resource changes, deployments) make a self-hosted Paperclip a high-value credential store — scope connector access per agent and keep approval gates on.
- "Narrative" positioning competing with [Liza](liza.md): Paperclip = "zero-human companies" (business operations) vs Liza = "zero-trust agent sessions" (software engineering). Direct functional overlap is low but head-on on the narrative. See also [MindFlight Orchestrator (MFO)](mindflight-orchestrator.md) on the enterprise-automation side.

## Source
- https://github.com/paperclipai/paperclip (GitHub API: MIT, not archived; LICENSE file; README) *(verified on 2026-10-09)*
- https://paperclip.ing/ + https://paperclip.ing/llms.txt + connector pages (Anthropic, OpenRouter) · /pricing 404 *(verified on 2026-10-09)*
- https://github.com/agencyenterprise/paperclip-ai *(verified on 2026-10-09)*
- Liza comparison — specs/architecture/competition-survey/mas-survey.md *(verified on 2026-06-15)*
