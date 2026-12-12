---
tool: "Portkey"
title: "Portkey"
themes: [efficiency-cost, governance-alignment-ops]
type: "Open-source AI Gateway (MIT) self-host + Web service (managed SaaS)"
url: https://portkey.ai/
pricing_model: "⚠️ Acquired by Palo Alto Networks — free MIT gateway + managed product on quote (no public prices)"
llm_cost: "BYOK — pass-through, no token markup"
objectives: [cost-control, production]
family: "LLM gateways / routers"
eco_icons: "🔓🔒"
llm_cost_icons: "🔑"
summary: "⚠️ **Acquired by Palo Alto Networks** (closed 2026-05-29; Portkey is the AI gateway of Prisma AIRS). **Open-core MIT**: < 1 ms gateway over 1,600+ models + guardrails (50+), observability (OTel), semantic caching, prompt management. **BYOK pass-through** (no token markup). Managed product sold by Palo Alto Networks on quote, no public prices; the MIT gateway stays usable on its own. \"Enterprise\" control plane"
---

# Portkey

**In one sentence** — "Production stack" for GenAI apps: a unified AI Gateway (routing to 1,600+ models) combining gateway, observability, guardrails, governance and prompt management, with an open-source core and a managed cloud.

## Type & integration
**Open-core** model, three facets:
- **Open-source AI Gateway** (`Portkey-AI/gateway` repo, TypeScript): deployable via `npx`, Docker, Node or Cloudflare Workers (edge). Claimed latency overhead **< 1 ms** (~122 KB footprint).
- **Managed SaaS**: dashboard, hosted observability, governance.
- **Unified API/SDK** OpenAI-compatible on the client side.

## Pricing model
**Open-core: free OSS gateway + managed product sold on quote**:
- **Open-source gateway — MIT license** (verified in the repo's LICENSE + GitHub API). ⚠️ March 2026 press releases say "Apache 2.0": **inaccurate**, the source is authoritative → MIT.
- `Portkey-AI/gateway` repo: not archived, last push 2026-11-20 (GitHub API, checked 2026-12-08).
- **Managed product**: portkey.ai/pricing redirects to Palo Alto Networks' AI-gateway page, which shows no public plans or prices (2026-12-08). Sold by Palo Alto Networks on quote.

## LLM cost
**🔑 BYOK by default**: you connect your own provider keys (encrypted vault). A **"Virtual Key"** (Model Catalog) acts as a secure alias giving access to several providers without exposing the raw key. **Portkey does not bill tokens** and does not mark them up — the billing relationship stays between you and the provider; Portkey only charges for its service (gateway/observability). (Contrast with [OpenRouter](openrouter.md), which resells credits.)

## What it's for
When you want an **"enterprise-grade" control plane** over your LLM calls: routing/fallback/load-balancing/retries, **50+ guardrails** (PII/redaction, anti-prompt-injection, moderation, JSON/RegEx checks), observability (40+ metrics, OpenTelemetry-compatible), simple **and** semantic caching, versioned prompt management. More oriented toward governance/observability than simple routing.

## Notes
- ⚠️ **Ownership**: Palo Alto Networks closed its acquisition of Portkey on 2026-05-29 (PANW press release); Portkey is the AI gateway of Palo Alto Networks' Prisma AIRS. For a reader choosing today: the MIT gateway stays usable and self-hostable (repo active, last push 2026-11-20); the managed product is an enterprise sale by Palo Alto Networks on quote, with no self-serve price to compare. Roadmap and pricing of the managed product are set by Palo Alto Networks (longevity of a standalone offer not guaranteed).
- **Positioning**: BYOK governance/observability control plane. Vs [LiteLLM](litellm.md) (OSS self-host router, full ownership, larger GitHub base) and [OpenRouter](openrouter.md) (hosted gateway that resells tokens).
- **"Gateway 2.0" (March 2026)**: governance, real-time observability, auth and MCP Gateway OAuth 2.1 are open-sourced in the gateway → **blurred OSS / paid boundary**, to be verified case by case.
- **Marketing inconsistencies**: model count (1,600+/3,000+/250+) and guardrails (50+/60+) vary across pages; keep the canonical README values (**1,600+ models, 50+ guardrails**).

## Source
https://portkey.ai/ · https://portkey.ai/pricing (redirects to Palo Alto Networks' AI-gateway page) · Palo Alto Networks press release on the closing of the Portkey acquisition (2026-05-29) · https://github.com/Portkey-AI/gateway (LICENSE = **MIT**, via api.github.com/repos/Portkey-AI/gateway/license) · observability/keys docs. *(verified on 2026-12-08 — PANW press release, portkey.ai/pricing redirect, GitHub API: license, archived status, last push; post-Gateway 2.0 OSS/paid boundary to reconfirm)*
