---
tool: "FastMCP"
title: "FastMCP"
themes: [interop-protocols, frameworks-tooling, tools-function-calling]
type: "Python library (MCP server/client/apps framework) + CLI; TypeScript counterpart; FastMCP Gateway web service"
url: https://gofastmcp.com
pricing_model: "Open-source (Apache-2.0), free. FastMCP Gateway (Prefect, managed hosting + MCP gateway): Personal free (1 developer, 200 servers, 1 agent), Developer $35/developer/month + usage (usage unit not published), Enterprise custom"
llm_cost: "Built-in — the framework calls no LLM; a tool that needs generation calls a provider in your own code with your own key, or asks the client's model. Gateway 'Agents' model source not documented (❓)"
objectives: [production]
family: "MCP development frameworks & infrastructure"
eco_icons: "🔓🎁🔁"
llm_cost_icons: "🟢❓"
summary: "Python framework (Apache-2.0, Prefect) to build MCP **servers, clients and in-chat apps**: schema/validation from a decorated function, transports, OAuth 2.1, OpenAPI import, opt-in **Tool Search** and experimental **Code Mode** to cut tool-catalog tokens. Calls no LLM itself. Upsell: FastMCP Gateway (Personal free → $35/dev/month + usage → Enterprise). ⚠️ Fast-moving API (v4, migration guides from v2/v3); '70% of MCP servers' is an unsourced vendor claim"
---

# FastMCP

**In one sentence** — Python framework that turns decorated functions into MCP tools, resources and prompts (schema, validation and docs generated from the signature), with a matching client, interactive UIs in the conversation, and auth/transport handled for you. Publisher: Prefect.

## Type & integration
`uv add fastmcp`, then `@mcp.tool` on a function and `mcp.run()` (stdio or HTTP). Three parts:
- **Servers**: tools, resources, prompts; OAuth 2.1 (remote OAuth, OAuth/OIDC proxy, full OAuth server, 15+ identity-provider integrations), per-component authorization, OpenTelemetry tracing, proxying of other MCP servers, skills served over MCP.
- **Clients**: connect to any MCP server (stdio or HTTP), OAuth / bearer / machine-to-machine auth, sampling and elicitation handlers.
- **Apps**: interactive UIs rendered in the chat (MCP Apps extension), including LLM-generated UIs and approval/choice/form/file-upload widgets.

Also: `FastMCP.from_openapi()` (MCP server from an OpenAPI spec), a CLI (`fastmcp run`, `inspect`, `generate-cli`, `login`), `llms.txt` docs and an optional authoring skill for coding agents. TypeScript counterpart: [fastmcp-ts](https://github.com/PrefectHQ/fastmcp-ts) (`@prefecthq/fastmcp-ts`), same team.

## Pricing model
- **Framework**: **Apache-2.0** (LICENSE file + GitHub API), free.
- **FastMCP Gateway** (Prefect, managed MCP platform: Git-push hosting with preview/rollback, private registry, OAuth, tool-level RBAC, audit logs, agents chat):
  - **Personal** — free: 1 developer, 200 MCP servers, 1 agent, 1-day log retention.
  - **Developer** — **$35/developer/month + usage**: unlimited developers/servers/agents, 7-day logs, external servers, analytics, bring-your-own auth. ❓ The pricing page does not define what "usage" meters.
  - **Enterprise** — custom (annual): registry, RBAC & governance, SSO/SCIM, custom domains, VPC/hybrid, SOC 2.

## LLM cost
**🟢 Built-in** — FastMCP generates no completion: the model is the one of whichever client calls your server. When a tool needs text generation, the docs recommend calling a provider SDK directly in the tool (your key, your bill — application code, not a key given to FastMCP), or returning a request so the **caller's** model answers (one extra round trip per ask; the MCP 2026-07-28 revision removed server-initiated requests and deprecated sampling, and FastMCP follows that shape).
- ❓ The Gateway's "Agents" chat interface does not document which model it uses or how it is billed.
- **Token cost the framework drives**: every exposed tool's definition is sent to the model on every turn. FastMCP makes exposing dozens of tools trivial; the mitigations are opt-in:
  - **Tool Search** transforms: `list_tools()` returns only `search_tools` + `call_tool` (regex or BM25 ranking); hidden tools stay callable.
  - **Code Mode** (experimental): `search` / `get_schema` / `execute` meta-tools; the model writes Python that chains tools in a sandbox and only the final result returns to the context. Trades tokens for discovery round trips; the docs give no measured savings.

## What it's for
Writing your own MCP servers (internal APIs, business data, team tools) and MCP clients in Python without hand-writing JSON schemas, protocol lifecycle or OAuth flows — then, optionally, hosting and governing them with the Gateway.

## Notes
- **Vendor claims, to weight** (README): "the standard framework", "downloaded a million times a day", "some version of FastMCP powers 70% of MCP servers across all languages". Downloads are consistent with pypistats (~21M/week, ~71M/month — includes CI and mirrors). The 70% has no published source and counts the FastMCP 1.0 code bundled in the official MCP Python SDK (`mcp`: ~81M downloads/week). 28.8k GitHub stars.
- **API churn**: major version 4 since a 2024-11 repo creation, with migration guides from FastMCP 2, FastMCP 3, MCP SDK v1/v2 and the low-level SDK v1/v2; several releases per week (4.2.1 to 4.2.6 within 2026-11-17/25); 81 open issues and 51 open pull requests. Pin the version.
- **OpenAPI import**: the docs themselves state that LLMs perform "significantly better" with curated servers than with auto-converted OpenAPI ones — use it to bootstrap, not to mirror an API (see [ACI — agent-computer interface](../concepts/aci-agent-computer-interface.md)).
- ⚠️ **Code Mode runs LLM-written code**: default Monty sandbox limits 30 s and 100 MB per block, 50 tool calls per `execute`, but **no wall-clock limit by default** (`wall_clock_timeout_secs=None`) — a hanging backend tool keeps the call open. Tools called from the sandbox keep their real file/network access; a custom sandbox provider must isolate, never `exec()`.
- **Telemetry**: OpenTelemetry API instrumentation on by default, a no-op until you configure an SDK/exporter; no vendor telemetry documented (code not audited).
- **Commercial funnel**: the README links to FastMCP Gateway; the framework itself does not require it.
- **Alternatives**: the official MCP Python SDK (`mcp`, lower level, bundles FastMCP 1.0's API) for minimal dependencies; [LiteLLM](litellm.md) / [Portkey](portkey.md) are LLM gateways, not MCP gateways.
- Background: [MCP](../concepts/mcp.md), [tool retrieval](../concepts/tool-retrieval.md) (what Tool Search implements), [code execution with MCP](../concepts/code-execution-with-mcp.md) (what Code Mode implements), [tool calling](../concepts/tool-calling.md), [lethal trifecta](../concepts/lethal-trifecta.md) (a server granting private data + external actions to an agent).

## Source
- Repo & README: https://github.com/PrefectHQ/fastmcp (GitHub API: `license.spdx_id` Apache-2.0, not archived, created 2024-11-30, last push 2026-11-25, release v4.2.6 2026-11-25); raw LICENSE (Apache License 2.0)
- Docs: https://gofastmcp.com/llms.txt — Code Mode, Tool Search, OpenAPI, Sampling, OpenTelemetry, FastMCP Gateway pages
- Gateway pricing: https://www.prefect.io/pricing?product=horizon
- Downloads: pypistats.org API (`fastmcp`, `mcp`, recent)

*(verified on 2026-11-25)*
