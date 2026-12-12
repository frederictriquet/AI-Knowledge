---
title: "Evaluating LLMs (task-specific evals)"
type: "Concept"
theme: evaluation
level: 🔴
source_url: https://eugeneyan.com/writing/evals/
source_title: "Task-Specific LLM Evals that Do & Don't Work"
objectives: [reliability]
---

# Evaluating LLMs (task-specific evals)

**In one sentence** — Off-the-shelf evals correlate poorly with application performance; Eugene proposes concrete evals, calibrated per task (classification, summarization, translation, toxicity), without ever giving up human evaluation.

## What the source says
The actual post is "Task-Specific LLM Evals that Do & Don't Work": most generic evals are neither discriminating nor correlated with production performance. Eugene details evals that work per task — **classification/extraction** (recall, precision, ROC-AUC, PR-AUC, distribution separation), **summarization** (Kryscinski's four dimensions: factual consistency via NLI, relevance, fluency, coherence; reference-based evals like ROUGE work poorly), **translation** (statistical and learned evals, reference-based and reference-free, leaning on WMT), and **toxicity** (RealToxicityPrompts, BOLD, Perspective API at threshold p ≥ 0.5). He insists: **human evaluation remains the gold standard** for complex tasks and most automatic evals ultimately rest on human annotations. Finally, you must **calibrate the evaluation bar to the risk level**: aiming for near-perfection everywhere is unrealistic — the typical factual-inconsistency rate stays at 5-10% even after RAG and good prompting.

[Understanding the 4 Main Approaches to LLM Evaluation (From Scratch) — Sebastian Raschka (Ahead of AI)](https://magazine.sebastianraschka.com/p/llm-evaluation-4-approaches) works one level up, at model selection and model development rather than application behaviour, and sorts the evals found in papers and model cards into four families. Multiple choice (MMLU: 57 subjects, about 16,000 questions, scored by accuracy) is cheap, standardized and reproducible, but measures knowledge recall only: a low score flags knowledge gaps, a high score does not imply practical usefulness. Verifiers extract a free-form answer and check it against ground truth, possibly with a code interpreter or calculator; they are objective but restricted to verifiable domains (math, code), and outcome-only verifiers ignore reasoning quality. Arena leaderboards (LM Arena, pairwise human votes aggregated by Elo, replaced there by a Bradley–Terry fit that yields confidence intervals and removes vote-order effects) capture preference, not correctness; they are skewed by voter demographics, prompt selection and style, can be gamed, and give no fast feedback during development. LLM judges scale and accept free-form answers but inherit the judge's biases, depend on the judge model and rubric, and lack the reproducibility of fixed benchmarks. Raschka's conclusion: no single method suffices; combine several, use public benchmarks as a sanity check, and end on the target domain with your own proprietary data, the only data you can be reasonably confident the model has not seen in training.
## Example
Voiceflow monitors its intent classification with an eval harness: migrating from `gpt-3.5-turbo-0301` (deprecated) to `gpt-3.5-turbo-1106`, the harness detects a 10% performance drop that would have gone unnoticed without measurement. On the summarization side, an NLI model (document = premise, summary = hypothesis, drop the neutral then softmax over entailment/contradiction) fine-tuned on a few thousand FIB/USB samples raises the ROC-AUC of factual-inconsistency detection from 0.56 (near-random) to 0.85.

## Why it matters
Eugene brings **per-task business rigor**: which metrics to use, which fail (ROUGE for abstractive summarization), the use of NLI for consistency, active learning to enrich labels, and the pragmatism of calibrating the threshold to the real risk.

## Key points
- Off-the-shelf evals often fail: poorly discriminating.
- Classification: ROC-AUC, PR-AUC, distribution separation.
- Summarization: consistency (NLI), relevance, length — not ROUGE alone.
- Human evaluation stays indispensable and underpins automatic evals.
- Calibrate the bar to the risk; ~5-10% residual factual inconsistency.
- Model-level evals come in four families (multiple choice, verifiers, arena leaderboards, LLM judges), each blind to something; finish on proprietary in-domain data, the only data the model is unlikely to have seen in training (Raschka).

## See also
- [Trajectory evaluation](trajectory-evaluation.md)
- [Why benchmarks matter](why-benchmarks-matter.md)
- [Error analysis](error-analysis.md)
- [LLM-as-a-judge](llm-as-a-judge.md) — the fourth family, its biases and calibration
- [Process reward models](process-reward-models.md) — step-level scoring between verifiers and judges
- [Benchmark score reliability](benchmark-score-reliability.md) — how far a published benchmark score can be trusted
- [full post](https://eugeneyan.com/writing/evals/)
