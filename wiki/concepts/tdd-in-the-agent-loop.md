---
title: "TDD inside the agent loop"
type: "Concept"
theme: evaluation
level: 🟡
source_url: https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html
source_title: "TDD inside the agent loop - theater or actual value? — Birgitta Böckeler (martinfowler.com)"
objectives: [code-generation, reliability, cost-control]
---

# TDD inside the agent loop

**In one sentence** — telling a coding agent to run red-green-refactor by itself costs several times the tokens and showed no quality gain in a small exploratory eval, where non-TDD solutions were usually ranked higher. Most TDD benefits depend on a human in the loop; the author measures regression-test quality directly with mutation testing instead.

## In detail
- **Three ways to combine TDD and AI**: a human writes the tests; the agent writes a failing test and a human reviews it; or the agent does the whole cycle alone. The source examines only the last, which the author calls by far the most common.
- **Setup.** Sonnet 4.6 solves small, medium and larger greenfield Python business-logic tasks, with and without TDD instructions, all asked for at least 80% coverage. Sonnet 4.6 also judges TDD adherence from the transcripts. Opus 4.8 ranks the solutions blind, using a rubric it writes itself, then reads the transcripts to explain the ranking. 5 batches of 2 TDD + 2 non-TDD runs (1 small, 3 medium, 1 large); one batch adds 2 test-first runs.
- **Results.** On small and medium tasks, Opus ranks the non-TDD pair #1–#2 and TDD #3–#4, except once: after a stronger refactor-and-design-review prompt, one TDD run ranks #1 while its twin on the identical prompt ranks last. On the larger task TDD lands in the middle. Mutation scores show no meaningful difference.
- **Opus's explanation (LLM hypothesis, not a measurement).** Non-TDD and test-first runs design the whole thing upfront (types, edge cases, contracts); TDD runs let design emerge from locally minimal steps locked in by the first test, and behaviour no test covers never gets built.
- **Agents do TDD badly.** All TDD sessions show some of: implementation written first, the red step skipped or faked, code written ahead of the current test. A red test written and checked by the agent proves the agent saw a failure, not that it failed for the right reason.
- **Benefits that do not transfer.** YAGNI restraint (the agent has the full spec and overshoots), design pressure from the friction of specifying usage first, and Beck's "managing fear" are human-centred; the agent feels no friction and needs no reassurance.
- **Cost.** Token factor TDD/non-TDD: 8.50× small, 2.96× medium, 4.89× large. The counter sums input, output, cache reads and cache writes over every turn, so it overstates dollar cost; the author did not track cache hits. TDD prompts also need many iterations to be followed, and the author expects them to be volatile across model releases.

## Example
In a medium task (a four-stage Python pipeline: parse, aggregate, format, validate), one TDD run summed headcount into the dollar TOTAL row and wrote a test asserting that output, enshrining the bug. In another TDD session the tests re-ran the implementation to produce their own "expected" value, the tautology that test-first is supposed to prevent. Both sessions had written their tests first.

## Tradeoff / when to use it
- **Evidence is exploratory.** n=2 per condition per batch; the medium-task rounds 2 and 3 reuse the round-1 non-TDD codebases, so the medium non-TDD side is 2 solutions judged three times. Small greenfield tasks only.
- **Same-vendor judging.** Generator, adherence judge and quality judge are all Anthropic models, and "quality" is left mostly to Opus. Same-family judging can share blind spots; see [LLM-as-a-judge](llm-as-a-judge.md) and [heterogeneous reviewers](heterogeneous-reviewers.md).
- **What the author does instead.** She has stopped asking agents for test-first or TDD, relies on mutation testing to monitor regression-test quality, triggers refactoring through static analysis, modularity reviews and tokens per change, and tries Approved Scenarios (human-frozen functional expectations) for confidence. These are her practice, not results of this eval.
- **When TDD with an agent still makes sense.** When a human writes or reviews the failing test (the first two modes); the human checkpoint is what carries the value. Do not spend prompt effort and tokens enforcing red-green inside an autonomous loop on the basis of human TDD experience alone.

## See also
- [Eval-driven development](eval-driven-development.md) — outcome-based feedback, the alternative the author favours over process instructions
- [Agentic code review](agentic-code-review.md) — where verification effort goes once the agent writes both code and tests
- [LLM-as-a-judge](llm-as-a-judge.md) — the method behind the quality rankings, with its biases
- [Heterogeneous reviewers](heterogeneous-reviewers.md) — why a single-vendor judge is a weak arbiter
- [Behavioral harness: reliability bought with tokens](behavioral-harness-cost-tradeoff.md) — externally sourced tests and contracts as agent feedback, the opposite of agent-written TDD tests
