---
tool: "Context7"
title: "Context7"
themes: [rag-context]
type: "MCP server + CLI/skill (library docs) — hosted service"
url: https://context7.com/
pricing_model: "Freemium hosted service (Upstash): Free 1,000 API calls/month (public libraries), Pro $10/seat/month (2,000 calls/seat + $5 per 1,000 extra, private repos), Enterprise custom. MCP server/CLI source MIT; backend private"
llm_cost: "Built-in for the agent (docs source, generates no completion); private-repo parsing billed $5 per 1M tokens on paid plans"
objectives: [code-generation]
family: "Documentation & external knowledge sources (MCP servers)"
eco_icons: "🎁🔁💳"
llm_cost_icons: "🟢"
summary: "MCP server / CLI (Upstash) injecting **up-to-date, versioned** library docs + code examples (`resolve-library-id`, `query-docs`). Free 1,000 calls/month, Pro $10/seat/month (private repos, metered overage). Only the MCP client is MIT — backend, parser and crawler are private. ⚠️ Community-contributed docs, accuracy not guaranteed"
---

# Context7

**In one sentence** — hosted documentation service (Upstash) that injects the **up-to-date, version-specific** docs and code examples of a library into the agent's context, so it doesn't get the API wrong.

## Type & integration
MCP server, hosted remote (`https://mcp.context7.com/mcp`, API key in an `Authorization: Bearer` header) or run locally as a client of the same hosted API. Tools: `resolve-library-id` (library name → ID, e.g. `/supabase/supabase`) then `query-docs`. `npx ctx7 setup` authenticates via OAuth, creates an API key and installs either **CLI + skills** or **MCP** mode (`--claude`, `--cursor`, `--opencode`); `npx ctx7 remove` undoes it. Other agents (Codex included) connect through generic MCP configuration — ❓ no dedicated Codex setup documented in the README.

## Pricing model
- **Free** $0: 1,000 API calls/month, public libraries only; once exhausted, calls are blocked with 20 bonus calls/day until the monthly reset.
- **Pro** $10 per seat per month: 2,000 calls/seat/month, then $5 per 1,000 calls (no cap), **private repositories** (parsing billed $5 per 1M tokens).
- **Enterprise**: custom (FAQ: from $30/user/month for small teamspaces down to $2.50/user/month at scale; annual discounts).
- **Licensing**: the repository (MCP server, CLI, SDKs) is **MIT**, but the API backend, parsing engine and crawling engine are **private** — Context7 cannot be self-hosted as a whole.

## LLM cost
**🟢 Built-in** for the agent: a documentation source that generates no completion; the tokens injected count toward the agent's own model usage. The per-token parsing charge on private repos is a Context7 service fee, not a resold completion.

## What it's for
Serving the agent the **right, current library docs** at the moment it codes — the same niche as Ref. Trivial integration (MCP or skill).

## Notes
- Direct neighbors: [Ref](ref.md) (docs + private repos/PDFs, freemium) and [GitMCP](gitmcp.md) (GitHub repo → MCP).
- ⚠️ **Content trust**: libraries listed in Context7 are **community-contributed**; Upstash does not guarantee their accuracy, completeness or **security** → injected docs are an untrusted input (outdated or poisoned snippets possible).
- ⚠️ **Not open-source in practice**: the MIT badge covers the client only; the service is proprietary and hosted. Every query reveals which library and topic you work on to Upstash.
- 1,000 calls/month is quickly reached by an agent that queries docs on every task; heavy use means Pro.
- Published by **Upstash** (serverless Redis/Kafka); ~64k GitHub stars (traction, not a quality measure).

## Source
- Repo & README (disclaimer section): https://github.com/upstash/context7 (GitHub API: `license.spdx_id` MIT, not archived, last push 2026-10-28, release ctx7@0.8.2 2026-10-23)
- Plans: https://context7.com/plans

*(verified on 2026-10-28)*
