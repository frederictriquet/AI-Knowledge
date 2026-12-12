---
title: "Agent memory and dreaming (offline consolidation)"
type: "Concept"
theme: memory
level: 🟡
source_url: https://www.anthropic.com/research/components-of-agent-memory
source_title: "The components of agent memory — Anthropic"
objectives: [reliability, production]
---

# Agent memory and dreaming (offline consolidation)

**In one sentence** — agent memory splits into two jobs: during a session the model writes notes about what it judges salient, which is a bet on what later sessions will need; offline, a separate **dreaming** pass re-reads past transcripts to correct those notes, build linked representations such as a wiki, and choose what gets injected into every session; Anthropic reports clear gains on its own benchmarks but publishes no figure for what the dreaming itself costs.

## In detail
- **Scope.** "Memory" here means knowledge gained from experience and kept between sessions as readable context (a folder of notes, a memory store). Weight updates, in-context learning and compaction are excluded; compaction belongs to [context engineering](context-engineering.md).
- **Salience is the model's call.** In one *Pokémon Red* run per model, compared at about 10,000 steps, Sonnet 3.7 logged everything (413 files across 225 folders, one badge) while Fable 5 kept nine files in two folders plus a `global.md` dashboard (four badges). Sonnet 3.7's archive went stale as the game state changed, and it spent steps curating memory instead of playing. The rule that follows: store what the environment does not show every turn (strategy, plans, tested rules), not what can be re-read from it.
- **Learning loop.** On a CL-Bench 1.0 database task (fresh session per question, persistent memory directory), Sonnet 4.6 left scattered untested guesses, Opus 4.7 consolidated one reference file marking checked vs unconfirmed facts, and Opus 5 was the first to "close the loop": rules with the evidence behind them, past answers, warnings about traps. The text gives no absolute scores.
- **Steering depends on the model.** For Opus 4.7 and Opus 5, saying a memory folder exists was enough; adding the rule "record only failures" removed much of their gain from memory. For Sonnet 4.6, prompting it to read memory before answering and to test its theories nearly doubled its score. Sonnet 5 read memory unprompted 9 times out of 10, Sonnet 4.6 less than half the time.
- **What dreaming does:**
  - *Correct* — check notes against the transcript as ground truth. In the Mt. Moon case a note placed the PokéCenter on the wrong side of the mountain; the uncorrected run fell off the same ledge three times and never reached Cerulean City, the run with the dream-corrected note did.
  - *Build representations* — a linked [wiki](llm-wiki-karpathy.md). On an internal corpus from Stainless (about 350,000 files, roughly 420M tokens, 25 questions), 128 Opus 5 dreaming sessions coordinated through a shared log; wiki-only scores rose from 13% to 48% of graded criteria between 2 and 128 sessions. With search plus wiki the score rose from 54% to 61% against 53% for search alone, and saved about 20,000 tokens per question. On 24 merger questions, the items needing several documents scored 87% with the wiki vs 73% with search alone.
  - *Promote* — float a small set of notes into the layer injected at session start. That layer costs tokens on every session, propagates any wrong note everywhere, and longer instruction files reduce adherence, so it must stay small; Claude Code's auto memory loads only the first 200 lines or 25 KB of `MEMORY.md` as an index.
  - *Fill gaps* — a pass across sessions sees what no single session saw: one second pass repointed nine links to a missing page and added three pages, including an index.

## Example
Building a wiki for a simulated acquisition brief, several agents wrote contract terms into one shared table and overwrote each other: the brief generated from it contained 41 of the 57 graded facts. Claude then ran a loop (reflect on failures, propose an instruction change, rebuild) and arrived at one page per contract, written by a single agent, quoting terms word for word. The rebuilt wiki yielded 57 of 57: what survived depended on the build instructions.

## Tradeoff / when to use it
- **Evidence quality.** All figures are Anthropic's own and not independently verified. Question sets are small (25 and 24), one corpus is internal and not reproducible, and both Pokémon comparisons are single runs. Anthropic documents dreaming as a Claude Managed Agents feature, so the author has a commercial interest.
- **The cost is missing.** The post reports query-time token savings but no token or dollar figure for 128 dreaming sessions over a 420M-token corpus; it only says dreaming "requires compute" and that checking every memory continuously "might not be practical". Budget the offline runs before adopting, and focus them on volatile information or tune cadence to access frequency, as the post suggests.
- **A wiki is not always worth it.** On a legal task whose criteria sat in single documents, the wiki showed no clear gain over text search; on another, the wiki grew larger than the source documents and abstracted nothing. On the Stainless corpus wiki-only peaked at 48%, below search alone; on the multi-document merger items the wiki beat search.
- **Timing.** Writing notes in-session distracts from the main task; dreaming output is not available until the pass runs.
- **Simpler alternatives.** Transcript search alone, which the post itself names as a candidate foundation, or a hand-curated memory file. Storing state the environment already shows every turn is redundant, as the Pokémon runs illustrate.
- **Model-dependent advice.** "Say what memory is for, not how" held for the stronger models tested; weaker ones needed explicit instructions. Test on the model you run.

## See also
- [LLM Wiki (Karpathy)](llm-wiki-karpathy.md) — the wiki representation dreaming builds
- [Generative Agents memory stream](generative-agents-memory-stream.md) — scored retrieval and reflection over an observation log, a related form of consolidation
- [Short- vs long-term memory](short-vs-long-term-memory.md) — the split this note operates on
- [Episodic / semantic / procedural memory](episodic-semantic-procedural-memory.md) — transcripts are episodic, distilled rules are semantic or procedural
- [MemGPT](memgpt.md) — model-managed paging between context and an external store
- [Reflexion](reflexion.md) — in-loop critique stored for the next attempt, without the offline pass
