---
tool: "Graphify"
title: "Graphify"
themes: [rag-context]
type: "Skill + CLI (AI coding assistants: Claude Code, Cursor, Codex, Gemini CLI…)"
url: https://github.com/Graphify-Labs/graphify
pricing_model: "Open-source engine (Apache-2.0), free; Graphify Cloud hosted offer (Free tier, then Pro/Teams per seat, Enterprise self-hosted — prices not published). Vendor: Graphify Labs"
llm_cost: "Code graph = 0 LLM (local tree-sitter). Docs/PDF/images semantic pass: via the /graphify skill on the assistant's own model (🟢), or headless with your API key (Gemini, Claude, OpenAI, DeepSeek, Kimi…) or the claude CLI subscription (🔑🟢); Ollama = local"
objectives: [code-generation]
family: "Codebase knowledge: graphs, search & memory"
eco_icons: "🔓🎁"
llm_cost_icons: "🟢🔑"
summary: "Open-source skill/CLI (Apache-2.0) mapping a repo (code, docs, PDF, images, video) into a queryable knowledge graph: code parsed locally by tree-sitter (0 LLM), docs/media via an LLM semantic pass (assistant model or your API key). Freemium hosted Graphify Cloud on top. ⚠️ Very young (created 2026-04), self-reported benchmarks; graphify.net is no longer the official domain"
---

# Graphify

**In one sentence** — open-source skill/CLI that turns a repository (code, docs, PDFs, images, video) into a queryable knowledge graph, so an AI coding assistant queries the graph instead of grepping and re-reading files.

> ⚠️ Name clash: several products are called "Graphify" or close (graphify.ai, getgraphify.com, graphy.app, **graaph.org**…). This page is about **Graphify Labs' open-source engine** (repo `Graphify-Labs/graphify`, site graphify.com, author Safi Shamsi). The domain **graphify.net redirects (301) to graaph.org**, a third-party aggregator not presented as the vendor. The PyPI package is **`graphifyy`** (double y).

## Type & integration
**Skill + CLI**. `uv tool install graphifyy` then `graphify install` registers the `/graphify` skill (Claude Code by default; Cursor, Codex, Gemini CLI, GitHub Copilot and 20+ other assistants via `--platform`). On Claude Code and Gemini CLI, a **PreToolUse hook** nudges the agent toward the graph before search/read calls. Optional **MCP stdio server** (`graphifyy[mcp]`) and git hook for rebuild on commit.

Pipeline: **tree-sitter** AST over ~40 languages (deterministic, local) + an **optional LLM semantic pass** over docs, PDFs and images; video/audio transcribed locally (faster-whisper). Communities computed with Leiden. Outputs: interactive `graph.html`, queryable `graph.json`, readable `GRAPH_REPORT.md`.

## Pricing model
- **Open-source engine**: **Apache-2.0** (relicensed from MIT on 2026-07-22; a `LICENSE-MIT` file remains in the repo), free, no telemetry. Queries are logged locally to `~/.cache/graphify-queries.log` (opt-out `GRAPHIFY_QUERY_LOG_DISABLE=1`).
- **Graphify Cloud** (hosted, app.graphify.com): Free tier without card (15 PR reviews/month, 1 verification run/day), 14-day trial, then **Pro / Teams per seat** and **Enterprise self-hosted per seat** (early access). **Prices not published** on the pricing page.

## LLM cost
- **Code-only graph: zero LLM** — `graphify extract --code-only` or `GRAPHIFY_BACKEND=none` runs fully offline.
- **Docs / PDFs / images**: semantic pass through the `/graphify` skill on the assistant session's model (🟢, no separate bill, but it consumes the session's tokens/quota), **or** headless `graphify extract` with **your API key** (🔑: Gemini, Kimi, Claude, OpenAI, DeepSeek, Azure), AWS Bedrock (IAM), the `claude` CLI on your subscription, or a local **Ollama**.
- Pitfall: the headless backend is **auto-detected from the first API key found** in the environment (priority Gemini → Kimi → Claude → …) — set `--backend` explicitly to avoid billing the wrong provider. Kimi routes data to Moonshot servers in China.
- Graphify Cloud LLM mechanism: ❓ not documented on the pages consulted.

Order of magnitude: zero for code; for a docs-heavy corpus, a one-off token spike proportional to the documents volume, then savings at query time.

## What it's for
Giving an agent a structural (code) plus semantic (docs/diagrams — the "why") map of a project, on repos large enough that re-reading files is costly.

## Notes
- vs [CodeGraph](codegraph.md): on code alone both are deterministic/AST and LLM-free; Graphify adds the multi-modal semantic pass (paid in tokens), more assistant integrations and a commercial Cloud layer. Pick CodeGraph for a lean, code-only, purely local tool; Graphify if docs/PDFs must be in the same graph.
- ⚠️ **Hype to weight**: ~137k GitHub stars in ~7 months (created 2026-04-03, API on 2026-10-28) — popularity, not proof of quality. The README benchmarks (LOCOMO recall@10 0.497, LongMemEval-S 76 %…) are **run by the vendor** on its own harness, not independently reproduced; "80 % fewer tokens" is a **Graphify Cloud marketing claim**, unverified.
- ⚠️ **Open-core trajectory**: a company (Graphify Labs), a relicense in July 2026 and README upsells to Cloud → watch the boundary between the free engine and paid features.
- Not a fit: tiny repos (re-reading is cheap), strict data residency without configuring Ollama/`--code-only` (docs leave the machine through the LLM backend).

## Source
- Repo & README: https://github.com/Graphify-Labs/graphify (GitHub API: `full_name` Graphify-Labs/graphify — `safishamsi/graphify` redirects —, `license.spdx_id` Apache-2.0, not archived, last push 2026-10-27)
- LICENSE commit history: "chore: relicense from MIT to Apache-2.0" (2026-07-22)
- Pricing: https://graphify.com/pricing
- `curl -I https://graphify.net/` → 301 to https://graaph.org/

*(verified on 2026-10-28)*
