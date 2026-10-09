---
tool: "Multica"
title: "Multica"
themes: [multi-agent, frameworks-tooling]
type: "\"Managed agents\" platform (coding-agent orchestration)"
url: https://multica.ai/
pricing_model: "Source-available (MODIFIED Apache 2.0 — anti-third-party-service clause, commercial license required to host/embed) + Multica Cloud (no public pricing)"
llm_cost: "No LLM cost of its own (🟢) — drives your existing CLI agents (which carry their own auth); vendor-neutral, agents run on your own runtimes (workspace data is stored by Multica in Cloud mode)"
objectives: [code-generation]
family: "Coding orchestrators & multi-agent systems"
eco_icons: "🔓🔒"
llm_cost_icons: "🟢"
summary: "\"Managed agents\" platform in Go (~52k★) managing coding agents like teammates: task board, queue, reusable skills, multi-runtime dashboard (local + cloud), 26 agent CLIs (Claude Code, Codex, Cursor…). Self-host or Multica Cloud (no public pricing). ⚠️ **Modified** Apache 2.0 license (anti-third-party-service clause → source-available, not OSI). Agents run locally; in Cloud mode issues/comments/agent progress are stored by Multica. BYO agent"
---

# Multica

**In one sentence** — platform that manages coding agents **like real teammates**: you assign them tasks on a board, they execute, report progress, comment, and accumulate reusable "skills".

## Type & integration
**Open-core platform in Go** (`multica-ai/multica`, ~52k★, release v0.6.1 of 2026-10-01). Orchestration / project-management layer for agents: task board (enqueue → claim → execute → complete/fail), real-time tracking (WebSocket), library of reusable **skills**, **multi-runtime dashboard** (local daemons + cloud runtimes, auto-detection of available CLIs), unified humans + agents timeline. Vendor-neutral: drives **26 agent CLIs** (vendor-declared list, README) — Claude Code, Codex, Cursor Agent, GitHub Copilot CLI, OpenCode, OpenClaw, Hermes, Pi, Antigravity, Grok, Kimi, Kiro CLI, Qwen Code, Trae CLI, DeepSeek Harness… — a long tail of which is China-ecosystem CLIs (Qoder, CodeBuddy, DevEco, CodeArts, MiniMax). Squads (a leader agent routes work), per-run cost analytics, Git integration (GitHub, GitLab, Gitea, Forgejo), chat channels (Slack, Feishu/Lark; DingTalk/WeCom/Telegram community-maintained). Setup: `multica setup` (connects to Multica Cloud) or `multica setup self-host` (Docker Compose, Helm/Kubernetes). ⚠️ A self-hosted server sends an **anonymous daily telemetry snapshot** (version + bucketed counts) by default — opt out with `DO_NOT_TRACK=1`.

## Pricing model
⚠️ **Not open-source in the OSI sense** — the site and README describe it as "source-available". The LICENSE file ("Multica License", producer Index Labs (Hong Kong) Limited) is a **modified Apache License 2.0** with additional conditions (verified):
- **Anti-third-party-service clause**: prohibition on using the code to provide a **hosted service** to third parties or to **embed** Multica as a component, without a **commercial license** from the publisher.
- The restriction applies **even to a free public instance** for users outside your organization; **internal use within one organization is free** (including self-host for the whole team).
- **Branding clause**: the Multica logo, name and UI attribution may not be removed without a separate written waiver; backend/CLI-only products must state they are built on Multica.
- **Contributions**: contributors agree the producer may tighten or relax the license and use their code commercially (relicensing risk to weigh before contributing).
- (GitHub classifies the license as "Other / NOASSERTION".)

→ **Open-core / source-available** model: self-host allowed, but reselling as a service is reserved. **Multica Cloud** (hosted version) exists — **no public pricing page** (/pricing 404s); "Start free trial" and "Talk to sales" are highlighted.

## LLM cost
**No LLM cost of its own** 🟢 — Multica **embeds no LLM** and adds no key: it **routes tasks to your existing CLI agents** (Claude Code, Codex, Cursor…), which carry **their own authentication/subscription**. Agents execute on your machine or runtimes you connect ("Code never leaves it", README; the server neither runs commands nor uploads the working directory) — but per the site FAQ and the *Daemon and runtimes* docs, the server **stores issues, comments, chat, attachments, agent configuration, run context and run records**, which **can include code snippets** an agent chose to quote; **per-agent custom environment variables and MCP configuration also live server-side** and are sent to the runtime at execution time. Your agent CLIs send prompts/code to their own model providers. In Cloud mode all of this sits on Multica's servers; self-host to keep it in-house. The LLM cost is therefore that of your underlying agents (as with the other 1b orchestrators). No BYOK of Multica's own on the model side.

## What it's for
Industrializing the work of several coding agents as a team: assign issues as you would to colleagues, track progress, have humans + agents collaborate in one place, and reuse acquired skills. Targets dev teams that want to treat agents as managed team members, not as one-off tools.

## Execution model & limits
- **Explicit triggers only** — agents never pick up work on their own. A run starts on: **assigning an issue** to an agent/squad (confirmation dialog → *Start*), an **@mention** in a comment, a **direct chat** message, or an **autopilot** (schedule, webhook, manual).
- ⚠️ **Common "nothing happens" causes**: the issue is in **`backlog`** (assignment there creates no run — moving it to `todo`+ does, after a confirmation dialog); *Don't start yet* chosen; **no daemon running** (`multica daemon start`; Desktop starts it) or the agent CLI not installed/signed in on the bound runtime (`multica daemon restart` after installing one) — the run then sits in `queued`; another run holding the same local directory in *Direct* mode (`waiting_local_directory`; *Parallel*/worktree mode avoids it); no run permission on the agent (its *Access* setting, not the workspace role).
- Moving a card between columns is **not** a trigger by itself (except leaving `backlog` with an agent already assigned); there is no agent that autonomously pulls from the backlog — use autopilots for that.
- A run is bound to its runtime (never migrates to another machine); default concurrency: 20 runs per daemon, 6 per agent.

## Notes
- **Family 1b (coding orchestrators & multi-agent systems)**: close to [Orca](orca.md), [Conductor](conductor.md), [Superset (superset-sh)](superset.md) (driving several agents), but with a **"project management / teammates"** angle (board, assignment, skills) rather than pure parallel worktrees. Distinct from [MindFlight Orchestrator (MFO)](mindflight-orchestrator.md) (business processes, not coding).
- Open-core license comparable to **Superset**'s (ELv2) / **Supacode**'s (FSL): "open but not resellable as a service".
- To dig into: real Multica Cloud price (not public), scope of the free trial, what the commercial license covers.

## Source
- Site: https://multica.ai/ · docs: https://multica.ai/docs · repo: https://github.com/multica-ai/multica (Go, ~52k★, not archived, pushed 2026-10-09)
- Verified LICENSE: "Multica License" = Apache License 2.0 (Part II) + additional conditions (Part I: hosted/embedded-service restriction, branding, attribution, contributions) (raw GitHub)
- Site FAQ (licensing, data storage) · /pricing still 404

*(verified on 2026-10-09 — official site + FAQ + GitHub API + LICENSE file + README)*

<!-- direct neighbor: [Vibe Kanban](vibe-kanban.md) (agent-orchestration kanban, Apache-2.0) -->
