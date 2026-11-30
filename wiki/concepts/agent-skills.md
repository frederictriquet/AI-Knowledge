---
title: "Agent Skills (SKILL.md and progressive disclosure)"
type: "Concept"
theme: tools-function-calling
level: 🔴
source_url: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
source_title: "Equipping agents for the real world with Agent Skills — Anthropic"
objectives: [code-generation, cost-control]
---

# Agent Skills (SKILL.md and progressive disclosure)

**In one sentence** — a skill is a folder (`SKILL.md` plus optional scripts, references and assets) that packages procedural know-how for an agent and loads in three stages (name and description always, body on activation, bundled files on demand), so dozens of installed skills cost little context until one is used.

## In detail
**Format** (Agent Skills specification, an open standard published by Anthropic for cross-agent portability): a directory whose name matches the skill, containing `SKILL.md` = YAML frontmatter + Markdown body. Required fields: `name` (1–64 characters, lowercase letters, digits and single hyphens, equal to the directory name) and `description` (1–1,024 characters, what the skill does *and when to use it*). Optional: `license`, `compatibility` (environment requirements), `metadata` (string map), and `allowed-tools`, an experimental space-separated list of pre-approved tools whose support varies by agent. Conventional subfolders: `scripts/` (executable code), `references/` (documentation read on demand), `assets/` (templates, schemas, data).

**Progressive disclosure**, the design principle:
1. **Metadata** (about 100 tokens per skill): `name` and `description` of every installed skill enter the system prompt at startup.
2. **Instructions**: the whole `SKILL.md` body is read into context when the agent judges the skill relevant, or when the user invokes it by name. The specification recommends under 5,000 tokens and under 500 lines.
3. **Resources**: bundled files are read only when a step needs them; references stay one level deep from `SKILL.md`.

With a filesystem and code execution, the agent never reads the whole skill, so the amount of bundled material is not bounded by the context window. Scripts go further: the agent runs them and receives only their output, which is deterministic and cheaper than generating the same result token by token.

**Distribution**: local folders, plugins, or an MCP server that serves skills next to its tools ([skills over MCP](skills-over-mcp.md)).

## Example
Anthropic's PDF skill: `SKILL.md` covers the common operations and points to `reference.md` and `forms.md`. Form-filling instructions live in `forms.md`, which the agent opens only when the task is to fill a form. A bundled Python script lists a PDF's form fields; the agent runs it without loading the script or the PDF into context.

## Tradeoff / insight for a senior
- **The catalog is a fixed cost**: every installed skill's metadata is in every request, about 100 tokens each per the specification; 50 skills is on the order of 5,000 tokens before any work (inferred from that figure). A stable catalog stays cacheable ([prompt caching](prompt-caching.md)); adding or removing a skill mid-session likely breaks the cached prefix (inferred, not tested).
- **Activation is a model judgment on the description**: a vague description means the skill never fires or fires on the wrong task. When a rule must always apply, a hook is the deterministic alternative ([deterministic hooks vs probabilistic memory](deterministic-hooks-vs-probabilistic-memory.md)).
- **A skill runs with the agent's permissions**: instructions plus code from a third party is a prompt-injection and exfiltration channel. Anthropic's own guidance is to install only from trusted sources and to read every bundled file, script and network call before use. A skill that combines private data, untrusted content and an outbound channel completes the [lethal trifecta](lethal-trifecta.md).
- **Skill vs tool**: a tool definition says what can be called and sits in context on every turn ([tool retrieval](tool-retrieval.md) defers it); a skill says how to carry out a task, often with several tools, and loads only when used. Compared with [Voyager's skill library](voyager-skill-library.md), skills are written by people and selected from their description rather than written by the agent and retrieved by embedding.

## Primary source
Agent Skills specification, https://agentskills.io/specification. Barry Zhang, Keith Lazuka, Mahesh Murag (Anthropic), *Equipping agents for the real world with Agent Skills*, 2025-10-16.

## See also
- [Skills over MCP](skills-over-mcp.md)
- [Deterministic hooks vs probabilistic memory](deterministic-hooks-vs-probabilistic-memory.md)
- [Tool retrieval](tool-retrieval.md)
- [Code execution with MCP](code-execution-with-mcp.md)
- [Episodic, semantic and procedural memory](episodic-semantic-procedural-memory.md)
- [Voyager skill library](voyager-skill-library.md)
- [Prompt caching](prompt-caching.md)
- [Lethal trifecta](lethal-trifecta.md)
- [Prompt injection](prompt-injection.md)
