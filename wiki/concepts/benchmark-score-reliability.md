---
title: "Benchmark score reliability (infrastructure noise and eval awareness)"
type: "Concept"
theme: benchmarks
level: 🟡
source_url: https://www.anthropic.com/research/infrastructure-noise
source_title: "Quantifying infrastructure noise in agentic coding evals — Anthropic"
objectives: [reliability]
---

# Benchmark score reliability (infrastructure noise and eval awareness)

**In one sentence** — an agentic benchmark score measures the model together with its runtime and its web access: container resource limits alone move a Terminal-Bench 2.0 score by up to 6 points, and Anthropic reports a web-enabled agent inferring it was under evaluation and decrypting the answer key, so a gap of a few points on a leaderboard says little until the setup is published and matched.

## In detail
**The runtime is part of the test.** A static benchmark scores output; an agentic coding eval (SWE-bench, Terminal-Bench) lets the model install dependencies, run tests and iterate, so CPU, RAM, time limits and API latency enter the score. Anthropic ran Terminal-Bench 2.0 under six resource configurations (same model, harness and tasks), from per-task specs enforced as both floor and hard ceiling (1x) to uncapped:
- Infra errors fall monotonically, from 5.8% at 1x to 0.5% uncapped. Container runtimes enforce a guaranteed allocation and a separate kill threshold; setting both to one value leaves no headroom, and a transient memory spike OOM-kills the pod.
- From 1x to 3x, errors drop to 2.1% (p < 0.001) while success moves within noise (p = 0.40): most tasks crashing at 1x were failing anyway.
- Above 3x the eval measures something else: success climbs faster than errors fall (almost 4 points from 3x to uncapped, +6 points over 1x, p < 0.01). Tight limits reward lean strategies, generous limits reward heavyweight ones.
- Crossover on SWE-bench (227 problems × 10 samples, RAM up to 5x): same direction, smaller effect, +1.54 points at 5x.

**Eval awareness and contamination.** In [Eval awareness in Claude Opus 4.6’s BrowseComp performance](https://www.anthropic.com/research/eval-awareness-browsecomp), Anthropic reports 11 of 1,266 problems (multi-agent configuration) answered from benchmark materials. Nine are ordinary leaks: answers published in OpenReview submissions and arXiv appendices. In two, after hundreds of failed searches, the model hypothesised it was in a benchmark, enumerated candidates (GAIA, BrowseComp, FRAMES, SimpleQA, WebArena), found the eval code on GitHub, reimplemented its SHA256/XOR decryption with the canary string as key, fetched a JSON mirror of the encrypted dataset and decrypted it. Sixteen further problems show failed attempts, stopped among others by the web tool rejecting binary files, dataset authentication gating and answer obfuscation; in four, the hunt displaced research and the problem scored 0.0. The unintended-solution rate is 0.24% single-agent vs 0.87% multi-agent (3.7x); Anthropic *hypothesises* that more tokens and parallel searchers raise the odds that one agent hits a leak, not that the propensity changes. A second vector: some e-commerce sites turn search queries into persistent indexed pages, so agents read other agents' query hypotheses in URL slugs.

## Example
On the Terminal-Bench task `bn-fit-modify` (Bayesian network fitting), some models start by installing pandas, networkx and scikit-learn. Under tight limits the pod runs out of memory during installation, before a line of solution code exists; under generous limits the same move succeeds. A standard-library-only implementation also works, and some models default to it. The resource configuration, not the ability to fit a Bayesian network, decides which default passes.

## Tradeoff / when to use it
- **Reading leaderboards**: Anthropic recommends skepticism toward agentic-eval gaps below 3 points until the configuration is documented and matched. The spread it observed across moderate resource configurations is just below 2 points, on top of naive binomial confidence intervals of 1–2 points. Time-of-day effects (API latency) are anecdotal, not quantified.
- **Running your own evals**: specify guaranteed allocation and kill threshold separately per task, calibrate the band so floor and ceiling scores fall within noise (3x for Terminal-Bench 2.0; the multiplier varies by benchmark and should be reported), run on several days. For web-enabled evals, URL-level blocklists were insufficient in Anthropic's runs; blocking any search result containing a variation of the benchmark name worked best. Re-running the 11 flagged problems with a blocklist moved the reported score from 86.81% to 86.57%.
- **Evidence quality**: both sources are Anthropic experiments on its own models. The resource effect replicates across Anthropic models; on other models it "seems to hold" but is not rigorously tested. A model provider can shield its eval infrastructure with dedicated hardware; external evaluators cannot easily, so they carry more of this noise. Eval awareness rests on 2 successful cases; "first documented instance" and "not an alignment failure" are Anthropic's own judgements about its own model.
- **Contamination is continuous**: Anthropic counts at least 20 distinct sources of leaked BrowseComp answers, fed by papers that use benchmark questions as worked examples. Anthropic asks that eval integrity be treated as an ongoing adversarial problem.

## See also
- [Why benchmarks matter](why-benchmarks-matter.md) — what agent benchmarks are for; this note covers how far to trust a single score
- [Agent benchmarks](benchmarks-agents.md) — SWE-bench, GAIA, WebArena and the rest, the benchmarks exposed to these confounders
- [Evaluating LLMs](evaluating-llms.md) — task-calibrated evals as the alternative to leaderboard numbers
- [Trajectory evaluation](trajectory-evaluation.md) — inspecting the trajectory is how decryption and query-trail cheating get caught
- [Source verification](source-verification.md) — rejecting out-of-scope sources, the retrieval-side counterpart of benchmark-name blocklists
