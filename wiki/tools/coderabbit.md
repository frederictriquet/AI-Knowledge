---
tool: "CodeRabbit"
title: "CodeRabbit"
themes: [evaluation]
type: "Web service (GitHub/GitLab app) + IDE / CLI"
url: https://www.coderabbit.ai/
pricing_model: "Proprietary (SaaS) — Freemium / usage-based by default (Carrots, $1 per review) + per-seat plans"
llm_cost: "Included (the vendor provides the LLM in the price)"
objectives: [code-generation, reliability]
family: "AI code review"
eco_icons: "🎁🔁💳"
llm_cost_icons: "📦"
summary: "AI PR reviewer (GitHub/GitLab): summaries, line-by-line review, linters + SAST, 1-click fix. **Free forever for public repos**; usage-based by default ($1 per review, billed in Carrots); seat plans Essentials $30, Team $60, Advanced $90/seat/month ($24/$48/$72 annual); Enterprise (SSO, self-host). Best **recall** in the Martian benchmark (~49% precision). LLM included"
---

# CodeRabbit

**In one sentence** — AI code reviewer that installs on your GitHub/GitLab PRs: summaries, line-by-line review, linter and SAST integration, 1-click fixes; also available in the IDE and CLI.

## Type & integration
An app to connect to the repo (GitHub/GitLab) that automatically comments on each PR; it also acts in the IDE and CLI, plus a Slack agent. It leans on linters and SAST tools in addition to LLM analysis. In the benchmark cited by Addy Osmani: ~49% precision, the **best recall**, with 1-click fixes.

## Pricing model
Proprietary, freemium (coderabbit.ai/pricing, checked 2026-12-08):
- **Default billing: usage-based**, in "Carrots" — $1 per review by default. Cost scales with PR volume.
- **Seat plans** (for teams that keep a per-seat subscription): **Essentials** $30/seat/month ($24 annual), **Team** $60 ($48 annual), **Advanced** $90 ($72 annual).

Other terms (observed 2026-06-17, not re-checked on 2026-12-08):
- **Free**: $0 — **free forever for public repos**, 14-day trial, IDE/CLI reviews.
- **Enterprise**: on quote — SSO, RBAC, API, **self-hosting**, SLA.
- Slack agent at $0.50/agent-minute.

## LLM cost
**Included (📦)**: the LLM is provided by CodeRabbit within the price (per review or per seat) — no key to bring and no tokens billed separately, not BYOK. A seat plan gives a predictable bill; the default usage billing grows with the number of reviews.

## What it's for
Automate the first review pass on every PR: surface bugs, smells and security points before the human, and smooth out small fixes. Free for open-source.

## Notes
- High recall = more findings to triage (noise); treat as a sensor, not a verdict (cf. [agentic code review](../concepts/agentic-code-review.md)).
- Combine with a reviewer of a different nature (low overlap between tools).

## Source
https://www.coderabbit.ai/pricing *(verified on 2026-12-08 — coderabbit.ai/pricing)*
