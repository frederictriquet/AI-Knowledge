---
title: "ACI: designing the agent-computer interface"
type: "Concept"
theme: agent-fundamentals
level: 🔴
source_url: https://www.anthropic.com/engineering/building-effective-agents
source_title: "Building effective agents"
objectives: [code-generation, reliability]
---

# ACI: designing the agent-computer interface

**In one sentence** — give as much care to tool definitions (names, descriptions, formats) as to prompts: the agent-computer interface (ACI) is, for an agent, what the human-computer interface is for a person.

## The essentials
**Tool definitions deserve as much prompt engineering as the prompts themselves.** Choose formats the model writes *easily* — avoid diffs (which require counting lines in advance) or code inside JSON (escaping quotes and newlines); leave the model tokens to "think" before locking itself in; **poka-yoke** the tools (make mistakes structurally hard). Put usage examples, edge cases and input formats in the description — "like a good docstring for a junior developer." A SWE-bench anecdote: they spent **more time optimizing the tools than the overall prompt**; enforcing **absolute paths** fixed, in one stroke, the relative-path errors that occurred after a directory change.

**Tool design practices** ([Writing effective tools for agents — with agents — Anthropic](https://www.anthropic.com/research/writing-tools-for-agents)):
- Consolidate around workflows instead of wrapping endpoints: `search_contacts` rather than `list_contacts`; `schedule_event` instead of `list_users` + `list_events` + `create_event`; `get_customer_context` instead of three getters. Fewer, distinct tools spare context and wrong-tool choices.
- Namespace by service and resource (`asana_projects_search`). Anthropic reports that prefix vs suffix naming has "non-trivial effects" on its evaluations that vary by model: choose with your own evals.
- Return meaningful identifiers: drop low-level fields (`uuid`, `mime_type`); resolving UUIDs to readable names or a 0-indexed scheme "significantly" improves retrieval precision (no figure given). A `response_format` enum (`concise` / `detailed`) lets the agent fetch IDs only when a follow-up call needs them.
- Bound output and write actionable errors: pagination, filtering or truncation with sensible defaults (Claude Code caps tool responses at 25,000 tokens by default); an error should state the fix, not an opaque code or traceback.
- Refine with an agent: generate realistic multi-call eval tasks, run them, feed the transcripts to Claude Code to rewrite tools and descriptions, and check on a held-out set. Anthropic states this beat its expert-written tools, with gains shown only in charts.
- Show usage alongside the schema: `input_examples` (1–5 realistic sample calls per tool, from [Introducing advanced tool use on the Claude Developer Platform — Anthropic](https://www.anthropic.com/research/advanced-tool-use)) encode format conventions and parameter correlations a JSON schema cannot express. Anthropic reports accuracy on complex parameter handling rising from 72% to 90% in internal testing. They cost tokens and add little for simple single-parameter tools, standard formats (URLs, emails) or constraints JSON Schema can enforce.

## Example
To have the agent edit a file, two formats are equivalent for the machine but not for the model: the **diff** forces writing the hunk header (`@@ -12,7 +12,9 @@`) by counting lines *before* writing the code — the model gets stuck. **Code inside JSON** forces escaping newlines and quotes. Prefer a full rewrite in markdown, close to what the model has seen on the web: zero counting, zero escaping, hence fewer errors.
The same logic applies to tool output: in Anthropic's Slack example, a `detailed` thread response costs 206 tokens and a `concise` one 72, by omitting `thread_ts`, `channel_id` and `user_id`, which the agent requests only when it has to chain another call.

## Why it matters
Tool interface design is a first-order reliability lever, as important as the prompt itself.
Caveat on evidence: the practices and figures above are Anthropic's internal measurements on its own tools and platform, without sample sizes or independent replication.

## Takeaways
- Invest in the **ACI** as much as in the human-computer interface; test the tools on real inputs (a workbench) and iterate.
- Put yourself "in the model's shoes": does the description make the usage obvious?

## See also
- [Tool calling](tool-calling.md) · [Tool grounding](tool-grounding.md)
- [Augmented language models](augmented-language-models.md)
- [Tool retrieval](tool-retrieval.md) — when the catalog itself is too large to show
- [Code execution with MCP](code-execution-with-mcp.md) — calling tools from code instead of one call per turn
- [Eval-driven development](eval-driven-development.md) — the eval loop used to refine tools
- [full post](https://www.anthropic.com/engineering/building-effective-agents)
