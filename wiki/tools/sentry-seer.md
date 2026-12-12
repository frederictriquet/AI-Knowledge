---
tool: "Sentry Seer"
title: "Sentry Seer"
themes: [evaluation, governance-alignment-ops]
type: "Web service (Sentry add-on)"
url: https://docs.sentry.io/product/ai-in-sentry/seer/
pricing_model: "Proprietary (SaaS) — Sentry add-on, billed from usage-based credits (Seer Wallet)"
llm_cost: "Included (the vendor provides the LLM in the price)"
objectives: [code-generation, reliability]
family: "AI code review"
eco_icons: "🔒🔁💳"
llm_cost_icons: "📦"
summary: "Sentry's AI debugging agent (Autofix, conversational agent, **Code Review**): predicts failures before merge, strong on **production severity** (backed by your Sentry telemetry). Add-on billed from usage-based credits (Seer Wallet) from 2026-12-08. LLM included"
---

# Sentry Seer

**In one sentence** — Sentry's AI debugging agent that leverages errors, traces, logs and profiles; its *Code Review* feature analyzes PRs to predict failures **before merge**, with production-issue severity as its strength.

## Type & integration
Add-on to the Sentry platform (so it is backed by your existing error telemetry). Three capabilities: **Autofix** (root-cause analysis + PR generation, triggered when an issue arrives), **Seer Agent** (conversational debugging across all telemetry), and **Code Review** (PR analysis, error prediction and suggestions). It can hand off to external agents (e.g. Claude Code). In the comparison cited by Addy Osmani: the best at judging the **severity** of a production failure.

## Pricing model
Proprietary, an add-on to a Sentry subscription. From 2026-12-08, Seer is billed from **usage-based credits** ("Seer Wallet") (docs.sentry.io/pricing, checked 2026-12-08). Cost therefore follows Seer usage (Autofix runs, agent sessions, PR reviews) rather than team size; estimate consumption on a pilot project before enabling it broadly.

## LLM cost
**Included (📦)**: the model is provided by Sentry within Seer credits (underlying LLM not disclosed) — no BYOK.

## What it's for
Linking **PR review** and **production observability**: prioritize what actually breaks in production, do root-cause analysis and propose fixes, drawing on Sentry incident data. Relevant if you already use Sentry.

## Notes
- Broader than a plain PR reviewer (Autofix + debug agent); *Code Review* is just one of its facets.
- Value conditioned on using Sentry as the telemetry backbone.
- ⚠️ Underlying LLM model not disclosed (opaque quality and cost) and value locked into the Sentry ecosystem; for pure PR review, compare with CodeRabbit / Cursor Bugbot / Greptile.

## Source
https://docs.sentry.io/product/ai-in-sentry/seer/ (product docs, checked 2026-06-17) · https://docs.sentry.io/pricing *(verified on 2026-12-08 — docs.sentry.io/pricing)*
