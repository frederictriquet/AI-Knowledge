---
title: "Code execution with MCP (Code Mode)"
type: "Concept"
theme: efficiency-cost
level: 🟡
source_url: https://www.anthropic.com/engineering/code-execution-with-mcp
source_title: "Code execution with MCP: Building more efficient agents — Anthropic"
objectives: [cost-control]
---

# Code execution with MCP (Code Mode)

**In one sentence** — instead of exposing every MCP tool to the model as a direct tool call, present the connected servers as a **code API** and give the agent one tool that runs code in a sandbox: it loads only the tool definitions it needs, chains calls in code, and only what the script logs or returns comes back into the context.

## The idea
- **Two token sinks it targets** (Anthropic): (1) tool definitions — most MCP clients load every definition upfront, so an agent wired to thousands of tools reads hundreds of thousands of tokens before the request; (2) intermediate results — with direct calls, every result passes through the model, often twice (read, then copied into the next call's arguments).
- **Mechanism**: MCP tools become typed functions (Cloudflare generates a TypeScript API with doc comments from the MCP schema; Anthropic's sketch is a file tree `servers/<server>/<tool>.ts`). The model writes a script that calls them, filters and aggregates in the sandbox, and prints the result. It is [CodeAct](codeact.md) applied to MCP catalogs, argued on context cost rather than task success.
- **Discovery**: Cloudflare's first version loads the whole generated API into the context — the gain there is on intermediate results only. Anthropic adds progressive disclosure: the agent lists `./servers/` and reads only the files it needs, or calls a `search_tools` tool with a detail level (name → description → full schema); see [tool retrieval](tool-retrieval.md).
- **Why MCP still matters** (Cloudflare): it gives a uniform way to connect, authorize and document an API, so a framework can sandbox the code and expose only the connected servers.
- **Side effects claimed**: loops/conditionals/polling run without a model turn per step; data can flow between tools without entering the context (the client can even substitute PII with placeholders, `[EMAIL_1]`, and restore it on the next call); scripts that work can be saved as reusable functions — a path to [skills](voyager-skill-library.md).

## Example
Anthropic's case: "download my meeting transcript from Google Drive and attach it to the Salesforce lead". With direct calls, the full transcript enters the context as the first result, then is written out again as the second call's argument — about 50,000 extra tokens for a 2-hour meeting, and a copying-error risk. As code, `getDocument` feeds `updateRecord` inside the sandbox and the model only sees a confirmation. Same logic for a 10,000-row sheet: the script filters to pending orders and logs 5 rows.

## Tradeoff / when to use it
- **Vendor figures, not benchmarks.** Anthropic's "150,000 → 2,000 tokens, a 98.7% saving" comes from a hypothetical Drive/Salesforce scenario with no published setup; Cloudflare's "agents handle many more tools" gives no number and explains it with a hypothesis (more real-world code than tool calls in training data). The only controlled data nearby is CodeAct's (success rate, not tokens). Measure on your own workload.
- **Costs not counted in the headline**: discovery round trips (each listing/search/schema read is a model turn), the output tokens of the code itself, and retries when the script fails. Pays off with many tools or bulky intermediate data; on a handful of tools with small results, direct calls are simpler and can be cheaper.
- **Sandbox = new attack surface and ops burden** (Anthropic says so): LLM-written code needs isolation, resource limits and monitoring. Cloudflare's design blocks `fetch()`/`connect()` and exposes MCP servers only as bindings, with tokens held by the supervisor so code cannot leak keys. Implementations vary: in FastMCP's experimental Code Mode the sandbox is capped (30 s, 100 MB, 50 tool calls per block) but has **no wall-clock limit by default**, and the tools it calls keep their real file/network access. The [lethal trifecta](lethal-trifecta.md) is not removed: a script can still read private data and call an outbound tool.
- **Debuggability**: intermediate results never appear in the transcript, only what the script logs — reconstructing "why did the agent do that" requires sandbox logs.
- **Variants**: Cloudflare Agents SDK (`codemode`, TypeScript, Worker Loader API in beta, pricing not finalized at publication), [FastMCP](../tools/fastmcp.md) (`search` / `get_schema` / `execute` meta-tools, Python), [Caveman](../tools/caveman.md) "Blocks" (the agent keeps and reruns its scripts).

## See also
- [CodeAct](codeact.md) — the research basis: code as the agent's action space, measured on task success
- [Tool retrieval](tool-retrieval.md) — the discovery half: search tool definitions on demand
- [MCP](mcp.md) — the protocol whose tools become the code API
- [Tool calling](tool-calling.md) — the direct-call baseline this replaces
- [Lethal trifecta](lethal-trifecta.md) — what sandboxing does not fix
- [Voyager skill library](voyager-skill-library.md) — saving working code as reusable skills
