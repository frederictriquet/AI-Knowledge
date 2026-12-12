---
tool: "Tokenade"
title: "Tokenade"
themes: [efficiency-cost]
type: "CLI"
url: https://tokenade.net/
pricing_model: "Open-source (MIT/Apache-2.0), free; paid tier ❓ not found at source on 2026-12-08"
llm_cost: "No LLM inference — reduces the tokens sent to LLMs (saves on the API bill)"
objectives: [cost-control]
family: "Token & agent-behavior optimization"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Open-source CLI (MIT/Apache-2.0) that claims to cut up to 88% of the tokens agents send to LLMs (semantic search, output trimming, selective MCP-tool loading); free, repo created 2026-10-18"
---

# Tokenade

**In one sentence** — a CLI tool that optimizes the token consumption of AI coding agents by reducing what is sent to the LLMs (up to 88% fewer tokens), to lower the API bill without losing quality.

## Type & integration
**CLI** with "one-command install, zero config". It sits in the flow of coding agents: Claude Code, Cursor, GitHub Copilot, Windsurf, Cline, etc. Three optimization levers:
1. **Semantic search** — load only the files that are actually relevant (instead of the whole context).
2. **Command-output trimming** — prune the noise from outputs.
3. **Selective MCP-tool loading** — expose only the useful tools.

## Pricing model
**Free and open source**, dual-licensed **MIT / Apache-2.0** (repo `pi-infected/tokenade`, `LICENSE-MIT` and `LICENSE-APACHE`). tokenade.net/pricing redirects to the install docs; any paid tier or usage quota: ❓ not found at source on 2026-12-08.

## LLM cost
**No LLM inference of its own** 🟢. Tokenade runs no model: it **reduces the tokens *sent* to the LLMs** by the agent. Its effect is a **direct saving** on the API bill (up to 88% fewer tokens claimed). To distinguish from [Caveman](caveman.md), which compresses the model's *output*: Tokenade mainly optimizes the **input / context** (files, command outputs, loaded MCP tools).

## What it's for
Lowering the cost and the context noise of coding agents, particularly useful for those who pay for LLMs by usage (API, BYOK). The gain is presented without degradation of answer quality.

## Notes
- **"Token reduction" cluster**: same goal as [CodeGraph](codegraph.md), [Polaris (polarismcp.com)](polaris.md), [GraphMind](graphmind.md) (input/context side) and [Caveman](caveman.md) (output side) — Tokenade is open source like most of them.
- Young codebase: GitHub repo created on 2026-10-18 (GitHub API) → little track record.
- To dig into: where the optimization runs (local vs service), and exact per-agent compatibility.
- ⚠️ The figures ("up to 88%", "no quality loss") are self-reported and unverified; any context pruned by mistake can **degrade** answers (regressions) — benefit to test on your own flow.

## Source
- Official site: https://tokenade.net/ · install docs (target of https://tokenade.net/pricing)
- Repo: https://github.com/pi-infected/tokenade (`LICENSE-MIT`, `LICENSE-APACHE`)
- ⚠️ Do not confuse with "Tokenate", a financial-asset tokenization platform, unrelated.

*(verified on 2026-12-08 — tokenade.net, tokenade.net/pricing, GitHub API)*
