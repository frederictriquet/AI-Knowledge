---
tool: "Factory (Droid + Workstreams)"
title: "Factory (Droid + Workstreams)"
themes: [multi-agent, frameworks-tooling, security]
type: "Application"
url: https://factory.com
pricing_model: "Proprietary; Free (bring your own inference), Pro $20, Plus $100, Max $200 per month; Teams $60 per team plus $40 per seat per month (up to 10 seats); Business and Enterprise on quote; Extra Usage prepaid credits ($10 minimum)"
llm_cost: "Included in paid plans (Factory Managed Inference under rolling rate limits, model multipliers), extendable with prepaid Extra Usage credits; Free plan and any plan through BYOK (own API keys, custom or local endpoints) or a ChatGPT, GitHub Copilot, OpenRouter or Vercel AI Gateway sign-in"
objectives: [code-generation]
family: "Coding agents & IDEs"
eco_icons: "🎁🔁💳🔒"
llm_cost_icons: "📦💸🔑🟢"
summary: "Proprietary coding-agent platform: the Droid agent (CLI, desktop app, IDE, Slack/Linear, CI action) plus Workstreams, where an orchestrator that does not code splits a long-running goal across parallel cloud agents with a shared-folder memory and PR auto-fix. Paid plans include inference under rolling rate limits with per-model multipliers (Pro $20 to Max $200/month); Free plan runs on your own keys or a ChatGPT/Copilot/OpenRouter sign-in. ⚠️ No published token cost for a workstream; auto-fix (on by default, up to 250 updates per PR) and automations spend without a prompt"
---

# Factory (Droid + Workstreams)

**In one sentence** — Factory's proprietary platform around its coding agent Droid, available as a CLI, desktop app, IDE integration and CI action, with Workstreams on top: an orchestrator session that splits a long-running goal across a fleet of Droid agents on cloud or local machines and brings the work back as pull requests.

