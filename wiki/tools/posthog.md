---
tool: "PostHog (AI Observability)"
title: "PostHog (AI Observability)"
themes: [evaluation, governance-alignment-ops]
type: "Web service (cloud) + open-source self-host, with an MCP server"
url: https://posthog.com/llm-analytics
pricing_model: "Open-source (MIT outside ee/) + free tier, then pay-as-you-go per event; AI features paid in credits"
llm_cost: "Built-in for tracing (records your calls); LLM-as-judge evals use your provider key; PostHog AI and Self-driving consume PostHog credits"
objectives: [production, reliability]
family: "LLMOps — evaluation & observability"
eco_icons: "🔓🎁💳"
llm_cost_icons: "🟢🔑💸"
summary: "Product-analytics platform whose AI Observability module traces LLM calls (cost, latency, tools, sessions) and links each trace to the user's session replay and errors; online and offline evals (LLM judge on your provider key, free code-based and sentiment checks). 100k AI events free per month, then $0.00035 to $0.00006 per event. Worth it mainly for teams already on PostHog; Self-driving agents bill credits per run"
---

# PostHog (AI Observability)

**In one sentence** — LLM tracing and evals inside the PostHog product-analytics platform, whose distinctive feature is linking each model call to the user, their session recording and the errors around it.

## Type & integration
- **Tracing**: SDK wrappers or `npx hog wizard ai-observability`; OpenAI, Anthropic, Google Gemini and 13 more providers. Captures traces, spans, generations, tool calls, cost computed from model prices, latency; optional privacy mode masks prompts and responses before storage.
- **Evals**: online evals on live traffic (sampling rate, property filters) and offline evals on fixed datasets. Judge methods: LLM with explanation, decision models, code checks written in Hog, and sentiment classification by a local model.
- **Around it**: session replay, error tracking, feature flags and experiments, an MCP server and the PostHog AI assistant to query traces and costs.
- **Self-driving**: "scouts" watch product data, file reports to an Inbox and can turn a clear fix into a pull request.
- **Self-host**: the hobby deploy runs on one Ubuntu machine with 8 GB of memory and, per the README, scales to about 100k events per month, without support or guarantees.

## Pricing model
- **License**: MIT for everything outside the `ee/` directory, which has its own license (LICENSE file).
- **Free plan** (no card, usage stops at the limits): 100k AI Observability events per month shared with evals, 500 PostHog AI credits (worth $5), 1,000 Inbox credits in the first month only, 1 project, 1-year retention.
- **Pay-as-you-go**: same free tier, then from $0.00035 down to $0.00006 per AI event with volume; 6 projects, 2-year retention, billing limits per product. Boost, Scale and Enterprise packages add SSO, audit logs and longer retention.
- "97% of companies use PostHog for free" is PostHog's own figure.

## LLM cost
- **🟢 Tracing**: PostHog records the calls your app makes; it adds no model call.
- **🔑 LLM-judge evals**: they run on a provider API key you add in the settings, one model call per evaluated item; code-based and sentiment evals have no LLM cost.
- **💸 Credits**: PostHog AI, Replay Vision and Self-driving consume PostHog credits (500 credits are worth $5). Self-driving scouts run on a schedule, so the bill follows how often they run, not what they find; no cost per scout is published.

## What it's for
Teams that already use PostHog for product analytics and want to see, for a bad AI answer, what the user did before and after, and which errors fired.

## Notes
- **When not to choose it**: for LLM observability alone, [Langfuse](langfuse.md) (MIT core, lighter self-host), [Helicone](helicone.md), [Phoenix](phoenix-arize.md), [LangSmith](langsmith.md) or [Braintrust](braintrust.md) cover tracing and evals without adopting a product-analytics suite; for offline evals in code, [Inspect](inspect-ai.md).
- **Data leaves your stack** on the cloud plans: prompts and responses are stored by PostHog unless privacy mode masks them, which also removes them from evals and debugging.
- **Self-host is limited**: about 100k events per month on the hobby deploy, no support; serious volume means the cloud.
- **Self-driving acts on your repository**: an agent reading product data and support tickets written by users can open pull requests; review every one and treat that input as untrusted (see [prompt injection](../concepts/prompt-injection.md)).
- **Judge quality is yours**: validate LLM-judge evals against human labels before trusting pass rates (see [LLM-as-a-judge](../concepts/llm-as-a-judge.md)); PostHog's docs recommend checking verdicts by hand on a sample.
- **Activity**: 41,596 stars, last push 2026-12-15, not archived.

## Source
https://posthog.com/pricing · https://posthog.com/llm-analytics · https://posthog.com/self-driving · https://posthog.com/docs/llm-analytics/evaluations · repo https://github.com/PostHog/posthog (README, LICENSE; GitHub API: 41,596 stars, last push 2026-12-15). *(verified on 2026-12-16)*
