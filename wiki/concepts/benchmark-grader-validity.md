---
title: "Benchmark grader validity (failing correct work, passing wrong work)"
type: "Concept"
theme: benchmarks
level: 🔴
source_url: https://eugeneyan.com/writing/public-evals
source_title: "Lessons from 12 Evals: Where They Break and What to Measure Instead — Eugene Yan"
objectives: [reliability]
---

# Benchmark grader validity (failing correct work, passing wrong work)

**In one sentence** — an agent benchmark score is only as valid as its grader: in 8 of 12 public evals reviewed by Eugene Yan, audits or issue reports found graders rejecting valid work, and assertions or rubrics that only check for an expected point let hallucinated work pass, so a score mixes model errors with grader errors whose share grows as models improve.

## In detail
**Anatomy of an eval task**: an instruction (given once, usually no clarifying questions), an environment (container, VM, simulated apps), a grader (code assertions, an LLM judge on binary rubric items, or both) and an optional human reference. Benchmarks are maintained like software: versioned releases, retired and revised tasks, breaking changes (Terminal Bench drops saturated tasks at each version, so scores do not compare across versions).

**Recurring design choices**: deterministic checks over LLM judges (a judge update can silently re-rank models); outcome over steps (only the final state is graded); all-pass scoring (a task passes only if every check passes, "there is no partial credit for catching most of the issues" per Harvey) versus partial credit; tasks mined for difficulty to slow saturation.

**False negatives (failing correct work)**, the most common defect:
- checks stricter than the instruction or enforcing unstated requirements: a third-party rebuild of 65 Terminal Bench 4.0 tasks found 41 graded on an unstated requirement, and once these were stated and shortcuts closed one model went from 63% to 89%; reviewers found 23 of 113 DeepSWE tasks marking correct solutions as failures, and on v1.1 Epoch AI traced 18 tasks to hidden test files clashing with tests the agent wrote, which penalises agents that verify their own work;
- wrong or non-unique answer keys: on BrowseComp, trainers who solved a question disagreed with the reference on 50 of 367 questions (14%);
- all-pass amplifies both: one flawed check fails the whole task (a Terminal Bench Science run classified 99 of 100 stars correctly and scored zero).

**False positives (passing wrong work)**: rubrics and assertions check that an expected point is present, not that the rest is correct. On Harvey LAB, Artificial Analysis found material hallucinations (wrong party, amount, date) in more than 60% of deliverables that passed every criterion; the judge never sees the matter files. On AutomationBench, 57% of ~9,700 public assertions only check that a message contains or excludes a string, and 94 tasks check for a one- or two-digit number that any date or ID can contain.

**Measured failure modes of the agents themselves**: skipping verification or stopping early, and dropping stated requirements. Models declared success on 72% to 91% of the AutomationBench failures analysed.

**What the author recommends** (partly labelled by him as opinion):
- report reliability with pass^k (a task counts only if all k trials pass) beside the average pass rate: two agents at 70% average can score 70% and 17% over five trials;
- invest in graders, not only harder tasks: audit tasks where several frontier models fail the same check, add negative tests (a do-nothing agent and an adversarial agent must fail), audit passing transcripts for reward hacking;
- read a score as a model-harness pair: on Terminal Bench 2.0 one model scored 57.8% on the neutral Terminus 2 harness and 52.1% on its provider's own harness, another 32.6% vs 19.6%; evaluate candidate models inside your own production harness;
- test multi-turn work: Laban et al. report models scoring 39% lower on average in simulated multi-turn conversations than single-turn.

