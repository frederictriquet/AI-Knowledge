---
tool: "OpenRouter"
title: "OpenRouter"
themes: [efficiency-cost, governance-alignment-ops]
type: "Web service (hosted LLM gateway)"
url: https://openrouter.ai/
pricing_model: "Proprietary / pay-as-you-go (credits)"
llm_cost: "Usage-resold (credits, fee on purchase) or BYOK"
objectives: [cost-control, production]
family: "LLM gateways / routers"
eco_icons: "🔒💳"
llm_cost_icons: "💸🔑"
summary: "Hosted gateway: 1 API (OpenAI format) to **400+ models / 60+ providers**, price/perf routing + failover. **No margin on inference**; monetizes on **credit purchases** (5.5% Standard, 8% Business). BYOK mode too (first $25k/month of list-price inference with no fee). The most \"turnkey marketplace\""
---

# OpenRouter

**In one sentence** — hosted LLM gateway: a single API (OpenAI SDK-compatible) to 400+ models from 60+ providers, with price/perf routing and automatic failover between providers.

## Type & integration
SaaS web service. You change the base URL and call hundreds of models through a single OpenAI-format endpoint — no per-provider SDK to rewrite. It brings: multi-model routing, **fallback/failover** between providers (availability pooling), consolidated billing (one account instead of N) and *data policies* (restrict which providers see the prompts).

## Pricing model
Proprietary, **pay-as-you-go via prepaid credits** (denominated in $). The key point: **no margin on inference** — the per-million-token price is passed through at the provider's rate. OpenRouter monetizes on **credit purchases**:
- **5.5%** of the amount on the Standard plan;
- **8%** on the Business plan.
- Refundable credits (~24h window), expire after 1 year.

## LLM cost
Two modes:
- **💸 Credits (usage-resold)**: OpenRouter buys the inference and bills it to you at cost; the "margin" is limited to the credit-purchase fees (5.5% Standard / 8% Business), not the tokens.
- **🔑 BYOK**: you plug in your own provider key and pay the provider directly; the first **$25k/month** of inference (at list price) carries no OpenRouter fee. ❓ The fee beyond $25k/month is not stated in the facts checked on 2026-12-08 — confirm on the pricing page before committing at high volume.

## What it's for
Testing/operating many models without opening N provider accounts, with failover for availability and a single bill. The most "turnkey marketplace" of the router family — at the cost of an intermediary on the critical path.

## Notes
- The "margin" is on **top-ups**, not tokens: total cost depends on volume and mode (credits vs BYOK).
- Dependence on a single intermediary (latency, point of failure, prompt exposure unless strict *data policies* — no self-host core, unlike [LiteLLM](litellm.md)/[Portkey](portkey.md)).
- Alternatives: [LiteLLM](litellm.md) (open-source, self-host, pass-through), [Portkey](portkey.md) (open-core BYOK), [Requesty](requesty.md) (EU SaaS). Direct provider calls otherwise.

## Source
https://openrouter.ai/ · https://openrouter.ai/docs/faq · https://openrouter.ai/pricing. *(verified on 2026-12-08 — openrouter.ai/pricing: credit-purchase fees, BYOK fee-free allowance)*