## Type & integration
- **Droid**: terminal agent installed by script (`curl -fsSL https://app.factory.ai/cli | sh`), Homebrew or npm (`droid`); desktop app; VS Code extension; JetBrains and Zed through ACP; Slack/Teams, Linear/Jira and mobile surfaces; `droid-action` GitHub Action; TypeScript and Python SDKs. Reads skills, MCP servers, hooks and `AGENTS.md`.
- **Workstreams** (Factory App, generally available on every plan; replaces the deprecated Factory Missions):
  - **Orchestrator**: the session the user talks to. It does not do the work itself: it splits the goal into areas, writes a brief per agent (agents do not see the user's conversation), sends more work, interrupts and redirects agents, and asks the user when a decision is theirs.
  - **Agents**: regular Droid sessions, each owning one area, reporting back to the orchestrator and able to open pull requests.
  - **Machines**: a fresh cloud computer from an environment, a Factory-managed Droid Computer, the user's own computer through Remote Control, or the local machine.
  - **Shared folder**: plans, decisions, conventions, findings and every agent's transcript, synced across machines for the life of the workstream and serving as its memory (10,000 documents, 500 MB by default, text files up to 256 KB).
  - **PR auto-fix** (on by default): failed checks, reviews and comments (bot comments included by default) and merge conflicts are sent to the owning agent, each update starting a turn, up to 250 updates per PR.
  - **Automations**: scheduled, Slack, GitHub or webhook triggers deliver work to the workstream; the orchestrator creates them on request or proposes them and creates them once the user agrees.
  - **`/migrate`**: bounded mode where outcome, scope and validation are agreed first, the plan is approved by the user, then the orchestrator runs to completion and hands over evidence against what was agreed.
  - **Agent profiles**: a workstream can run under an organization identity (Git credentials, connectors, secrets, standing instructions); such a workstream starts at High autonomy, capped by organization policy.

## Pricing model
Prices from factory.com/pricing and docs.factory.com (pricing pages):
- **Free** $0: bring your own inference.
- **Pro, Plus, Max**: $20, $100 ("~5x the usage of Pro") and $200 ("~10x") per month, with Factory Managed Inference.
- **Teams** $60/month per team plus $40/month per seat, up to 10 seats, each seat with Pro rate limits.
- **Business, Enterprise**: on quote; custom shared limits, SSO/SCIM, zero data retention, audit logs; Enterprise adds dedicated compute, on-premise options and data residency.
- **Extra Usage**: prepaid credits, $10 minimum, no expiration.
- Workstreams carry no separate fee and draw on the same usage.
- Code: proprietary ("Copyright © 2025-2026 Factory AI. All rights reserved." in the `Factory-AI/factory` README; no license in the GitHub API). The SDKs and several plugins are open source (Apache-2.0 or MIT), not the agent.

## LLM cost
- **Included 📦**: paid individual plans use Factory Managed Inference under three rolling windows (5-hour, 7-day, 30-day). Each model consumes usage at a published multiplier, for example Claude Opus 5.5 1.6×, Claude Fable 5.2 3.2×, Claude Sonnet 5.5 0.8×, GPT-6.3 Astra 3.2× (6.4× Fast), Claude Haiku 5.5 and GPT-6 Luna 0.04×. The unit behind "1×" and the absolute allowance of each plan are not published, so a plan's capacity in tokens is unknown.
- **Droid Core**: a pool of open-weight models (GLM, Kimi, Qwen, DeepSeek, MiniMax, Mistral, Nemotron…, multipliers 0.04× to 1.2×) with separate rate limits once Standard usage runs out. With the default overage preference, workstream agents switch to a Droid Core model automatically when Standard usage is exhausted and keep working, which caps cost but changes the model mid-task; models brought by the user are not switched.
- **Resold per use 💸**: Extra Usage prepaid credits beyond the allowance.
- **BYOK 🔑**: custom models in `~/.factory/settings.json` (OpenAI, Anthropic, any compatible endpoint, Bedrock, local models), billed by the provider; keys stay local and custom models are limited to the CLI and desktop app, not the hosted web or mobile surfaces.
- **Existing subscription 🟢**: the Free plan signs in with ChatGPT, GitHub Copilot, OpenRouter or Vercel AI Gateway.
- **Workstream cost**: the docs state that a workstream "use[s] more tokens than a single session because several agents work at once" and that a regular session is cheaper for a one-off change. No per-workstream figure is published. Defaults that spend without a user prompt: PR auto-fix (one agent turn per CI failure, review or comment, up to 250 per PR, bot comments included), automations on cloud machines that run with the laptop closed, and an orchestrator compaction budget of 500,000 tokens. A banner appears at 90% of a usage limit.

## What it's for
Teams that want one vendor for a coding agent across terminal, IDE, chat tools and CI, and for long-running multi-agent work: migrations, features across several services, bug backlogs, alert triage or CVE remediation owned by a workstream for weeks.

## Notes
- **Self-reported evidence**: customer quotes on the product page come from the vendor's own site without method: Quantium "merged 20 per cent more pull requests on the projects we tested" (a volume metric, not delivered value), a Cars Commerce engineer reports "98% of my work" in Workstreams. The README's "top performing in terminal benchmarks" cites no run. None is independently verified. The interactive demo on the Workstreams page uses scripted replies.
- **Pitch versus docs**: the landing page describes agents that ingest alerts and bugs "without waiting for a prompt"; the docs show that this requires automations the user creates or approves.
- **Long-horizon claims** ("days, weeks, and even months") come without data on drift, memory growth or quality after compaction. The shared folder accumulates transcripts with no documented curation; see [agent memory and dreaming](../concepts/agent-memory-dreaming.md) on stale archives.
- **Security**: PR auto-fix feeds untrusted text (PR comments, bot comments) into agents that hold Git credentials and can push, the combination described in [the lethal trifecta](../concepts/lethal-trifecta.md); agent-profile workstreams start at High autonomy. The shared folder's upload filter blocks secret-looking files by name, not by content. Shared folders and transcripts are stored by Factory unless the organization turns off sync, which restricts workstreams to one machine; deleting a workstream deletes its folder irreversibly.
- **Maturity**: Workstreams replaces Factory Missions, deprecated in its favour; the product surface changes quickly.
- **Design choice**: a centralized orchestrator that only delegates, the opposite of the lock-file coordination without orchestrator in [parallel agent teams](../concepts/parallel-agent-teams-c-compiler.md); it fits the managed-by-exception level of [agentic autonomy levels](../concepts/agentic-autonomy-levels.md), with verification left to CI and human PR review rather than a dedicated adversarial reviewer.
- **Alternatives**: for the single agent, [Codex CLI](codex-cli.md) (open source, ChatGPT plan or API key) or [Aider](aider.md); for parallel fleets of agents you already pay for, BYO-agent orchestrators such as [Multica](multica.md), [Vibe Kanban](vibe-kanban.md), [Orca](orca.md) or [Paperclip](paperclip.md), which keep the agent and the model bill separate from the orchestration layer.
- **Popularity figure**: 130 GitHub stars on the `Factory-AI/factory` README and issue repository (GitHub API, 2026-12-16); the agent's source is not public.

## Source
https://factory.com/product/workstreams · https://factory.com/pricing · docs.factory.com: `/docs/workstreams/overview`, `/steer`, `/settings`, `/shared-folder`, `/automations`, `/pull-requests`, `/docs/pricing/individuals`, `/docs/pricing/organizations`, `/docs/models`, `/docs/model-independence/byok` · https://github.com/Factory-AI/factory (README, license notice) · GitHub API `repos/Factory-AI/factory` and `orgs/Factory-AI/repos`. *(verified on 2026-12-16)*
