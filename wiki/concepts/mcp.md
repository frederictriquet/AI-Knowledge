---
title: "MCP (Model Context Protocol)"
type: "Concept"
theme: interop-protocols
level: 🔴
source_url: https://www.ibm.com/think/topics/model-context-protocol
source_title: "What is MCP?"
---

# MCP (Model Context Protocol)

**In one sentence** — the open standard (Anthropic, 2024) that connects a model to external tools/data via a host/client/server trio over JSON-RPC 2.0; the "USB-C" of tool integration, not an orchestration framework.

## In detail
MCP is a standardization layer that lets AI applications communicate with external services (tools, databases, predefined models), introduced by Anthropic in 2024. It is not a framework for agents but an integration layer: it complements LangChain, LangGraph, BeeAI, LlamaIndex, crewAI without replacing them — it is the LLM that decides which tool to call. The client/server architecture has three components: the **MCP host** (orchestration logic, can host several clients), the **MCP client** (a 1:1 relationship with a server, request handling, parsing/errors), and the **MCP server**. Servers expose three primitives: **Resources** (return data without computation), **Tools** (side effect: computation or API request), and **Prompts** (reusable templates). The transport layer encodes messages in JSON-RPC 2.0 (requests, responses, notifications), via two transports: **stdio** (local resources, synchronous and lightweight) and streamed HTTP (*Streamable HTTP*); the older HTTP+SSE transport is Deprecated.

## Protocol revision 2026-07-28
The current revision of the specification is **stateless**:
- **No handshake, no session**: there is no `initialize` exchange and no `Mcp-Session-Id`. Every request carries its protocol version and client capabilities in `_meta`, and servers expose `server/discover` (supported versions, capabilities, identity). A server that needs state across calls mints a handle and passes it as an ordinary tool argument, so the model sees and carries it.
- **Multi Round-Trip Requests** (MRTR, SEP-2322): a server does not send requests to the client. When it needs input (a user answer, a file root, a generation), it returns `resultType: "input_required"` with `inputRequests`; the client retries the original request with `inputResponses`. Each ask costs one more full round trip.
- **Deprecated** (SEP-2577), still functional during a minimum twelve-month window (lifecycle policy SEP-2596): Roots (pass paths through tool parameters, resource URIs or server configuration), Sampling (call an LLM provider API directly) and Logging (stderr or OpenTelemetry). Also deprecated: the HTTP+SSE transport and OAuth Dynamic Client Registration (replaced by Client ID Metadata Documents).
- **Tasks** (long-running calls) are an official extension (`io.modelcontextprotocol/tasks`), polled with `tasks/get`.
- **Caching**: servers SHOULD return `tools/list` in a deterministic order, which keeps tool definitions stable for [prompt caching](prompt-caching.md); list and discovery results carry `ttlMs` and `cacheScope` so clients reuse them instead of polling. Every exposed tool definition still enters the context on each turn: see [tool retrieval](tool-retrieval.md) and [code execution with MCP](code-execution-with-mcp.md).
- A broken Streamable HTTP response stream loses the in-flight request: the client re-issues it under a new request ID (no resumption).

## Extensions
Optional capabilities negotiated per request: the client lists them under `extensions` in the `io.modelcontextprotocol/clientCapabilities` it sends in each request's `_meta`, the server lists its own in `server/discover`, and an extension is used only when both declare it. Support varies by client (community-maintained extension matrix).
- **Skills** (`io.modelcontextprotocol/skills`, SEP-2640): a server publishes Agent Skills next to its tools, served as resources with a file manifest; see [skills over MCP](skills-over-mcp.md).
- **Tasks** (`io.modelcontextprotocol/tasks`): the server decides per request to answer with `resultType: "task"`, a durable `taskId`, `ttlMs` and `pollIntervalMs` instead of blocking. The client polls `tasks/get` (or listens to `notifications/tasks`), answers `input_required` with `tasks/update`, and can send `tasks/cancel`. Cancellation is cooperative: the task may still complete. A client that loses track of a task and calls the tool again can repeat the work, so non-idempotent operations need a server-side way to check what was done. When a task runs a full agent loop on the server, its LLM bill falls on the server operator.
- **Elicitation** (client feature, form or URL mode): the server pauses a call to ask the user for structured input, or sends them through an external flow such as sign-in; in a task, the request arrives as an `inputRequests` entry. The server decides when to ask: the protocol does not force a confirmation before a destructive action, and a client can answer automatically (Claude Code's `Elicitation` hook). See [static vs dynamic interrupts](human-in-the-loop-static-dynamic.md).
- **File Uploads** (experimental, not part of the specification and not a SEP; breaking changes expected): tool input schemas mark file arguments, the client uploads the bytes out of band and retries with unchanged arguments, so files stay out of the model context and the JSON-RPC messages.
- Also official: MCP Apps (`io.modelcontextprotocol/ui`, interactive HTML rendered in the conversation), OAuth Client Credentials (machine-to-machine), Enterprise-Managed Authorization (access through the enterprise identity provider), Events (upstream event subscriptions).

## Example
A concrete case from the source: an AI that scans your mailbox to schedule client appointments, pushes stock-market updates, and summarizes the last hour of Slack activity to you by SMS. The problem without MCP: each provider exposes a different API, and the slightest change to a tool makes the whole workflow collapse. On the server side, the integrations exposed are, for example, Slack, GitHub, Git, Docker, or web search; on the client side, Claude.ai, Cursor, Microsoft Copilot Studio, or Postman. Extended analogy: MCP is the control board of an electrical circuit that decides which current (context, tool output) feeds the motor (the model) and when.

## Tradeoff / insight (for a senior)
The non-trivial point: MCP standardizes **tool access** (one model ↔ several tools), not inter-agent communication — hence its complementarity with A2A/ACP. The ACP team judged it unsuitable for multi-agent: no granular delta streaming, no shared multi-agent memory, an unstructured message body (any JSON schema accepted), JSON-RPC complexity + required SDK. The client↔server relationship is strictly 1:1. With Sampling deprecated, a server that needs text generation either calls a provider with its own key (the LLM bill moves to whoever runs the server) or asks the calling client through MRTR (no extra key, one more round trip).

## Primary source
MCP introduced by Anthropic in 2024 (open standard), Resources/Tools/Prompts primitives per the Anthropic documentation. Revision 2026-07-28: specification changelog, https://modelcontextprotocol.io/specification/2026-07-28/changelog. Extensions: https://modelcontextprotocol.io/extensions/client-matrix, https://modelcontextprotocol.io/extensions/tasks/overview, https://github.com/modelcontextprotocol/experimental-ext-file-uploads.

## See also
- [a2a](a2a.md)
- [acp](acp.md)
- [tool-calling](tool-calling.md)
- [tool-retrieval](tool-retrieval.md)
- [code-execution-with-mcp](code-execution-with-mcp.md)
- [prompt-caching](prompt-caching.md)
- [skills-over-mcp](skills-over-mcp.md)
- [agent-skills](agent-skills.md)
- [human-in-the-loop-static-dynamic](human-in-the-loop-static-dynamic.md)
