---
title: "Context engineering (curating the attention budget)"
type: "Concept"
theme: rag-context
level: 🔴
source_url: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
source_title: "Effective context engineering for AI agents — Anthropic"
objectives: [reliability, cost-control, production]
---

# Context engineering (curating the attention budget)

**In one sentence** — context engineering treats everything the model sees at each inference step (system prompt, tools, examples, message history, retrieved data) as a finite "attention budget" to be re-curated on every turn of an agent loop, the goal being the smallest set of high-signal tokens that makes the desired behaviour likely; prompt engineering, by contrast, optimizes one prompt written once.

## In detail
- **Why the budget is finite.** Anthropic cites Chroma's "context rot" research: recall of information in the window degrades as its token count grows, in every model, more gently in some. The post gives no figures of its own. Its explanation: attention spreads over n² token pairs, training data holds fewer long sequences, and position-encoding interpolation blurs position. The result is a gradient, not a cliff, and Anthropic expects larger windows to stay exposed to pollution.
- **Static components.**
  - *System prompt at the "right altitude"*: between hardcoded if-else logic (brittle, costly to maintain) and vague guidance that assumes shared context. Minimal does not mean short. Start with a minimal prompt on the best model, then add instructions and examples for the failures observed. Sectioning with XML tags or Markdown headers helps, though formatting matters less as models improve.
  - *Tools*: token-efficient results, minimal functional overlap, unambiguous parameters. A bloated tool set with ambiguous choices is named as one of the most common failures: if a human engineer cannot say which tool applies, the agent will not do better ([tool retrieval](tool-retrieval.md) addresses the large-catalogue case).
  - *Examples*: a few diverse, canonical examples rather than a list of every edge case.
- **When to retrieve.** Pre-computed embedding retrieval fetches context before inference. *Just-in-time* retrieval keeps lightweight references (file paths, stored queries, URLs) and loads data through tools when needed; folder structure, names, sizes and timestamps steer exploration, which allows progressive disclosure ([agentic RAG](agentic-rag.md) applies the same idea to search). Runtime exploration is slower and needs well-designed tools and heuristics, otherwise the agent burns context on dead ends. A hybrid loads some data up front and explores the rest; the post suggests it for less dynamic content such as legal or finance work.
- **Long-horizon techniques**, for tasks whose total tokens exceed the window:
  - *Compaction*: summarize a conversation near the limit and restart from the summary. Claude Code keeps architectural decisions, unresolved bugs and implementation details, drops redundant tool output, and reattaches the five most recently accessed files. Tune the compaction prompt on real traces for recall first, then for precision; aggressive compaction loses details whose importance appears later. *Tool-result clearing* is one of the lightest forms.
  - *Structured note-taking*: the agent writes notes (a to-do list, a `NOTES.md`) outside the window and rereads them after a reset; see [agent memory and dreaming](agent-memory-dreaming.md) for what to write and how to keep it correct.
  - *Sub-agents*: each explores in a clean window, possibly spending tens of thousands of tokens, and returns a condensed summary of 1,000–2,000 tokens to the lead agent.
  - Choosing: compaction for long back-and-forth, note-taking for iterative work with clear milestones, sub-agents for research where parallel exploration pays.
- **Boundary with [deep agents](deep-agents.md).** Deep agents is one harness recipe (LangChain) that bundles a planning tool, isolated sub-agents, a file system and a detailed prompt; it implements part of the long-horizon toolbox above. Context engineering is the wider discipline: it also covers prompt altitude, tool-set design, example curation, retrieval timing, compaction tuning and tool-result clearing, and it applies to agents with no sub-agents at all.

## Example
Claude Code analysing a large database never loads full data objects: it writes targeted queries, stores the results, and inspects them with `head` and `tail`. On a file system, the path itself is context: `test_utils.py` inside `tests/` signals a different purpose than the same file under `src/core_logic/`. Claude Code combines both modes: `CLAUDE.md` is dropped into context up front, while `glob` and `grep` fetch files on demand, which avoids stale indexes.

## Tradeoff / when to use it
- **Evidence quality.** This is practitioner guidance from Anthropic's Applied AI team, with no benchmark, ablation or measured effect. Context rot is attributed to Chroma's research and not quantified in the post; the "substantial improvement" of sub-agents over a single agent refers to another Anthropic post and carries no figure here.
- **Vendor positioning.** Several mechanisms are pointed to as Claude Developer Platform features (tool-result clearing, a file-based memory tool) or Claude Code behaviour. The principles transfer to any model; the product pointers are marketing.
- **Costs the post leaves out.** Sub-agents keep the lead's window thin, but each one can spend tens of thousands of tokens, and the post does not discuss total token cost. Just-in-time retrieval trades latency and tool-design effort for freshness. Compaction is lossy by construction.
- **When it is overkill.** For one-shot classification or generation, prompt engineering is enough, as the post itself frames it. Anthropic's own advice is "do the simplest thing that works", and it expects more capable models to need less prescriptive engineering, so heavy context machinery may need revisiting as models change.

## See also
- [Deep agents](deep-agents.md) — a packaged harness applying part of these techniques
- [Code execution with MCP](code-execution-with-mcp.md) — keeps tool definitions and intermediate results out of the window
- [Agent Skills](agent-skills.md) — progressive disclosure applied to procedural know-how
- [Agentic RAG](agentic-rag.md) — retrieval decided by the agent at runtime
- [Tool retrieval](tool-retrieval.md) — trimming the tool set per query
- [MemGPT](memgpt.md) — model-managed paging between context and external storage
