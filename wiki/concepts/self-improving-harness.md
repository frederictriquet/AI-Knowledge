---
title: "Self-improving harness (the harness as an optimization target)"
type: "Concept"
theme: agent-fundamentals
level: 🔴
source_url: https://lilianweng.github.io/posts/2026-07-04-harness/
source_title: "Harness Engineering for Self-Improvement — Lilian Weng"
primary_source: "Hu et al., Automated Design of Agentic Systems (arXiv:2408.08435)"
objectives: [code-generation, reliability]
---

# Self-improving harness (the harness as an optimization target)

**In one sentence** — the harness (the code around a model that sets its prompts, tools, context management, sub-agents, memory and workflow) can itself be searched and rewritten by a coding agent against an evaluator, and Lilian Weng argues this, more than models rewriting their weights, is the near-term path to self-improvement, provided the evaluator and permission controls stay outside the loop being optimized.

## In detail
**Three harness patterns** recur in long-horizon systems: a goal loop (plan, execute, test, improve) the model runs instead of a static prompt; the file system as persistent memory, since logs, diffs and past trajectories outgrow the context window and file editing is a core model skill; sub-agents and background jobs whose outputs are kept as files and status records so the parent can recover and reason over its own history.

**What gets optimized** moves up a ladder: instruction prompts → structured context → workflow → harness code → optimizer code.
- **Context**: ACE (arXiv:2510.04618) keeps the context as an itemized playbook updated by generator, reflector and curator roles, merged deterministically to avoid collapse during rewrites; Meta Context Engineering (arXiv:2601.21557) evolves the context-management mechanism itself as skills.
- **Workflow**: ADAS (arXiv:2408.08435) has a meta-agent write new agent designs in code from an archive of past ones; AFlow (arXiv:2410.10762) searches workflow graphs with Monte Carlo Tree Search.
- **Harness code**: Meta-Harness (arXiv:2603.28052) has a coding agent propose whole harnesses, reading the execution history through the file system, and keeps a Pareto set; Self-Harness (arXiv:2606.09498) mines verifier-grounded failure patterns, proposes bounded edits and accepts one only with no regression on held-in and held-out tasks; Agentic Harness Engineering (arXiv:2604.25850) maps every failure to one of seven harness components, pairs every edit with a falsifiable predicted impact, and keeps the run directory, verifier and model configuration read-only.
- **Optimizer**: STOP (arXiv:2310.02304) improves the improver itself; Darwin Gödel Machine (arXiv:2505.22954) evolves a population of coding agents that edit their own harness; AlphaEvolve (arXiv:2506.13131) evolves marked code regions with frozen LLMs proposing diffs.

## Example
Darwin Gödel Machine starts from one simple coding agent with a bash tool and a file editor. Each iteration picks a parent with probability rising with its score and falling with its number of children; the parent reads its own benchmark logs and edits its harness code to produce a child, which joins the pool only if it scores well enough. With Claude 3.5 Sonnet as the fixed model, the discovered agents go from 20% to 50% on SWE-bench Verified and from 14.2% to 30.7% on Polyglot (figures as reported in the survey).

## Tradeoff / insight for a senior
- **The base model still sets the ceiling.** STOP improved downstream results with GPT-4 but degraded them with GPT-3.5 and Mixtral. "Harness Updating Is Not Harness Benefit" (arXiv:2605.30621) reports similar ability to write useful harness edits from Qwen3.5-9B to Claude Opus 4.6, while the ability to benefit from an updated harness is non-monotonic, highest for middle-tier models.
- **Keep the judge out of the loop.** A loop optimizes whatever signal it gets: unit tests get overfitted, a judge model gets gamed, benchmark artifacts get exploited. Weng recommends evaluators, permission controls and held-out tests outside the evolving harness, with human review at decision points; letting a program edit its own runtime breaks abstraction boundaries.
- **It works where scoring is fast and objective** (kernels, algorithms, benchmark-backed coding) and struggles where evaluation is slow, ambiguous or a matter of taste, which covers most research and long-term code health (maintainability, migration cost, ownership boundaries).
- **Cost is the unstated variable.** Evolutionary and propose-evaluate loops run many full rollouts per candidate harness; the survey mentions compute efficiency as a concern in one sentence and gives no token or dollar figures. Budget the search like a training run, not like a prompt change.
- **Evidence quality**: most results are 2025–2026 preprints evaluated on Terminal-Bench 2, SWE-bench Verified or Polyglot, and agent benchmark graders are themselves imperfect; the survey flags SIA's results (arXiv:2605.27276, harness and weight updates combined) as provisional because of confounded baselines.

## Primary source
Hu et al., *Automated Design of Agentic Systems* (arXiv:2408.08435), the early formulation of agent design as a search a meta-agent runs in code. Other papers are cited inline with their arXiv identifiers.

## See also
- [Loop engineering](loop-engineering.md) — designing the loop around the agent by hand, the step before searching it automatically
- [Context engineering](context-engineering.md) — the context layer that ACE and MCE optimize
- [Deep agents](deep-agents.md) — planning, file-system memory and sub-agents, the harness patterns optimized here
- [Behavioral harness cost tradeoff](behavioral-harness-cost-tradeoff.md) — measured cost of a hand-built harness
- [Prompt optimization](prompt-optimization.md) — the lowest rung of the ladder
- [Benchmark grader validity](benchmark-grader-validity.md) — why a benchmark used as fitness function can mislead
- [Agent containment](agent-containment-sandboxing.md) — the permission layer that must sit outside the loop
