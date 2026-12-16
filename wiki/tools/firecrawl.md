---
tool: "Firecrawl"
title: "Firecrawl"
themes: [rag-context, tools-function-calling]
type: "Web API + MCP server + CLI; self-hostable server"
url: https://www.firecrawl.dev
pricing_model: "Core server AGPL-3.0 (self-hostable, free), MCP server MIT; Firecrawl Cloud on credits: free 1,000 credits/month, Hobby $19/month ($16 billed annually) for 5,000, Standard $99 ($83) for 100,000, Growth $399 ($333) for 500,000, Scale $749 ($599) for 1,000,000, plus optional pay-as-you-go top-ups in $5 increments"
llm_cost: "Built-in for scrape, crawl, map and search (no model); included in credits for Cloud AI formats (JSON, Question, Highlight: +4 credits per page) and Agent (preview, dynamic pricing); BYOK when self-hosted (OpenAI, OpenAI-compatible endpoint or Ollama)"
objectives: [code-generation, production]
family: "Documentation & external knowledge sources (MCP servers)"
eco_icons: "🔓🎁🔁💳"
llm_cost_icons: "🟢📦🔑"
summary: "Web access for agents: search, scrape to Markdown, crawl, map, browser actions and page monitoring, via API, CLI and an MIT MCP server (34 tools; keyless hosted tier with 3). Core AGPL-3.0 self-hostable, but search, Alexandria data providers, Interact and Agent are Cloud-only. Cloud billed in credits (1 per page, 2 per 10 search results, +4 per page for LLM extraction). ⚠️ AGPL obligations if you serve a modified copy; 403/404 pages still cost a credit; site terms are the user's responsibility"
---

# Firecrawl

**In one sentence** — a web data API for agents that searches the web, turns pages into clean Markdown, crawls and maps sites, clicks through pages and watches them for changes, available as a hosted service, an MCP server, a CLI and a self-hostable AGPL server.

## Type & integration
- **Firecrawl Cloud**: REST API and SDKs; adds search, Alexandria (a catalogue of paid data providers: company filings, court records, research papers), Interact (browser actions) and Agent (preview).
- **MCP server** (`firecrawl/firecrawl-mcp-server`, MIT): `npx -y firecrawl-mcp` with `FIRECRAWL_API_KEY`, Docker, or hosted endpoints. The full profile lists 34 tools (`firecrawl_scrape`, `firecrawl_map`, `firecrawl_crawl`, `firecrawl_search`, `firecrawl_interact`, `firecrawl_monitor_*`, `firecrawl_credit_usage`…). The keyless hosted endpoint exposes only 3 tools (scrape, search, parse), rate-limited; a search-only endpoint exposes 12.
- **Self-hosting**: the server in `apps/api` runs on your infrastructure; Firecrawl Local (Rust) scrapes, crawls and maps on one machine without a database. AI-backed features need a model provider you connect (OpenAI, an OpenAI-compatible endpoint or Ollama).
- **Agent onboarding**: a published skill lets an agent sign its user up and obtain an API key.

## Pricing model
- **Core**: AGPL-3.0 (LICENSE file); GitHub API on 2026-12-15: 220,375 stars, 917 open issues, pushed the same day. MCP server MIT, 8,066 stars.
- **Cloud credits** (pricing page, 2026-12-15): free 1,000 credits per month without a card; Hobby $19/month or $16 billed annually (5,000 credits); Standard $99 or $83 (100,000); Growth $399 or $333 (500,000); Scale $749 or $599 (1,000,000); Enterprise custom. Paid plans can top up in $5 increments up to a monthly cap you set.
- **Credit table**: 1 credit per page scraped or crawled, 1 per Map call, 2 per 10 search results, 2 per browser minute of Interact; JSON, Question and Highlight formats add 4 credits per page; Monitor's deterministic extraction 7 per page per check. A page answering 403 or 404 costs 1 credit; a scrape returning nothing is free. Alexandria tools cost their listed price in credits; finding them is free.

## LLM cost
- **🟢** for scrape, crawl, map and search: no model involved.
- **📦** on Cloud for the LLM-backed formats and Agent: the model is supplied by Firecrawl and paid in credits (+4 per page for JSON extraction; Agent in preview with 5 free daily runs, then "dynamic pricing").
- **🔑** when self-hosted: AI features use the provider key you configure.
- The Markdown returned lands in your agent's context and costs your own model's input tokens; Firecrawl publishes no measure of that volume.

## What it's for
Giving an agent the open web as clean text: research with fresh sources, crawling a documentation site into a corpus, extracting structured fields from pages, monitoring pages for changes. The self-hosted server covers scraping without sending traffic through a vendor.

## Notes
- **When not to use it**: one-off page reads are served by the agent's own fetch tool at no extra cost; library documentation is better served by [Context7](context7.md) or vendor documentation servers.
- **AGPL**: running a modified Firecrawl as a network service obliges you to publish your changes; the MIT MCP server and the SDKs are not affected.
- **Self-hosted is a subset**: search, Alexandria, Interact and Agent are Cloud-only per the README.
- **Legal responsibility**: the README states that respecting websites' policies is "the sole responsibility of end users"; robots.txt is respected by default.
- **Popularity is not quality**: the star count and the testimonials on the pricing page ("benchmarked 50x faster", quoted from a customer) are not independent measures of extraction quality.
- **Alternatives**: [Perplexity MCP](perplexity-mcp.md) (search $5 per 1,000 requests, Context API $1 per 1,000 URLs, delegated research) and [Exa MCP](exa-mcp.md) (neural search). Search price, computed from the pricing pages and not measured: about $1.66 per 1,000 searches of 10 results on Standard billed annually, against $5 per 1,000 requests at Perplexity.
- **Prompt injection**: scraped text is untrusted content in the agent's context; see [prevent-prompt-injection](../concepts/prevent-prompt-injection.md).
- **Local HTTP mode**: the MCP server accepts only loopback hosts by default to block DNS-rebinding calls that would spend your key; widening `FIRECRAWL_MCP_ALLOWED_HOSTS` exposes the key to every client that can reach the port.

## Source
https://www.firecrawl.dev/pricing · https://github.com/firecrawl/firecrawl (README, SELF_HOST.md, LICENSE AGPL-3.0) · https://github.com/firecrawl/firecrawl-mcp-server (README, MIT). *(verified on 2026-12-15 — GitHub API: licenses, stars, issues, last push; pricing page read in full)*
