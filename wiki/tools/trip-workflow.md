---
tool: "TRIP-workflow"
title: "TRIP-workflow"
themes: [frameworks-tooling, multi-agent, efficiency-cost]
type: "Skills pack / dev workflow (SKILL.md) for AI coding agents"
url: https://github.com/PiLastDigit/TRIP-workflow
pricing_model: "Free / source-available — ⚠️ MIT claimed (badge) but no LICENSE file"
llm_cost: "🟢 drives your existing coding agents (Claude Code + Codex CLI); takes no key of its own"
family: "Workflow, methodology & spec-driven development"
objectives: [code-generation]
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Deliberately minimal 3-command dev workflow (Plan → Implement → Release) as a SKILL.md pack; central `ARCHI.md` architecture-memory file; default cross-model review (Claude writes, Codex reviews). ⚠️ **MIT claimed but no LICENSE file**; single-author (v2.6.0, 18 commits, no eval), model-name jargon that dates fast; needs two agent accesses; review loops run **uncapped** and every skill re-reads the whole `ARCHI.md`"
---

# TRIP-workflow

**In one sentence** — A deliberately minimal, opinionated skills pack (`SKILL.md`) that wraps AI-agent coding into three commands (Plan → Implement → Release) around a single `ARCHI.md` architecture-memory file, with cross-model review (one model writes, a different one reviews) as the default.

## Type & integration
A **pack of 14 skills** you copy into `.claude/skills/` (or equivalent), then bootstrap with `/TRIP-init`. Core: `/TRIP-1-plan`, `/TRIP-2-implement`, `/TRIP-3-release`; support skills for review/test/upgrade/hotfix/research/compact and Codex delegation. Skills are Markdown "instructions in human language" plus Shell helper scripts — **interpreted by the agent, so behaviour is non-deterministic** (reliability rides on the model). Primary target Claude Code (Agent Skills standard); claims compatibility with OpenCode, Codex CLI, Mistral Vibe (a `AskUserQuestion` shim is needed for Mistral — a sign of rough edges).

The "3 commands" is the **surface, not the size**: ~120 KB of instructions (`TRIP-init` alone is 34 KB, `TRIP-2-implement` 10.6 KB), six numbered `docs/` folders, per-target Codex thread state under `state/`, sentinel-tag parsing (`APPROVED`/`REQUEST_CHANGES`/`NEEDS_REWORK`, `IMPLEMENTATION_COMPLETE`/`_PARTIAL`, `PROMOTION_READY`) and `STATE_DIR`/`CODEX_MODEL`/`CODEX_EFFORT`/`CODEX_TIER` env plumbing. The README faults rivals for "47 different commands & skills to memorize" from a 14-skill pack — a difference of degree, not of kind.

## Pricing model
Free, public source. **⚠️ License gap (re-verified 2026-08-10)**: the README shows an "MIT" badge linking to `/blob/master/LICENSE`, but that path **404s**, the GitHub API reports `license: null` and its `/license` endpoint also 404s → by default **all rights reserved**. Treat as *source-available*, not open-source, until the author actually adds a license — matters before any fork/commercial reliance. The gap has survived five minor releases (v2.1 → v2.6), so it is not a fresh oversight about to be fixed.

## LLM cost
**🟢** — TRIP is skills + shell scripts that **orchestrate your existing agents**: the main session runs in Claude Code, and `TRIP-2-implement` delegates the actual edits to the **Codex CLI** (`codex-implement` shells out to `codex` in a workspace-write sandbox). It **takes no API key of its own** and resells nothing; cost is borne by your existing Claude Code + Codex access.
> ⚠️ The **default flow needs two paid agent accesses** (Claude *and* Codex), and the cross-model review loops (`codex-plan-review`, `codex-code-review`, `codex-ask`) **add** calls on the second provider. The README touts `ARCHI.md` token *savings* (one read vs re-globbing) — plausible but **unmeasured** — while staying silent on the token cost those review loops add. Net token effect: **unverified**, and three mechanisms push it upward:
> - **Uncapped review loops.** Both review skills state "**No cap** — keep iterating until Codex returns `APPROVED`", against a reviewer with a standing incentive to keep emitting Minor/Suggestion findings, and each round **re-runs the full testing gate**. No round limit, no token budget, no escape but interrupting by hand.
> - **A mandatory full-`ARCHI.md` prelude per invocation.** Plan, implement, hotfix and research each open with "you MUST read ALL THE LINES of `@docs/ARCHI.md`" — a fixed read of up to ~20k tokens every time, including emergency hotfixes.
> - **Long per-call ceilings**: `CODEX_TIMEOUT=7200` (2 h) for implementation, `1800` for reviews — circuit breakers, but they bound wall-clock, not spend.
>
> Reading these together: TRIP most likely **increases** tokens spent per feature, buying fewer human review cycles. That can be the right trade — but the README sells savings and never presents the bill.

