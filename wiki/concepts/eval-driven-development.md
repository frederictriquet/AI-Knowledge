---
title: "Eval-driven development"
type: "Concept"
theme: evaluation
level: 🔴
source_url: https://hamel.dev/blog/posts/evals/
source_title: "Your AI Product Needs Evals"
objectives: [code-generation, reliability, production]
---

# Eval-driven development

**In one sentence** — Building an evaluation system specific to your domain is the foundation of an AI product: it creates the data → evals → improvement flywheel and unlocks everything else.

## What the source says
Hamel observes that failing LLM products share one root cause: "a failure to create robust evaluation systems". Success depends on iteration speed, which rests on three capabilities: evaluating quality (tests), debugging (logging & inspecting data), and changing the system (prompt eng, fine-tuning, code); many do only the third and stay at the demo stage. He describes three evaluation levels of increasing cost: Level 1, unit tests as assertions (pytest-style), fast and run on every code change; Level 2, human & model eval relying on trace logging and an LLM-as-judge aligned with a human; Level 3, A/B testing reserved for mature products. He rejects generic evaluation frameworks: "Don't rely on generic evaluation frameworks… create an evaluation system specific to your problem." The same eval system then serves for free in debugging and fine-tuning (data synthesis & curation).

[Demystifying evals for AI agents — Anthropic](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) applies the same discipline to agents and names it eval-driven development: write evals for planned capabilities before the agent can meet them. It separates two suites. **Capability evals** start at a low pass rate on tasks the agent struggles with (consistent with Hamel's "good test" signal above); **regression evals** should sit near 100%, and capability tasks that reach high pass rates "graduate" into the regression suite. To start, "20-50 simple tasks drawn from real failures" suffice, because early changes have large effects; Anthropic presents this as a heuristic, without measurement. Two sanity checks: "with frontier models, a 0% pass rate across many trials (i.e. 0% pass@100) is most often a signal of a broken task", so each task needs a reference solution that passes all graders; and a suite at 100% only tracks regressions, giving no signal for improvement (saturation). The code review startup Qodo, per Anthropic, underrated Opus 4.5 because its one-shot evals missed gains on longer tasks. Consistency across trials (pass^k) is covered in [benchmarks-agents](benchmarks-agents.md) and [why-benchmarks-matter](why-benchmarks-matter.md). Anthropic sells the models these evals measure.

## Example
At Rechat, the "Listing Finder" feature of the Lucy assistant breaks down into scenarios testable by assertions. On "Find properties with more than 3 bedrooms under $2M in San Jose", the LLM produces a CRM query and the assertion checks the number of results: `len(listing_array) == 1` (a single match), `> 1` (several), `== 0` (none). Added to that are generic cross-cutting tests, like a regex ensuring no internal UUID leaks into the response. Rechat maintains hundreds of these unit tests, updated with every new failure mode observed. Sign of a good test: the model struggles to pass it — those are the cases to fix next via fine-tuning.

## Why it matters
Hamel lays out a complete, tiered approach (assertions → human/model eval → A/B testing) and insists on the business specificity of evals: write evaluations suited to the domain, don't rely only on generic frameworks.

## Takeaways
- Invest in evals first, not only in prompting/fine-tuning.
- Level 1: write many assertions scoped per feature/scenario, run in CI.
- Level 2: log traces, look at them, align the LLM-as-judge with a human (measure precision/recall, not raw agreement if imbalanced).
- Level 3: A/B testing only when the product is mature.
- Reuse the eval infrastructure for debugging and data curation/fine-tuning.
- Keep a capability suite (low pass rate, room to climb) and a regression suite (near 100%); seed with 20–50 tasks from real failures; treat 0% pass@100 as a broken task until a reference solution proves otherwise; retire saturated evals (Anthropic).

## See also
- [Trajectory evaluation](trajectory-evaluation.md)
- [LLM-as-a-judge](llm-as-a-judge.md)
- [Evaluator-optimizer pattern](workflow-patterns.md)
- [Agent benchmarks](benchmarks-agents.md) — pass^k and consistency across trials
- [Why benchmarks matter](why-benchmarks-matter.md) — reliability over one-off success
- [full post](https://hamel.dev/blog/posts/evals/)
