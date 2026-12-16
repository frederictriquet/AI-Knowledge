---
tool: "Perplexity MCP"
title: "Perplexity MCP"
themes: [rag-context, tools-function-calling]
type: "MCP server (hosted or local) over the Perplexity API Platform"
url: https://github.com/perplexityai/modelcontextprotocol
pricing_model: "MCP server open-source (MIT), free; every call bills the Perplexity API key per usage (Search API $5 per 1,000 requests, Context API $1 per 1,000 URLs, Agent API per model token plus per tool call)"
llm_cost: "Built-in for perplexity_search and perplexity_context (no model runs); resold per usage for perplexity_ask, perplexity_reason and perplexity_research, which run models chosen by Perplexity through its Agent API and bill their tokens to the Perplexity key"
objectives: [code-generation, production]
family: "Documentation & external knowledge sources (MCP servers)"
eco_icons: "🔓💳"
llm_cost_icons: "🟢💸"
summary: "Official MCP server (MIT, hosted at api.perplexity.ai/mcp or local) giving an agent Perplexity web search, page fetch by URL, and cited answers or multi-step research. Search and fetch run no model ($0.005 and $0.001 per call); ask, reason and research run Perplexity-chosen models billed per token on the Perplexity key. ⚠️ API key and usage billing required; effort-level presets change model over time; answer quality self-reported"
---

# Perplexity MCP

**In one sentence** — the official MCP server of the Perplexity API Platform, which gives an agent ranked web search, page retrieval by URL, and cited answers produced by a Perplexity-hosted research agent, all billed per call on a Perplexity API key.

## Type & integration
- **Hosted**: Streamable HTTP endpoint `https://api.perplexity.ai/mcp` with the API key as a Bearer header (`claude mcp add --transport http perplexity https://api.perplexity.ai/mcp --header "Authorization: Bearer …"`).
- **Local**: `npx -y @perplexity-ai/mcp-server` with `PERPLEXITY_API_KEY`; Docker image and a self-hosted HTTP mode; proxy settings for corporate networks; also packaged as a Claude Code plugin and an Agent Plugin.
- **Tools** (README):
  - `perplexity_search`: Search API, ranked results with page text, recency and domain filters, optional Fast Search. No model and no generated answer.
  - `perplexity_context`: Context API, fetches known URLs as Markdown or HTML, with optional highlights and yes/no `criteria` scoring.
  - `perplexity_ask`: Agent API `fast` effort level, a cited short answer.
  - `perplexity_reason`: Agent API `medium` effort level, multi-hop browsing across sources.
  - `perplexity_research`: Agent API `high` effort level, deep research that can run for minutes.
- `perplexity_ask` and `perplexity_reason` accept `max_tokens` (retrieved search content, up to 120,000) and `max_tokens_per_page` (up to 20,000); these cap retrieved text, not answer length.

## Pricing model
- **MCP server**: MIT, free (GitHub API: 2,697 stars, 32 open issues, last push 2026-12-12).
- **API usage**, pay-as-you-go on the Perplexity key (pricing page, 2026-12-15):
  - Search API: $5.00 per 1,000 successful requests, $1.00 with Fast Search; one request can carry up to five queries; no token billing.
  - Context API: $1.00 per 1,000 fetched URLs; failed URLs are free; `criteria` scoring adds Decisions API input tokens.
  - Agent API: model tokens at each model's rate plus tool calls (`web_search` $0.0025, Fast Search $0.001, `fetch_url` $0.0005, sandbox $0.03 per started 20-minute block).

## LLM cost
- **🟢 for search and fetch**: `perplexity_search` and `perplexity_context` run no model; the cost is the per-request price above.
- **💸 for ask, reason and research**: these call the Agent API, which runs models from OpenAI, Anthropic, Google and others and bills their tokens on the Perplexity key. Perplexity chooses the model behind each effort level: `fast` runs `openai/gpt-6-luna` with one search step (effort-level documentation, 2026-12-15). Perplexity states that updates keep each level "close to the existing per-request cost"; that is its own claim.
- The answer returned to the calling agent still costs that agent's own input tokens; `max_tokens` bounds how much retrieved text the research agent reads, not what your agent receives.

## What it's for
Web access for an agent when you want one vendor for search, page retrieval and delegated research, with prices per call stated up front. `perplexity_search` fits when your own model should read the results; the Agent API tools fit when you prefer to hand off the research and receive a cited summary.

## Notes
- **When not to use it**: library and API documentation lookups are served free by [Context7](context7.md) (within its quota), GitMCP or vendor documentation servers. For your own documents, retrieval over your own index costs nothing per query.
- **Alternatives**: [Exa MCP](exa-mcp.md) (neural search, usage-based key) and [Firecrawl](firecrawl.md) (search plus crawl, scrape and browser actions; credits). Per 1,000 standard search requests, Perplexity lists $5; Firecrawl's 2 credits per 10 results come to about $1.66 per 1,000 searches of 10 results on its Standard plan billed annually (computed from the two pricing pages, not measured).
- **Delegated answers hide the reading**: `perplexity_ask` and `perplexity_research` return a synthesis written by another model; citation accuracy and answer quality are vendor claims, not independently verified here. Check cited sources before relying on a claim.
- **Moving configuration**: effort levels are "dynamic" by default, so the model behind a tool can change without notice; the API allows pinning a version (`effort="fast@2026-10-16.0"`), but the MCP tools do not expose that parameter in the README.
- **Prompt injection**: fetched page text enters the agent's context like any web content; see [prevent-prompt-injection](../concepts/prevent-prompt-injection.md).
- **Legacy names**: earlier versions called the Sonar models (`sonar-pro`, `sonar-deep-research`); those parameters are now ignored.

## Source
https://github.com/perplexityai/modelcontextprotocol (README, MIT) · https://docs.perplexity.ai/getting-started/pricing · https://docs.perplexity.ai/docs/agent-api/presets. *(verified on 2026-12-15 — GitHub API: license, stars, last push; pricing page and effort-level page read in full)*