## What it's for
Shipping features with an agent while keeping the ceremony near zero — an explicit reaction against heavier frameworks ([BMAD](bmad-method.md), [Superpowers](superpowers.md), Gastown) it calls "overwhelming". Four ideas carry real value:

1. **`ARCHI.md`** — a tool-agnostic architecture memory read at the start of each task (persistent context across sessions, less re-exploration), with a compaction discipline (`TRIP-compact`: ~20k-token ceiling, 10–15k target, density-over-prose, an explicit list of what may never be compressed).
2. **Cross-model review by default** — writer and reviewer are never the same thread *or model* ("you wouldn't smell your own fart"); it explicitly rejects same-model adversarial review as "*meh*". A sound take on independent verification.
3. **Batched delegation with delta review** — the sub-model implements the "smallest set of checkboxes that leaves the tree green" (~≤300 changed lines, batches shrunk for novel/security work), each batch is staged with `git add -A` and **never committed**, so the next review diff shows only the new delta; corrections feed forward as `--notes` and **fixes are the reviewer's job** — pinging fixes back to the sub-model is explicitly forbidden, which kills the usual multi-agent thrash.
4. **A blocking testing gate** with genuine engineering judgment: a **mock-pain tripwire** (if mock setup outgrows the assertions, stop), a **coverage-debt ledger** (`path | why hard | escape plan`), a **critical-path floor** (auth/deletion/persistence/cost/external request shape keep at least one behavioural test), and a flat ban on hiding untested code ("no coverage-ignore comments, no config exclusions, no lowering coverage gates").

`codex-ask` is the best-calibrated piece: "advisory, not authoritative", "agreement is weak evidence; *disagreement* is a strong signal", surface the disagreement verbatim to the human — sounder epistemics than most [LLM-as-judge](../concepts/llm-as-a-judge.md) framing.

## Notes
- **Maturity — be skeptical**: v2.6.0, **single author**, **18 commits**, ~597 stars / 88 forks but only **5 watchers**, no tests and **no eval of the workflow itself**, playful "BS-free" marketing tone. Treat every claim (memory, consistency, "reduced hallucination") as self-declared. The high fork:star ratio fits a **template people copy**, not validated quality.
- **Perishable jargon**: hard-codes current model names/opinions (e.g. "Fable writes, GPT-5.6 reviews… peak as of mid-July 2026", and `gpt-5.6-luna`/`gpt-5.6-sol` tiers baked into `scripts/_common.sh`) — will age fast and needs re-reading against whatever models exist when you use it.
- **Non-determinism**: "init = a script written in human language" and Markdown skills mean an LLM interprets the steps; robustness depends on the agent, not on code. There is **no hook anywhere** — the whole pack sits in the "advice" tier of [deterministic hooks vs probabilistic memory](../concepts/deterministic-hooks-vs-probabilistic-memory.md), including the release sequence (`git add -A && git commit`, `git tag`, `--ff-only`, `push`), which an agent may deviate from and which stages the **entire** tree.
- **`ARCHI.md` has no drift detection**: it is the single point of truth *and* it is rewritten at release time by the same agent that just produced the code, with nothing checking it against the tree. A stale `ARCHI.md` is **worse** than re-globbing — the agent stops looking because it believes it already knows. "Always-up-to-date" is an aspiration, not a mechanism.
- **Internal inconsistency**: `TRIP-3-release` insists "**Never create a merge commit**" (`--ff-only`, `[MAIN_BRANCH]` placeholder), while `TRIP-hotfix` does a plain `git merge` onto a hard-coded `main` — the hotfix path was never placeholder-ised.
- **Comprehension debt**: in the default flow the sub-model writes most of the code, the main model reviews it, and the human's only real gate is one `AskUserQuestion` before ~300-line batches start landing. The `docs/` trail mitigates but does not close the gap — cf. [comprehension debt](../concepts/comprehension-debt.md).
- **When NOT to use**: if you can't/won't run two agent providers (single-provider users fall back to the manual `TRIP-review` path, i.e. without the headline feature); if you need a **capped** or budgeted token spend per feature; if you need a licensed (legally clear) dependency today; if you want deterministic, testable tooling.
- **Neighbours / alternatives**: [BMAD-METHOD](bmad-method.md), [gstack](gstack.md), [gsd](gsd.md), [Superpowers](superpowers.md). Recommends only two MCP servers ([Context7](context7.md) for docs, [Exa](exa-mcp.md) for search) — a defensibly minimal stance.

## Source
https://github.com/PiLastDigit/TRIP-workflow — README v2.6.0 read in full, plus the 14 `SKILL.md` files of `skills/`. GitHub API: `license: null`, `archived: false`, no repo redirect, 597 ★ / 88 forks / 5 watchers / 18 commits / 4 open issues, last push 2026-08-03; `raw/master/LICENSE` → **404**, `/repos/…/license` → **404**. *(verified on 2026-12-08 — GitHub API: license, archived status, redirect)*
