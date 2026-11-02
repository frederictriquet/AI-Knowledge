---
tool: "Caveman"
title: "Caveman"
themes: [efficiency-cost]
type: "Skill + CLI suite (output style, input compression proxy, model routing, MCP) + Caveman Cloud"
url: https://github.com/JuliusBrussee/caveman
pricing_model: "Open-source (Apache-2.0) skill + CLI, free; Caveman Cloud hosted (Free tier with allowances → Team $300/month incl. $300 usage → Enterprise custom), usage-metered past allowances"
llm_cost: "Skill/CLI: no LLM of its own, runs on your agent's model and login (🟢) or your keys (🔑). Auto routing and Caveman Cloud models (Luna, Sol) billed to your Caveman project (💸)"
objectives: [cost-control]
family: "Token & agent-behavior optimization"
eco_icons: "🔓🎁🔁💳"
llm_cost_icons: "🟢🔑💸"
summary: "Open-source suite (Apache-2.0, Claude Code, Codex + ~30 agents): terse 'caveman' output style, compression of logs/JSON/test output before the model reads them, Auto model/effort routing, script reuse, compressed web pages. Vendor-measured: /caveman only ~3% fewer output tokens than 'Answer concisely' (/ultracave ~35%). ⚠️ CLI telemetry on by default; Auto sends prompts + attached context to Caveman Cloud"
---

# Caveman

**In one sentence** — open-source suite that cuts an agent's tokens on both sides: a terse "caveman" answer style (code and paths untouched) plus local compression of what the agent reads, with optional model routing through Caveman Cloud. *"Why many token when few do trick."* 🪨

## Type & integration
- **Full install**: `npx @caveman-ai/cli@latest` (Node.js ≥ 22.13) detects the installed agents and their logins, shows the changes, then patches them (Claude Code, Codex, Gemini CLI, OpenCode and 30+ others). A **skill-only** install exists for those who only want shorter answers. Codex: `$caveman` instead of `/caveman`.
- **Six modules ("rocks")**, all on after install, each switchable (`caveman off <rock>`, `caveman status`):
  - **Say less** — terse output style (`/caveman`, `/ultracave`); full sentences kept for security warnings, irreversible actions, confused users.
  - **Read less** — compresses logs, JSON, CSV, YAML, test output before the model reads them (HTML not compressed).
  - **Auto** — a model entry in the agent's picker that chooses model and effort per request; needs a free Caveman account.
  - **Blocks** — "code mode": the agent keeps and reruns the scripts it writes.
  - **Waste fixes** — `caveman learn` ranks where tokens go from local agent history; keeps Anthropic's prompt cache warm during pauses.
  - **Browse** — compressed web pages for the agent.
- Also `/caveman-compress` (shrinks memory files such as `CLAUDE.md`, with backup).

## Pricing model
- **Skill, CLI, SDKs, proxy, MCP server**: **Apache-2.0** for the whole repo (relicensed with Caveman 3.0.0 on 2026-09-24; `LICENSE-MIT` kept for the formerly MIT parts). Free, no account needed. "Caveman" is a trademark of the author.
- **Caveman Cloud** (separate, proprietary, aimed at teams building agents: observability, evals, "Autopilot" cost changes): **Cloud Free** $0 (100k observability events, 600 agent minutes, 25k routing decisions, $10 of Caveman AI per month), **Team $300/month** (includes $300 of usage, $100 of Caveman AI, 7-day trial; SSO in the $750/month Scale package), **Enterprise** custom (VPC deployment, priced on managed AI spend). Metered past allowances (e.g. $0.001 per routing decision, $0.02 per agent minute). On the pricing page, "Model routing" is marked "soon" on every plan while routing decisions are already metered — ❓ inconsistent.

## LLM cost
- **Say less / Read less / Blocks / Browse**: 🟢 — no LLM of their own; they run on the agent's existing model and login (Claude Pro/Max, ChatGPT) or its API keys (🔑). The rules themselves cost ~1,160 input tokens; on per-request billing (GitHub Copilot) shorter answers save nothing (vendor statement).
- **Auto**: routes each request to your provider or to providers added on your own key (🔑); a request routed to a **Caveman Cloud model** goes through Caveman Cloud whole (system prompt, tool results, code) and is **billed to your Caveman project** (💸).
- **Prompt-cache warming** sends requests during your pauses: it spends cache reads to avoid a full-price cache rebuild — a bet that pays only if you come back in time.

## What it's for
Lowering an agent's token bill and latency without rewriting the user's prompts: shorter answers, smaller tool outputs, cheaper model on easy requests.

## Notes
- **Vendor figures, to weight**: with a "be concise" baseline, `/caveman` cuts only ~3% more output tokens at the median and `/ultracave` ~35% (ten questions on Opus 5.5, measured on the 3.1.0 rules). "Read less": 33.2% fewer input tokens per session (54 Claude Code runs, older engine, HTML 9.9% worse). Auto: 54% cheaper than Opus 5.5 at xhigh with a similar score, on a **half-finished** run of 85 tasks whose 0.5-point gap is within noise (±7); most of the saving comes from lowering effort. The README keeps a "honest numbers" page listing losing cases.
- **Third-party evidence cited by the vendor, not re-read here**: JetBrains A/B (86 coding tasks): no measurable quality loss, **8.5%** fewer output tokens — far from the headline percentages; Elastic (63.6% fewer response tokens on eight MCP scenarios); Adobe Research paper (arXiv 2606.24083, cost 1.4–2.4× lower). Takeaway: in agent sessions dominated by code and tool calls, the voice alone saves little; the input-side modules matter more.
- **Overlaps**: "Read less" does the same job as [RTK](rtk.md) (shell/test output) and [Headroom](headroom.md); Browse overlaps [Playwright MCP](playwright-mcp.md) snapshots. Running RTK and Read less together compresses the same outputs twice — enable one.
- ⚠️ **Privacy**: the CLI sends **usage telemetry by default** (commands, token counts, install ID, OS, **IP**; not prompts or code) — `caveman telemetry off` or `DO_NOT_TRACK=1`. **Auto**, once signed in, sends Caveman Cloud the latest request with what the agent attaches (CLAUDE.md, memory, @-mentioned files), the previous one and the end of the last reply; on the Free plan Caveman **may keep it** to improve routing (`caveman off routing`). Skill-only use sends nothing (except `/caveman-compress`, which sends the file to your model provider).
- ⚠️ The installer edits every detected agent's configuration; review the shown changes before accepting. Popularity (~116k GitHub stars since 2026-04) is not evidence of savings on your own workload.
- The caveman output style degrades readability for human review and team communication.
- Same author: [Cavekit](cavekit.md); the Cavemem core ships in this repository (see [Cavemem](cavemem.md)).

## Source
- Repo & README: https://github.com/JuliusBrussee/caveman (GitHub API: `license.spdx_id` Apache-2.0, not archived, last push 2026-10-28, release v4.0.1 2026-10-13 / bin-v4.0.2 2026-10-23)
- LICENSING.md and LICENSE commit history ("relicense the whole repo to Apache-2.0; Caveman 3.0.0", 2026-09-24)
- Pricing: https://caveman.so/pricing

*(verified on 2026-10-28)*
