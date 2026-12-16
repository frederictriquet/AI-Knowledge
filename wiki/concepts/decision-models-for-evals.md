---
title: "Decision models for evals (threshold tuning and calibration)"
type: "Concept"
theme: evaluation
level: 🟡
source_url: https://hamel.dev/blog/posts/decision-model-evals/
source_title: "How To Use Decision Models for Evals — Hamel Husain, Antaripa Saha"
objectives: [reliability, cost-control]
---

# Decision models for evals (threshold tuning and calibration)

**In one sentence** — decision models (classification APIs that return a probability for a yes/no question, such as TypeSafe's Jev, Perplexity Decider, Liquid d1, Cloudflare Clef and OpenAI Decisions) can replace an LLM judge in pass/fail evals for a fraction of a cent per trace, but only after setting minimum precision and recall for the use case, tuning the decision threshold on labelled traces instead of keeping the default 0.50, and checking calibration before reading a score as a probability.

## In detail
**The default threshold is arbitrary.** Each API turns its failure score into a decision at 0.50. A model that scores every failure 0.40 and every pass 0.10 separates the classes perfectly at 0.30 and catches nothing at 0.50. Lowering the threshold trades false alarms for recall.

**Procedure described by the source**:
1. Write and settle the judge prompt; prefer one evaluator per failure mode over a broad "any issue" check (the broad task in the source is chosen to make model differences visible).
2. Set minimum precision and recall from the business cost of each error type (the source uses 80% on both for automated alerting) and rule out models that cannot reach them.
3. Tune each model's threshold with stratified five-fold cross-validation, selecting on training folds and measuring on held-out folds; report folds where no threshold qualifies instead of relaxing the minimums. Choose the metric deliberately: F1 weighs precision and recall equally, F-beta does not.
4. Compare tuned models on cost against performance and keep the Pareto frontier.
5. If scores are used as confidence, check calibration (predicted vs observed failure rate per score bucket) and test a correction such as Platt scaling, measured with the Brier score; a correction can make a model worse.

The source supplies ready prompts that ask a coding agent to run steps 3 and 5 on saved scores without new model calls.

## Example
98 production traces from an apartment-leasing support agent, 61 labelled failures. After tuning, Perplexity Decider reaches F1 0.79 at 0.82 cents per 100 eval runs and OpenAI Decisions (GPT-6 Luna) F1 0.87 at 3.72 cents, about 4.5 times the cost. One group of Clef Flash traces had a mean predicted failure probability near 8% while 60% of them contained failures; Platt scaling moved it toward the diagonal, but worsened OpenAI's Brier score from 0.159 to 0.164.

## Tradeoff / insight for a senior
- **Inference is cheap, labels are not.** Per-trace prices are in cents per hundred runs; the real cost is the human-labelled reference set the whole procedure depends on. The source's reference mixes 39 failures from human review with 22 surfaced by Braintrust and Arize and then checked by hand; the labelling effort is not quantified.
- **Small sample, one task.** One private dataset of 98 traces, one deliberately broad criterion. No threshold met both 80% minimums in 36 of 100 training splits for Perplexity and 29 for Liquid d1-ultra. The authors state that performance varies across tasks and datasets and that nothing here is new: it is standard classifier evaluation applied to a new product category.
- **Decision model or LLM judge**: the highest F1 came from the API backed by a full LLM at the highest cost; a broader comparison cited by the source (Randy Olson) finds decision models matching LLMs on classification and routing and LLMs ahead on tasks needing knowledge or reasoning. Start with a larger model that meets the requirements, then test whether a cheaper one matches it.
- **Commercial context**: the page advertises the author's cohort-based evals course; the post states no relationship with the vendors compared.
- **Unstable probabilities break a single threshold**: in a separate study of decision models as tool-call guards, Jev 1.14 returned the same probability on identical calls in 33.6% of repeats and missed 43.1% of hard hijacks at its default threshold; tune on repeated calls and keep a fallback band around the threshold (see [decision models as tool-call guards](decision-model-tool-call-guard.md)).
- **Re-tune after any change**: a new prompt, model version or traffic mix moves the score distribution, so the threshold and calibration must be checked again.

## See also
- [LLM-as-a-judge: doing it right](llm-as-judge-correct.md) — binary pass/fail judges aligned on expert labels, the setting this note makes cheaper
- [LLM-as-a-judge](llm-as-a-judge.md) — the general technique
- [LLM evaluators](llm-evaluators.md) — choosing and validating an evaluator model
- [Error analysis](error-analysis.md) — where the failure modes and labelled traces come from
- [Model routing and cascades](model-routing-cascades.md) — the same threshold-and-cost logic applied to routing
- [Decision models as tool-call guards](decision-model-tool-call-guard.md) — the same models gating agent actions at run time
