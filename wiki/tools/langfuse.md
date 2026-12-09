---
tool: "Langfuse"
title: "Langfuse"
themes: [evaluation, governance-alignment-ops]
type: "Web service (cloud) + open-source self-host"
url: https://langfuse.com/
pricing_model: "Open-source (MIT core) + Freemium / Subscription (cloud)"
llm_cost: "Built-in (observability) + BYOK (LLM-as-judge eval)"
objectives: [reliability, production]
family: "LLMOps — evaluation & observability"
eco_icons: "🔓🎁🔁"
llm_cost_icons: "🟢🔑"
summary: "⚠️ Acquired by ClickHouse (no licensing change announced). Open-source LLMOps platform (**MIT** core, commercial `ee` folders): tracing, evaluation, prompt management, datasets, plus an AI Gateway in public beta (OpenAI and Anthropic only). Free self-host or cloud (Hobby free 50k units/month → Core $29, Pro $199, Enterprise $2,499/month). Observability with no LLM cost (🟢); LLM-as-judge eval is BYOK. OSS alternative to LangSmith"
---

# Langfuse

**In one sentence** — open-source LLMOps platform (tracing, evaluation, prompt management, datasets) to debug, measure and monitor an LLM application; the reference open-source alternative to LangSmith.

## Type & integration
Hosted web service (Langfuse Cloud) **or** free self-hosting (Docker, k8s). You instrument your app via SDK (Python, JS/TS), integrations (LangChain, LlamaIndex, OpenAI SDK…) or the API/OpenTelemetry. Covers the three pillars: **tracing** (detail of an execution), **evaluation** (datasets, scores, LLM-as-judge), **observability** (costs, latency, volumes) + prompt management.

**AI Gateway** (public beta since 2026-11-09): a proxy that takes a Langfuse gateway key in place of the provider key, forwards calls with your own provider keys (no markup per the vendor), attributes spend per person or service key, restricts approved models, and can log every call as a trace without code changes. Core gateway MIT-licensed, single 22 MB Docker image. Beta providers: OpenAI and Anthropic only. Spend limits per team/user/key and provider fallbacks are on the roadmap, not shipped. Self-hosting the gateway is free; on Langfuse Cloud only logged requests are billed (as units).

## Pricing model
Open-source: the core of the repo is under the **MIT license**, **except the `ee` folders** (Enterprise Edition) which fall under a commercial license. Self-hosting **free**. Cloud (observed 2026-12-08):
- **Hobby**: free, 50k units/month, 2 users, 30-day retention.
- **Core**: $29/month, 100k units included then $8/100k, 90 days, unlimited users.
- **Pro**: $199/month, 3-year retention (Teams option +$300/month).
- **Enterprise**: $2,499/month, custom rate limits, dedicated support.
- Volume discount: $8 → $6/100k units by tier.

## LLM cost
- **Observability / tracing**: Langfuse **does not call an LLM** — it records your calls and their tokens/costs → no separate LLM cost (🟢).
- **LLM-as-judge evaluation**: evaluators can invoke an LLM; it's then **your** key/model (BYOK 🔑) → tokens billed by your LLM provider, not by Langfuse.

## What it's for
Mastering an LLM app in production: debug a response via its trace, track cost/latency, test quality on datasets, version prompts. Natural choice when you want **self-hostable open-source** (data on your premises, no vendor lock-in).

## Notes
- **Ownership**: ClickHouse, Inc. acquired Langfuse (announcement `langfuse.com/blog/joining-clickhouse`; the `LICENSE` copyright reads ClickHouse, Inc.). The announcement states "No licensing changes planned" and that self-hosting stays first-class: vendor commitments, not contractual guarantees.
- **Gateway vs LiteLLM**: LiteLLM already ships budgets, virtual keys and fallbacks across many providers; the Langfuse gateway covers two providers in beta and its "<3ms median latency" figure is vendor-reported. It fits when you want gateway and tracing in one self-hosted product.
- Distinguish the MIT core from the `ee` features (enterprise SSO, etc.) under a commercial license.
- Direct competitors: LangSmith (proprietary, LangChain-integrated), Braintrust (eval-focused), Arize Phoenix (OTel), Helicone (proxy-based observability). Gateway alternative: LiteLLM.

## Source
https://langfuse.com/pricing · https://langfuse.com/pricing-self-host · repo https://github.com/langfuse/langfuse (`LICENSE`: MIT Expat outside the `ee/`, `web/src/ee/`, `worker/src/ee/` and `packages/shared/src/server/ee/` directories) · https://langfuse.com/blog/joining-clickhouse · https://langfuse.com/blog/introducing-gateway. *(verified on 2026-12-08)*
