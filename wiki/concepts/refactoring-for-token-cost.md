---
title: "Refactoring to cut an agent's per-change token cost"
type: "Concept"
theme: efficiency-cost
level: 🟡
source_url: https://martinfowler.com/articles/exploring-gen-ai/refactoring-economic-benefit.html
source_title: "The Economic Benefit of Refactoring — Giles Edwards-Alexander (martinfowler.com)"
objectives: [cost-control, code-generation]
---

# Refactoring to cut an agent's per-change token cost

**In one sentence** — in an agent-written codebase, refactoring is a token investment: splitting a monolithic module into small, cohesive files lets a fresh agent read only the files a change needs, and in one measured case cut the input tokens of an identical change by 83%. The cost of the refactoring itself was not measured.

## In detail
- **Method.** On a single agent-written app (Claude Code, some Cursor; the author did not review the code), the data access layer is one Rust file of 17,155 lines. Claude drafts a step-by-step refactoring plan following Fowler's *Refactoring*; after each step, a fresh sub-agent applies the same representative change and the change is discarded. Agents do not learn between runs, which is what makes the repeated measurement possible.
- **Result.** Input tokens per change fall from 159,564 to 27,360 (−132,204). They stay flat while refactorings are local (extract function/class, value constructors) and drop only when the module is split into files and the largest file shrinks; the data access layer's total size barely changes. The saving comes from the agent locating and reading the smallest relevant subset of files, not from less code; the author argues that arbitrary file splitting would not reproduce it.
- **What does not move.** Output tokens stay roughly flat (~1.7k–2.5k per change): the refactoring does not make the change itself smaller. The author notes output tokens cost five times as much as input but are far fewer.
- **Money.** At an assumed $3/MTok input price ("Sonnet 5 pricing" per the author), the per-change saving is 39.7 cents. The value exists only through repetition across many future changes touching that module.
- **Agents as refactorers.** Claude did not pick suitable refactorings unprompted (the app's harness has an explicit refactoring step that never touched this file), applied them through Python scripts calling grep and sed that were confused by indentation, and skipped the most valuable step on the first pass. A human has to direct the refactoring.

## Example
The representative change asks a fresh sub-agent to add an `ItemWatchStore` async trait with three methods (`watch_item`, `unwatch_item`, `watched_items_for_user`) over an `item_watches` Firestore collection, implemented for both the in-memory `FakeStore` and the HTTP-backed `FirestoreStore`, "following existing patterns exactly". The prompt ends by asking the agent to emit a JSON block listing each file read with its character count. Token figures are derived from that self-report.

## Tradeoff / when to use it
- **The investment side is missing.** The author did not count the tokens spent planning and applying the refactoring; he gives only an upper bound of five million tokens for the whole period, including planning twice and designing the experiment. Dividing that bound by the per-change saving gives roughly 38 identical changes to break even. This break-even is derived from an upper bound; the source does not compute it.
- **Weak instrumentation.** Tokens are not measured: the sub-agent self-reports characters read and sent, divided by four. One run per step, on a non-deterministic process the author himself says hides variance. Steps 5/6, 8/9 and 12/13 report identical rows, step 5 rises above baseline (171,251), and most of the drop occurs at the last split. The prose gives ~120 kLoC of Rust while the table's total Rust column reads ~50k.
- **Narrow scope.** One greenfield app, one developer, one module, one small change type. Debugging, larger features and whole-codebase refactoring are open questions in the source.
- **When it pays.** A hot module that agents touch on most changes and that has a stable interface to preserve. Not worth it for code rarely changed. A cheap signal to watch is tokens or files read per change over time.

## See also
- [Comprehension debt](comprehension-debt.md) — the human-side cost of unreviewed agent code that this experiment surfaces from the token side
- [Context engineering](context-engineering.md) — controlling what enters the context window; here code structure does it
- [Code execution with MCP](code-execution-with-mcp.md) — another way to keep bulk data out of the model's context and cut input tokens
- [Behavioral harness: reliability bought with tokens](behavioral-harness-cost-tradeoff.md) — a companion measurement of what a fixed coding task costs in tokens under different setups
- [TDD in the agent loop](tdd-in-the-agent-loop.md) — Böckeler lists the trend of tokens per change among refactoring triggers
