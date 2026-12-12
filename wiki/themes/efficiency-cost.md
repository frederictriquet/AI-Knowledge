---
type: index
title: "Theme — Efficiency & cost"
theme: efficiency-cost
---

# ⚡ Efficiency & cost

> ⚙️ **Generated file** by `tools/build_index.py` — do not edit by hand.

_Reducing cost and latency (routing, caching, decoding)._

## Concepts (9)

### 🟡 Tradeoff / intermediate
- **[Advisor strategy (executor escalates to a stronger advisor)](../concepts/advisor-strategy.md)** — a cheaper **executor** model (Sonnet, Haiku) runs the whole agentic task and, when *it* judges a decision too hard, consults a stronger **advisor** model (Opus) that reads the transcript, calls no tools and returns only a plan, a correction or a stop signal — frontier reasoning is paid for only at decision points, while the bulk of tokens is generated at executor rates.
- **[Behavioral harness: reliability bought with tokens](../concepts/behavioral-harness-cost-tradeoff.md)** — a behavioral harness (executable API contracts, examples, dependency mocks and tests the coding agent runs while it builds) multiplies token use and runtime for every model, buys nothing on a frontier model that already succeeds unaided, and can turn an inconsistent cheap model into a consistent one whose total run cost stays below the frontier model's. Model capability decides when the sensors run; every model still needs an independent acceptance check.
- **[Code execution with MCP (Code Mode)](../concepts/code-execution-with-mcp.md)** — instead of exposing every MCP tool to the model as a direct tool call, present the connected servers as a **code API** and give the agent one tool that runs code in a sandbox: it loads only the tool definitions it needs, chains calls in code, and only what the script logs or returns comes back into the context.
- **[Constrained decoding / structured output](../concepts/constrained-decoding.md)** — force the output to respect a grammar/schema (JSON, regex) by masking invalid tokens at decoding time; guarantees a parsable format (≠ "politely asking" for JSON).
- **[Model routing & cascades](../concepts/model-routing-cascades.md)** — route each request to the cheapest model CAPABLE of handling it, or chain from small to large (cascade) with a confidence judge; sharply reduces cost at near-constant quality.
- **[Refactoring to cut an agent's per-change token cost](../concepts/refactoring-for-token-cost.md)** — in an agent-written codebase, refactoring is a token investment: splitting a monolithic module into small, cohesive files lets a fresh agent read only the files a change needs, and in one measured case cut the input tokens of an identical change by 83%. The cost of the refactoring itself was not measured.
- **[Semantic caching](../concepts/semantic-caching.md)** — cache queries, context and results by semantic similarity, used as an agent memory mechanism.
- **[Speculative decoding](../concepts/speculative-decoding.md)** — a small "draft" model proposes several tokens, the large model VERIFIES them in one pass; speeds up inference without changing the output distribution.
- **[Structured outputs (instructor / Pydantic)](../concepts/structured-outputs-instructor.md)** — get typed and validated data from an LLM (via Pydantic models) rather than parsing free text, with automatic validation and retries.

## Tools (16)

- **[Agent Booster](../tools/agent-booster.md)** — _MCP server / CLI_
- **[Cavekit](../tools/cavekit.md)** — _Plugin (Claude Code) + skills_
- **[Caveman](../tools/caveman.md)** — _Skill + CLI suite (output style, input compression proxy, model routing, MCP) + Caveman Cloud_
- **[cq (Shared Agent Learning)](../tools/cq.md)** — _Open standard + CLI / agent plugin / MCP server (multi-host)_
- **[ECC](../tools/ecc.md)** — _Agent harness system (skills/agents/hooks/rules) — multi-platform, OSS + GitHub App_
- **[Headroom](../tools/headroom.md)** — _CLI / Proxy / MCP server / Library_
- **[Jevgrep](../tools/jevgrep.md)** — _CLI + Skill_
- **[LiteLLM](../tools/litellm.md)** — _Python library (SDK) + self-host Proxy/Gateway (open-source) + Enterprise_
- **[oh-my-pi (omp)](../tools/oh-my-pi.md)** — _CLI / TUI (terminal coding agent)_
- **[OpenRouter](../tools/openrouter.md)** — _Web service (hosted LLM gateway)_
- **[Portkey](../tools/portkey.md)** — _Open-source AI Gateway (MIT) self-host + Web service (managed SaaS)_
- **[Ref (ref.tools)](../tools/ref.md)** — _MCP server (up-to-date technical documentation)_
- **[Requesty](../tools/requesty.md)** — _Web service (hosted LLM gateway)_
- **[RTK (Rust Token Killer)](../tools/rtk.md)** — _CLI (proxy)_
- **[Tokenade](../tools/tokenade.md)** — _CLI_
- **[TRIP-workflow](../tools/trip-workflow.md)** — _Skills pack / dev workflow (SKILL.md) for AI coding agents_
