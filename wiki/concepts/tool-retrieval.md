---
title: "Tool retrieval (RAG over tools)"
type: "Concept"
theme: evaluation
level: 🟡
source_url: https://arxiv.org/abs/2305.15334
---

# Tool retrieval (RAG over tools)

**In one sentence** — when you have hundreds of tools, **dynamically retrieve** a relevant subset per query instead of exposing them all in the prompt.

## The idea
Putting hundreds of tool definitions in the context saturates the window, drives up cost and **degrades selection** (the model picks the wrong tool). Tool retrieval treats the tool catalog as a database to index: at each query, a retriever (embeddings over the API descriptions) **retrieves** the few most relevant tools, which alone are presented to the model. Gorilla applies this idea to a massive API call, coupling the LLM with a documentation retriever to reduce API hallucinations and track signature changes.

**Production form over MCP**: the retriever is often lexical rather than embedding-based. The server or client replaces the tool listing with a `search_tools` meta-tool (plus a `call_tool` to invoke what was found), ranked by regex or BM25, so there is no embedding index to maintain. Anthropic adds a **detail level** to the search (name only → name + description → full schema) — progressive disclosure; FastMCP ships regex and BM25 search transforms. Discovery controls what the model **sees**, not what it can **call**: hidden tools remain callable, so tool search is not an access-control layer. Paired with code execution, the agent searches, then writes a script against the tools it found ([code execution with MCP](code-execution-with-mcp.md)).

**Vendor implementation (Anthropic).** [Introducing advanced tool use on the Claude Developer Platform — Anthropic](https://www.anthropic.com/research/advanced-tool-use) ships this as the Tool Search Tool: every tool is sent to the API, those marked `defer_loading: true` stay out of the prompt, and a regex, BM25 or custom (e.g. embedding) search returns references that expand into full definitions in context. Deferred tools are absent from the initial prompt, so the cached prefix is not invalidated; Anthropic advises keeping the three to five most-used tools always loaded. Its figures come from internal testing against a baseline of loading every definition upfront: ~77K tokens consumed before any work vs ~8.7K (an 85% reduction), and accuracy on unnamed "MCP evaluations" from 49% to 74% for Opus 4 and from 79.5% to 88.1% for Opus 4.5. No task count is given, no other retrieval scheme is compared, and the numbers are not independently verified. The same post adds programmatic tool calling, where the model calls tools from a script and only its output enters context, the mechanism of [code execution with MCP](code-execution-with-mcp.md).

## Example
APIBench indexes 95 TorchHub, 696 TensorHub and 925 HuggingFace APIs. On "find an API that can classify pedestrians, cars... from an image", Gorilla returns `torch.hub.load('datvuthanh/hybridnets', 'hybridnets', pretrained=True)`; GPT-4 invents a nonexistent model, Claude picks the wrong library. In zero-shot, Gorilla beats GPT-4 by 20.43 points and reduces TorchHub hallucinations from 36.55 to 6.98 errors (~81%).

## Tradeoff / when to use it
Indispensable beyond a few dozen tools. Advantage: short prompt, more reliable selection, extensible catalog. Downside: a **retrieval stage** to maintain, and the risk that a relevant tool is excluded by a poor retrieval score. Each search is an extra model round trip: for a small catalog (FastMCP's docs suggest under ~20 tools) listing everything upfront can be faster than several searches.
Anthropic draws the line lower: tool search pays off with 10+ tools or definitions above ~10K tokens, and is less beneficial under 10 tools, when every tool is used in every session, or when definitions are compact. The two thresholds (~10 vs ~20 tools) disagree; both are vendor guidance, not measured break-even points.

## Primary source
Patil et al., 2023, *Gorilla: Large Language Model Connected with Massive APIs*, arXiv:2305.15334 *(arXiv verified — HTTP 200 + title)*.

## See also
- [tool-calling](tool-calling.md)
- [agentic-rag-subtypes](agentic-rag-subtypes.md)
- [code-execution-with-mcp](code-execution-with-mcp.md)
- [mcp](mcp.md)
- [aci-agent-computer-interface](aci-agent-computer-interface.md) — tool names and descriptions are what the search matches against
- [context-engineering](context-engineering.md) — tool definitions as one more consumer of the window
