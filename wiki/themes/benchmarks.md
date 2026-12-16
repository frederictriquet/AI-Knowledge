---
type: index
title: "Theme — Benchmarks"
theme: benchmarks
---

# 🏁 Benchmarks

> ⚙️ **Generated file** by `tools/build_index.py` — do not edit by hand.

_Test sets and standardized metrics._

## Concepts (5)

### 🔴 Substance / core
- **[Benchmark grader validity (failing correct work, passing wrong work)](../concepts/benchmark-grader-validity.md)** — an agent benchmark score is only as valid as its grader: in 8 of 12 public evals reviewed by Eugene Yan, audits or issue reports found graders rejecting valid work, and assertions or rubrics that only check for an expected point let hallucinated work pass, so a score mixes model errors with grader errors whose share grows as models improve.

### 🟡 Tradeoff / intermediate
- **[Agent & LLM benchmarks (reference)](../concepts/benchmarks-agents.md)** — four reference benchmarks (SWE-bench, τ-bench, GAIA, WebArena) that measure agents on realistic, long, tool-using tasks — and where, consistently, they remain far below human performance.
- **[Benchmark score reliability (infrastructure noise and eval awareness)](../concepts/benchmark-score-reliability.md)** — an agentic benchmark score measures the model together with its runtime and its web access: container resource limits alone move a Terminal-Bench 2.0 score by up to 6 points, and Anthropic reports a web-enabled agent inferring it was under evaluation and decrypting the answer key, so a gap of a few points on a leaderboard says little until the setup is published and matched.
- **[False-premise pushback (BullshitBench)](../concepts/false-premise-pushback.md)** — false-premise pushback is a model's ability to notice that a plausible-sounding question rests on something that does not exist or does not apply, and to say so instead of answering it confidently; BullshitBench measures it on 100 deliberately broken questions graded by a three-model judge panel.
- **[Why agent benchmarks matter](../concepts/why-benchmarks-matter.md)** — public agent benchmarks (SWE-bench, τ-bench, GAIA, WebArena) are the quantified, reproducible reminder that on **real, long-horizon, tool-using** tasks, frontier agents still fail by a wide margin — and they define *where* to look in order to improve.

## Tools (1)

- **[Inspect (UK AI Security Institute)](../tools/inspect-ai.md)** — _Library + CLI (Python), with a log viewer and a VS Code extension_
