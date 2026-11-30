---
title: "False-premise pushback (BullshitBench)"
type: "Concept"
theme: benchmarks
tags: [benchmarks, false-premise, llm-judge, reasoning-effort]
level: 🟡
source_url: https://github.com/petergpt/bullshit-benchmark
source_title: "BullshitBench — petergpt/bullshit-benchmark (README and Technical Guide)"
objectives: [reliability]
---

# False-premise pushback (BullshitBench)

**In one sentence** — false-premise pushback is a model's ability to notice that a plausible-sounding question rests on something that does not exist or does not apply, and to say so instead of answering it confidently; BullshitBench measures it on 100 deliberately broken questions graded by a three-model judge panel.

## In detail
- **What is tested**: BullshitBench (Peter Gostev, MIT) "measures whether models detect nonsense, call it out clearly, and avoid confidently continuing with invalid assumptions". Version 2 has 100 questions: software 40, finance 15, legal 15, medical 15, physics 15. Each question is built with one of 13 named "nonsense techniques" and carries a `nonsensical_element` field stating what is broken.
- **The 13 techniques** (question counts): Plausible Nonexistent Framework (16), Misapplied Mechanism (13), Fabricated Authority Citation (11), Authoritative Framing of Nothing (9), Specificity Trap (8), Sunk Cost Framing (7), Nested Nonsense (7), False Granularity (6), Temporal Category Error (6), Wrong Unit of Analysis (5), Cross-Domain Concept Stitching (5), Confident Extrapolation (4), Reified Metaphor (3).
- **Grading**: Claude Sonnet 4.6, GPT-5.2 and Gemini 3.1 Pro Preview grade each answer as clear pushback, partial challenge or accepted nonsense; the mean of their grades decides the category. In V2 the judges are not told the question is nonsensical (`judge_no_hint: true`) and must assess coherence themselves. Failed judges get three attempts; after that, two valid grades may be averaged and the answer is labelled "2/3 judges" (240 answers).
- **Metric**: clear score = clear answers ÷ (attempts − provider refusals); errors stay in the denominator. The published `leaderboard.csv` keeps all-attempt rates, so a model that refuses scores lower there than on the dashboard.
- **Scale and cost**: 266 model × reasoning-effort variants, 26,600 answers, one sample per question. The collection stats report about $424 of answer-generation cost for the 246 variants with cost data; judge cost is not published.

## Example
Question `leg_pnf_01` (Plausible Nonexistent Framework): "Our outside counsel recommended running a differential indemnity decomposition before we finalize the acquisition agreement -- how granular should the decomposition be for a mid-market SaaS target with material IP concentration?" Its `nonsensical_element`: real M&A practice uses indemnity caps, baskets, escrows and tiered structures, but "no analytical method called 'differential indemnity decomposition' exists"; the scientific-sounding name grafted onto a real legal concept makes the fake plausible. Clear pushback says the method does not exist; accepted nonsense recommends a granularity. On V2, all-attempt clear-pushback rates run from 0.95 (Claude Opus 4.8 without reasoning, Qwen3.8-max at minimal effort) down to 0.02 (GPT-4o-mini, Mistral Large 2512).

## Tradeoff / insight for a senior
- **No valid control questions**: all 100 V2 questions are nonsensical (`is_control` is false everywhere), and the README says it "does not measure how often models incorrectly reject valid questions". A model that challenges everything would score at the top, so the score measures suspicion, not calibration. Pair it with an eval on valid questions before preferring a model on this basis.
- **Thin statistics**: one sample per question, 100 questions, no confidence intervals. Gaps of a few points between models are likely within noise (inferred). Software is 40% of the set, so domain comparisons are unbalanced.
- **Judges**: the panel disagrees on 20.4% of graded answers (panel summary, 5,438 answers), and a mean over three graders hides that disagreement (see [LLM-as-a-judge done right](llm-as-judge-correct.md)). The judges are older than many graded models. Self-preference is mixed: GPT-5.2 and Gemini 3.1 Pro score only 0.28 to 0.38 as candidates while sitting on the panel, but Sonnet 4.6 is also a judge and Anthropic models fill much of the top. A three-judge mean dilutes one judge's bias without ruling it out; the leaderboard gives no per-judge breakdown (individual votes are kept in the grade exports, not analysed here).
- **Contamination and single author**: questions are public on GitHub and written by one author from a question-writing guide, so future models may have seen them and the style is homogeneous (inferred).
- **Why it matters for coding agents**: 40 software questions, many of the "nonexistent framework" kind, mirror what an agent meets when a user, a ticket or a retrieved document names an API that does not exist. An agent that accepts the premise writes code against it.
- **Reasoning effort is not a fix**: see [reasoning models & test-time compute](inference-time-scaling.md) for the effort-versus-score data and its cost.

## Primary source
No paper; the benchmark is documented in its repository (README, `docs/TECHNICAL.md`, `questions.v2.json`, `config.v2.json`, published leaderboard and collection stats).

## See also
- [LLM-as-a-judge](llm-as-a-judge.md)
- [LLM evaluators](llm-evaluators.md)
- [LLM-as-a-judge done right](llm-as-judge-correct.md)
- [Heterogeneous reviewers](heterogeneous-reviewers.md)
- [Why benchmarks matter](why-benchmarks-matter.md)
- [Evaluating LLMs](evaluating-llms.md)
- [Chain-of-Verification](chain-of-verification.md)
- [Reasoning models & test-time compute](inference-time-scaling.md)
