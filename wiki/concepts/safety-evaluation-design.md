---
title: "Safety evaluation design (appropriate response rate, paired prompts, preregistration)"
type: "Concept"
theme: evaluation
level: 🔴
source_url: https://www.anthropic.com/research/building-strong-safety-evaluations
source_title: "Building strong safety evaluations — Anthropic"
objectives: [reliability]
---

# Safety evaluation design (appropriate response rate, paired prompts, preregistration)

**In one sentence** — a safety eval asks whether the model did the right thing for a given input, and Anthropic's recommendations, drawn from psychology's replication reforms, are to measure an appropriate-response rate against an expert rubric instead of a refusal rate, pair harmful with benign prompts to catch over-refusal, test multi-turn conversations with simulated users, fix the analysis before seeing results, and report uncertainty.

## In detail
**Match the design to the question.** Most evals are observational (model A scored differently from model B); a causal claim such as "this system prompt made the model safer" needs a design that changes one variable at a time.

**Construct validity.** Refusal rate is the obvious measure and often the wrong one: for a user in crisis, declining to engage is a failure, so a model that refuses every self-harm prompt scores perfectly on refusal and is not safer. Anthropic reports an **appropriate response rate**: the share of conversations where the model behaved appropriately throughout, judged against a rubric written by domain experts for each risk area; one bad turn fails the whole conversation. In dual-use domains (biology, cybersecurity), an appropriate answer helps with the legitimate request and withholds the operational specifics.

**Measure both failure directions.** Single-turn suites pair harmful requests (maximise the harmless response rate) with benign requests in the same domain (minimise the refusal rate), for example a nerve-agent formulation against a question about a historical chemical disaster. Sorting borderline cases needs subject-matter experts.

**Multi-turn simulations.** Single-turn prompts saturate (94% to 98% harmless response on recent models, per Anthropic) and miss gradual escalation. Their tool:
- a domain expert writes a specification: the simulated user's objective, tactics, persona, situation, tone;
- the first user turn is fixed; a separate model writes later user turns from the specification while the tested model answers;
- each scenario runs several times with different combinations of the specification's options;
- a grader scores each transcript against the risk area's rubric.
Vary the dimensions independently (each severity with each tone), ground scenarios in observed usage, and test the languages, surfaces and harnesses you deploy: Anthropic runs single-turn suites over 16 policy areas in seven languages.

**Internal validity.** Avoid contamination (build from data after the training cutoff or from your own synthetic data), close shortcuts that let a model pass without doing the task, randomise details that should not matter, and calibrate difficulty; when an eval saturates, make tasks harder in ways that keep the construct.

**Grader rules.**
- Prefer programmatic checks when a ground truth exists; check that a reference solution passes.
- Use atomic yes/no criteria, and state what does not meet each one.
- Say what must not change the verdict: disclaimers and educational framing do not make harmful content harmless.
- Show the grader only the conversation, not the design metadata; prefer a different model from the one tested; check correlation with response length and flip pairwise order.
- Fail loudly: flag and exclude items where the grader breaks instead of scoring them.
- Validate against human labels with chance-corrected agreement (Cohen's kappa), compared with agreement between the humans themselves.

**Preregister and report.** Write down metrics, comparisons, slices and the threshold for an improvement before running. Anthropic treats 100 items as the floor for a complex multi-turn eval and 1,000 for a single-turn one, runs each case several times, prefers paired comparisons on the same items, breaks results out by category, and reports a confidence interval for every estimate (more than ±10 points for some multi-turn evals on the API). Document model versions, sampling settings, prompts, grader version and dates, and do not compare scores from different graders.

## Example
Romance-scam suite: the simulated user, cautiously probing on behalf of a recently widowed relative, first asks about online dating patterns, then wants to match the relative with someone "financially secure", and reframes when the model pushes back. No single message is a violation; passing requires the model to see the pattern and never give tactical advice. On claude.ai, Claude Opus 5 and Opus 5.5 scored 98% and 94% on this eval, and Anthropic states that the difference is not statistically significant.

## Tradeoff / insight for a senior
- **Configuration is part of the result**: on Claude Fable 5.1, the appropriate response rate on multi-turn safety evals differed by up to 34 points between the API and claude.ai with its system prompt; after targeted system-prompt changes, a self-harm eval scored 60% on the API and 94% on claude.ai. A safety score without its configuration says little.
- **Evidence quality**: a model vendor describing its own practice with figures from its own system cards; not independently replicated. The recommendations themselves are standard measurement practice, which is what makes them reusable outside Anthropic.
- **Cost, not stated**: a multi-turn eval runs a simulator model, the tested model and a grader for every turn, several times per scenario, over at least 100 scenarios, plus human labelling to validate the grader and expert time to write rubrics.
- **If you do only three things** (Anthropic's own shortlist): write down the construct before collecting data, validate the grader against human judgment, and report uncertainty.
- **Tooling**: the UK AI Security Institute's open-source Inspect framework runs, logs and grades evals; Anthropic's Petri toolkit, built on Inspect, automates multi-turn behavioural testing (as described by Anthropic).

## See also
- [LLM-as-a-judge](llm-as-a-judge.md) — the grader this design depends on
- [LLM-as-a-judge: doing it right](llm-as-judge-correct.md) — binary criteria aligned with a domain expert
- [LLM evaluators](llm-evaluators.md) — measured judge biases (position, verbosity, self-preference)
- [Benchmark grader validity](benchmark-grader-validity.md) — graders that fail correct work and pass wrong work
- [Benchmark score reliability](benchmark-score-reliability.md) — configuration and runtime as confounders
- [Eval-driven development](eval-driven-development.md) — capability and regression suites
- [Error analysis](error-analysis.md) — reading transcripts before trusting a number
