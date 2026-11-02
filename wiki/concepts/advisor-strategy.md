---
title: "Advisor strategy (executor escalates to a stronger advisor)"
type: "Concept"
theme: efficiency-cost
level: 🟡
source_url: https://claude.com/blog/the-advisor-strategy
source_title: "The advisor strategy: Give agents an intelligence boost — Anthropic"
objectives: [cost-control]
---

# Advisor strategy (executor escalates to a stronger advisor)

**In one sentence** — a cheaper **executor** model (Sonnet, Haiku) runs the whole agentic task and, when *it* judges a decision too hard, consults a stronger **advisor** model (Opus) that reads the transcript, calls no tools and returns only a plan, a correction or a stop signal — frontier reasoning is paid for only at decision points, while the bulk of tokens is generated at executor rates.

## The idea
- **Inverse of orchestrator → workers.** No decomposition, no worker pool, no orchestration logic: the small model drives end to end and escalates; the big model never acts, never produces user-facing output.
- **Executor-initiated escalation**, unlike a [cascade](model-routing-cascades.md) where a judge decides after a cheap attempt, or a router that decides upfront. The advisor *advises*, it does not *answer*.
- **API form** (Claude Platform, beta `advisor-tool-2026-03-01`): a server-side tool `advisor_20260301` in the executor's `tools`. The executor emits a call with an **empty input**; the server runs a separate advisor inference on the **full transcript** (system prompt, tool definitions, prior turns, tool results) under its own system prompt, without tools or context management, drops its thinking and injects the advice — all inside one `/v1/messages` request. The launch blog speaks of "curated context"; the docs describe the full transcript.
- **Cost mechanics**: advisor tokens are billed at the advisor's rates and reported separately (`usage.iterations`). Typical advisor output is 400–700 text tokens (1,400–1,800 with thinking), but the **input is the whole transcript on every call**. Controls: `max_uses` (per request, *not* per conversation — conversation budgets must be counted client-side), `max_tokens` on the tool (hard cap, min 1,024; the top-level `max_tokens` and task budgets do **not** bound the advisor), and advisor-side `caching`, which only breaks even from ~3 calls per conversation.

## Example
Capping advisor output, measured by Anthropic on a hard reasoning benchmark (n = 40 per configuration): unset → ~4,200–5,900 output tokens per call; `max_tokens: 2048` → ~630–840 with ~0% truncation and no detectable quality loss (≈ 7× less); `1024` → ~370–480 but ~10% of calls truncated. Accuracy differences stayed within noise at that sample size. Hard tasks make the advisor far more verbose than the "typical" figure — the cap, not the prompt, is what bounds spend.

## Tradeoff / when to use it
- **Vendor figures, under asymmetric conditions.** Sonnet 4.6 + Opus 4.6 advisor: +2.7 points on SWE-bench Multilingual and −11.9% cost per task — but the solo Sonnet arm used adaptive thinking while the advisor arm had thinking off plus a suggested system prompt. Haiku + Opus advisor more than doubles Haiku on BrowseComp yet **trails Sonnet solo by 29%** in score, at 85% lower cost: a cost-tier option, not "near-Sonnet quality". All runs are Anthropic's own.
- **The benefit shrinks as the executor approaches the advisor** (docs). Poor fit for single-turn Q&A (nothing to plan) and for workloads where every turn needs the big model.
- **Call timing is the lever and is fragile**: executors under-call on coding without a steering prompt; the useful calls are an early one (after a few exploratory reads) and a late one (after writes and test output). Nudges help Haiku (~+7 points) but do nothing on Sonnet and slightly hurt Opus; an early nudge can trigger a low-context call that displaces a better-timed one.
- **Auditability**: the newest advisor models return the advice **encrypted** (`advisor_redacted_result`) — the executor reads it, your logs cannot. Debugging "why did the agent do that" loses a link.
- **Same-family review**: an Opus advisor on a Sonnet executor shares training lineage; for review rather than planning, [heterogeneous reviewers](heterogeneous-reviewers.md) catch more.
- **Imitations do not inherit the cost profile.** Prompt-level "advisor" skills that spawn a fresh sub-agent on the big model (e.g. `aivsomkar/advisor-strategy-skill` for Claude Code) let the advisor read files, write full code and run without any cap — a full big-model agent loop per consultation, with broad auto-triggers. The −11.9% does not transfer; measure before adopting.

## See also
- [Model routing & cascades](model-routing-cascades.md) — the other "pay for the big model only when needed" family (router decides upfront, judge decides after)
- [Orchestration types](orchestration-types.md) — the advisor is a weak leader with an on-call expert, outside the classic leader/worker split
- [Heterogeneous reviewers](heterogeneous-reviewers.md) — why a different model family is a better second opinion than a bigger sibling
- [Reasoning models & test-time compute](inference-time-scaling.md) — the other way to buy intelligence at inference time
- [Deep agents](deep-agents.md) — sub-agent harnesses, the pattern the advisor deliberately avoids