**Follow-up keynote (NeurIPS 2026 workshop on evals, [Eugene Yan, 2026-12-12](https://eugeneyan.com/speaking/neurips-2026))** — figures the author cites from other teams' studies (linked in the transcript):
- **Judge drift**: one web agent on 300 tasks over 136 live websites scored 61.3% with human graders, 71.8% with a GPT-4o judge and 58.3% with an o4-mini judge (13.5 points below the GPT-4o judge). Every judge model retired by its vendor forces a re-alignment; pin the judge when reporting a score.
- **Run-to-run spread**: LiveMCPBench, run 23 times with the same agent, judge and 95 tasks, ranged from 58% to 77%; the judge rewrote its rubric from the task text at each grading. One run can make a harmless change look like a regression.
- **Average against reliability**: on ThinkingBox (about 500 business tasks, 20 runs each), GPT-5.4 averaged 65% against GPT-6 Astra's 58%, yet passed all 20 runs on 128 tasks against 231: the ranking flips between pass@1 and pass^k.
- **Scope penalty**: on FrontierCode 1.1, Anthropic and Cognition found Claude Opus 5 at higher effort penalised when the model changed more than asked, even with useful changes; Cognition loosened the scope checks in version 2.0.
- **Effort curves as a sanity check**: run each model at each effort level; overlapping curves or scores falling with more effort suggest grader errors, broken tasks or an eval that does not discriminate.
- **Open questions** the author lists: model reliability across repeated runs, rewarding models that need less human review, evals of multi-turn collaboration, better graders, and grading work that people cannot check.

## Example
AutomationBench task: send an email with the counts of ready and not-ready audit items (3 and 4). The grader checks only that the email contains a "3" and a "4", so an email that swaps the two counts passes. The same framework treats "150,000" and "150000.0" as different values and fails correct runs: one assertion style produces both error types.

## Tradeoff / insight for a senior
- **Verifiable tasks measure execution more than judgment.** Making a check fair requires the prompt to state what it tests (DeepSWE's "prompt-verifier bijection"); 83 of 122 Agents' Last Exam v1.1 public instructions use "exact" or "exactly", and FrontierSWE hands the agent a self-check tool tracking the grader. The agent no longer has to scope the problem, which is often the hardest part of real work.
- **Cost per task misleads in both directions.** Leaderboards average cost over passed and failed tasks, so an agent that gives up early looks cheap (on FrontierSWE one model submitted within 8 hours of a 20-hour budget in 169 of 170 trials). The author argues the scarce resource is human review time: when failures are declared as successes, every output needs checking. GDPval (OpenAI's benchmark) is the one quantified case cited: GPT-4o cost about a tenth of GPT-5 per task but was slower than an expert alone once review and redo time were counted. Running these evals is itself expensive: on FrontierSWE most models used 100M to 500M tokens per trial, and the cheapest model above 30% averaged $97 per trial.
- **Evidence quality**: the defect counts come from third-party audits and issue trackers (Epoch AI, Preference Model, Artificial Analysis, Vals AI, GitHub issues) as reported by the author; they are not re-verified here. The "hot takes" section is explicitly partly opinion, and the cost of building a good grader, the central recommendation, is not estimated.
- **Keynote evidence**: the follow-up figures are third-party results as reported by the author, not re-verified here; His "verification tax" (80% at cost 1 against 90% at cost 2) is an illustration, not a measurement.
- **When it matters**: before reading a few-point leaderboard gap, check how the benchmark grades, whether it reports pass^k, and which harness produced the number.

## See also
- [Benchmark score reliability](benchmark-score-reliability.md) — runtime resources and eval awareness, the other confounders of an agentic score
- [Why benchmarks matter](why-benchmarks-matter.md) — what public agent benchmarks are for
- [Agent benchmarks](benchmarks-agents.md) — SWE-bench, τ-bench (origin of pass^k), GAIA, WebArena
- [LLM-as-a-judge: doing it right](llm-as-judge-correct.md) — binary rubric items and judge alignment, the judged half of a grader
- [Error analysis](error-analysis.md) — the practice that exposes both agent and grader failures
- [Behavioral harness cost tradeoff](behavioral-harness-cost-tradeoff.md) — harness effects on cost and consistency
- [LLM-as-a-judge](llm-as-a-judge.md) — judge drift when the judge model changes
- [Safety evaluation design](safety-evaluation-design.md) — grader validation and preregistration applied to safety evals
