---
title: "Deep Agents (pattern)"
type: "Concept"
theme: agent-fundamentals
level: 🟡
source_url: https://blog.langchain.com/deep-agents/
objectives: [code-generation, reliability]
---

# Deep Agents (pattern)

**In one sentence** — an agent architecture pattern for **long-horizon** tasks: instead of a simple "think → call a tool → observe" loop, it combines **explicit planning + sub-agents with isolated context + a file system as external memory + a detailed system prompt** to go the distance without saturating the context.

## The idea
A "flat" ReAct loop degrades on long tasks: the context fills up ("context rot"), the plan gets lost, details fade. The *deep agents* pattern — articulated by LangChain, **inspired by Claude Code and Deep Research (Anthropic)** — fixes this with **four pillars**:

1. **Detailed system prompt** — rich instructions (when to plan, when to delegate, how to use files), often with examples. It is the "brain" of the harness.
2. **Planning tool** — a to-do tool (often nearly a no-op, e.g. `write_todos`) that **forces the agent to make its plan explicit and re-anchor it** in the recent context, against drift.
3. **Sub-agents with isolated context** — delegating a sub-task to an agent **with a clean context** ("context quarantine"): the detail stays with the sub-agent, only the result bubbles up → the main agent's context stays **thin**.
4. **File system (external memory)** — reading/writing/editing files to **offload** context and **persist** state across steps/sessions, instead of keeping everything in the window.

The net effect: the orchestrator's context stays **lean**, memory lives **outside** (files), heavy work is **delegated** to disposable sub-agents, and the plan is **re-asserted** regularly.

**Multi-session variant (Anthropic).** [Effective harnesses for long-running agents — Anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) applies these ideas across context windows, where compaction alone falls short: given only "build a clone of claude.ai", Opus 4.5 in a loop tries to one-shot the app and runs out of context mid-feature, or a later session declares the job done early. The recipe: a first session with a different prompt writes `init.sh`, a `claude-progress.txt` log, an initial git commit and a JSON feature list (over 200 entries for the claude.ai clone, each starting with `"passes": false`, a field later sessions may only flip; JSON because the model is less likely to overwrite it than Markdown). Every later session reads the progress file and git log, runs a basic end-to-end test, implements one feature, then commits and updates the progress file so the code stays mergeable. Prompting for browser-automation testing "as a human user would" catches bugs that unit tests and `curl` miss. The "initializer" and "coding" agents differ only in their first user prompt (same system prompt, tools and harness): this is sequential hand-off through files and git, not the isolated sub-agents of pillar 3.

**Component view (Raschka).** [Components of A Coding Agent — Sebastian Raschka (Ahead of AI)](https://magazine.sebastianraschka.com/p/components-of-a-coding-agent) splits a coding harness into six parts: live repo context, a stable cacheable prompt prefix, validated and permission-gated tools, context reduction (clipping, deduplicating older file reads, compressing older transcript), two-layer session memory (full transcript plus a small working memory), and bounded sub-agents (read-only and depth-limited in his design; Codex sub-agents instead inherit the parent's sandbox and approval setup).

## Tradeoff / when to use it
- **For**: **multi-step / long** tasks (deep research, large refactors, business workflows) where a simple loop collapses.
- **Against**: **token and latency overhead** (planning, sub-agent spawns, file I/O) → **disproportionate** for a short task, where a direct ReAct/function-calling suffices. Requires a **capable model** (good tool-calling + instruction following) and adds **orchestration complexity**.
- Situate it relative to [react](react.md) (the base loop), the [canonical agent architecture](canonical-agent-architecture.md) and the [multi-agent structures](multi-agent-structures.md): *deep agents* is a **harness recipe** that assembles planning, delegation and external memory — not a new algorithm.
- **Evidence**: Anthropic's recipe rests on qualitative internal observations (browser testing "dramatically improved performance", no figures), is tuned for full-stack web apps, and leaves open whether specialised agents (testing, QA, cleanup) beat one general agent; Puppeteer MCP cannot see browser-native alert modals, so features relying on them stay buggier. Raschka gives the harness as often the distinguishing factor between similar models "in my view", labels the parity claim (an open-weight model in a similar harness matching GPT-5.4 in Codex) "speculative", and illustrates the six components with his own Mini Coding Agent, without measurement.

## Primary source
LangChain, *Deep Agents* — articulation of the pattern (planning tool, sub-agents, virtual file system, detailed system prompt). Blog: https://blog.langchain.com/deep-agents/ ; docs: https://docs.langchain.com/oss/python/deepagents/overview *(verified — HTTP 200, 2026-06-17)*. Cited inspirations: Claude Code and Deep Research (Anthropic).

## See also
- [react](react.md) · [react-vs-function-calling](react-vs-function-calling.md) — the base loop this pattern goes beyond
- [agent-architecture-canonique](canonical-agent-architecture.md) · [structures-multi-agents](multi-agent-structures.md) · [orchestration-types](orchestration-types.md) — delegation / sub-agents
- [planification-goal-state-action](goal-state-action-planning.md) · [self-reflection-agents](self-reflection-agents.md) — the planning pillar
- [memoire-court-long-terme](short-vs-long-term-memory.md) · [voyager-skill-library](voyager-skill-library.md) — external memory & skills
- [context-engineering](context-engineering.md) — what to keep in, clip from or offload out of the window
- [prompt-caching](prompt-caching.md) — the stable prompt prefix a harness reuses
- [tdd-in-the-agent-loop](tdd-in-the-agent-loop.md) — tests as the agent's done-criterion
- Product implementation: `deepagents` (LangChain) → [tool note](../tools/deepagents.md)
