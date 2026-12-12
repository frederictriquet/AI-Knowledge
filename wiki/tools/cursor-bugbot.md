---
tool: "Cursor BugBot"
title: "Cursor BugBot"
themes: [evaluation]
type: "Web service (GitHub app)"
url: https://cursor.com/bugbot
pricing_model: "Proprietary (Cursor) — usage-based, no separate Bugbot subscription"
llm_cost: "Included (frontier + in-house models provided in the price)"
objectives: [code-generation, reliability]
family: "AI code review"
eco_icons: "🔒💳"
llm_cost_icons: "📦"
summary: "AI PR reviewer from Cursor targeting **logic bugs** with few false positives (**precision**-oriented); frontier + in-house models. **Usage-based**, no separate Bugbot subscription. Cursor account required. ⚠️ **Cursor acquired by SpaceX**: longevity and pricing terms under the new owner to watch"
---

# Cursor BugBot

**In one sentence** — AI PR reviewer from Anysphere (Cursor) that targets **hard logic bugs** with a low false-positive rate, and comments directly in GitHub.

## Type & integration
Application connected to GitHub: automatic PR review, comments on potential issues and fix suggestions. Tied to the Cursor ecosystem (Cursor account required). ⚠️ Cursor has been acquired by SpaceX ("Cursor has officially been acquired by SpaceX", cursor.com/blog/joining-spacex). Uses "a combination of frontier and in-house models". Favours **precision** (few false positives) over volume of findings.

## Pricing model
Proprietary (Cursor), usage-based (checked 2026-12-08):
- **Usage-based billing**, "no separate Bugbot subscription" (cursor.com/bugbot); no seat price.
- cursor.com/pricing returns a 308 redirect to grok.com/pricing (2026-12-08): the public price grid is not on a Cursor page.

Other terms (cursor.com/blog/may-2026-bugbot-changes, observed 2026-06-17, not re-checked on 2026-12-08):
- A run costs on average ~$1.00–1.50 depending on PR size/complexity; billed per author of a reviewed PR (external contributors included).
- 14-day trial.

## LLM cost
**Included (📦)**: the models (frontier + in-house) are provided by Cursor in the price — no BYOK, no tokens billed separately. The "usage-based" price remains a product charge (per run), not a resale of raw tokens.

## What it's for
A **precision**-oriented AI review pass on GitHub: surfacing real logic bugs with little noise, complementing a more recall-oriented tool (architecture/context).

## Notes
- ⚠️ Ownership: Cursor belongs to SpaceX; product roadmap, pricing and terms under the new owner are a longevity risk to weigh before standardizing on Bugbot. Usage billing makes the monthly cost scale with PR volume.
- Low overlap with other reviewers → good candidate for a multi-tool strategy.

## Source
https://cursor.com/bugbot · https://cursor.com/blog/joining-spacex · https://cursor.com/pricing · https://cursor.com/blog/may-2026-bugbot-changes (per-run figures, checked 2026-06-17) *(verified on 2026-12-08 — cursor.com/bugbot, cursor.com/blog/joining-spacex, cursor.com/pricing)*
