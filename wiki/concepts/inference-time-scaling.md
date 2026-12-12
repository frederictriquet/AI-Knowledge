---
title: "Reasoning models & test-time compute"
type: "Concept"
theme: reasoning-planning
level: 🔴
source_url: https://arxiv.org/abs/2501.12948
objectives: [cost-control]
---

# Reasoning models & test-time compute

**In one sentence** — gain quality by letting the model "think longer" at inference rather than by growing its weights.

## The idea
The classic scaling axis was the size of the model and of the training data. *Inference-time scaling* shifts the compute budget toward **inference**: the model produces long internal reasoning chains, explores several paths, corrects itself, before answering. Reasoning models (o1/o3 at OpenAI, DeepSeek-R1) are trained by reinforcement to exploit this budget. Snell et al. show that, for a given budget, spending at test-time can outperform a much larger model.

**Reasoning effort as a knob.** Flagship models expose several effort levels rather than a binary reasoning switch ([Controlling Reasoning Effort in LLMs — Sebastian Raschka (Ahead of AI)](https://magazine.sebastianraschka.com/p/controlling-reasoning-effort-in-llms)). In the open-weight gpt-oss the level is a system-prompt line ("Reasoning effort: low/medium/high"); Raschka presumes GPT-5.x works similarly but calls this an educated guess, since OpenAI does not disclose it. The label works only because post-training ties it to output length: a length penalty in RLVR conditioned on the requested effort (Inkling uses a continuous 0–1 value), SFT on effort-labelled targets, or per-effort specialists distilled into one checkpoint (DeepSeek V4: three modes; Kimi K3: nine specialists across three domains). Adding the same prompt line to another model does not reproduce the behaviour. Kimi reports that alternating budgeted and unconstrained RL ("Toggle") cuts generated tokens by about 25–30% with little change in benchmark performance (vendor-reported). Model size and effort are two separate axes: on Artificial Analysis curves a smaller model at higher effort sometimes reaches the score of a larger one at lower effort. The curves plot API cost, so the comparison depends on pricing, and their shape is benchmark-specific.

## Example
DeepSeek-R1-Zero, trained by pure RL without SFT, sees its pass@1 on AIME 2024 climb from 15.6% to 71.0% over training (86.7% with majority vote over 64 samples, on par with o1-0912). The length of the reasoning chains grows spontaneously from a few hundred to several thousand tokens, and an "aha moment" emerges: mid-solution the model interrupts itself with "Wait, wait. Wait. That's an aha moment" before re-evaluating its approach. The final DeepSeek-R1 reaches 97.3% on MATH-500 and a Codeforces rating of 2,029 (top 3.7% of humans).

## Tradeoff / when to use it
Valuable on deep-reasoning tasks (math, code, planning) where a correct answer is worth the overhead. Drawback: **far higher latency and cost per request**, verbose output, small gains on simple tasks. Reasoning models represent an evolution subsequent to classic prompting approaches.

## When more thinking does not help
Longer reasoning is not monotonic. Gema et al. (2025) build tasks where extending reasoning length lowers accuracy, and name five failure modes: Claude models get more distracted by irrelevant information, OpenAI o-series models overfit to the problem framing, models drift from reasonable priors to spurious correlations, all models lose focus on complex deduction, and longer reasoning can amplify concerning behaviours. BullshitBench's published V2 data (see [false-premise pushback](false-premise-pushback.md)) points the same way on detecting nonsensical questions: more effort brings no gain on average. Across 114 models graded at two or more effort levels, the highest effort scores lower than the lowest in 61 cases and higher in 50, with a median change of −1 point (computed here from the published `leaderboard.csv`, all-attempt clear-pushback rates). Qwen3.8-max falls from 0.95 at minimal effort to 0.27 at max; Gemini 4 Hydrogen rises from 0.62 at low to 0.90 at xhigh. Cost moves the other way: from the published collection stats, Claude Opus 5.5 costs $2.01 for the 100 questions at low effort (about 130 reasoning tokens per answer) and $28.27 at max (about 13,000), for the same score (0.63 vs 0.62); Qwen3.8-max goes from $0.52 to $3.75 while losing 68 points. Measure effort level per task instead of assuming that the maximum is the safe default.
Raschka reads vendor curves as effort tracking token use and token use tracking accuracy, with gains saturating at the top level and larger budgets becoming uneconomical. That is a milder claim than the task-level reversals above: his curves show diminishing average returns, while Gema et al. and BullshitBench show losses on specific tasks. Automatic effort selection is not a fix yet: Raschka judges GPT-5's Auto mode "probably more miss than hit" and can no longer find it in the UI; he expects a harness or router to pick effort from the task state, with a user override ([model routing](model-routing-cascades.md)).

## Primary source
OpenAI, 2024, *o1* (product announcement); DeepSeek-AI, 2025, *DeepSeek-R1*, arXiv:2501.12948 *(arXiv verified — HTTP 200 + title)*; Snell et al., 2024, *Scaling LLM Test-Time Compute Optimally*, arXiv:2408.03314 *(arXiv verified — HTTP 200 + title)*. Gema et al., 2025, *Inverse Scaling in Test-Time Compute*, arXiv:2507.14417 *(arXiv verified — API title match)*.

## See also
- [process-reward-models](process-reward-models.md)
- [react](react.md)
- [false-premise-pushback](false-premise-pushback.md)
- [model-routing-cascades](model-routing-cascades.md) — choosing model size and effort per request
- [test-time-compute-thinking](test-time-compute-thinking.md) — thinking budgets on the API side
