---
tool: "n8n"
title: "n8n"
themes: [frameworks-tooling, interop-protocols]
type: "Workflow automation platform with AI agent nodes (visual editor + code steps): self-hosted or n8n Cloud"
url: https://n8n.io/
pricing_model: "Source-available, fair-code (Sustainable Use License: internal business, personal or non-commercial use only; not OSI open source; `.ee` files under a separate enterprise licence). Community Edition self-hosted free; n8n Cloud Starter from €20/mo and Pro from €50/mo (billed annually); Business €667/mo (billed annually, self-hosted only); Enterprise on quote (prices checked 2026-11-30)"
llm_cost: "Workflow AI nodes: your own provider credentials (any plan, self-hosted included) or, on Cloud Starter/Pro, prepaid Gateway credits billed per request at n8n's rates (markup not verified). The n8n Assistant (workflow builder) has a monthly credit allowance included in Cloud Starter/Pro; self-hosted it needs your own Anthropic, OpenAI or OpenRouter key"
objectives: [production]
family: "Multi-agent orchestration & enterprise automation"
eco_icons: "🔓🔒🎁🔁"
llm_cost_icons: "🔑💸📦"
summary: "Workflow automation platform (triggers, hundreds of integrations, JS/Python code steps) with AI Agent, MCP client/server, guardrail and evaluation nodes; self-hosted or Cloud, billed per workflow execution regardless of steps. ⚠️ Fair-code, not open source (internal use only); 246 GitHub security advisories, 22 critical (many RCE/sandbox escapes), patching is yours when self-hosted; execution quotas do not cap LLM spend"
---

# n8n

**In one sentence** — workflow automation platform where each workflow chains triggers, integrations, code steps and AI agent nodes on a visual canvas, run self-hosted or on n8n Cloud, with LLM calls paid through your own provider keys or n8n's prepaid credits.

## Type & integration
- **Building blocks**: triggers (schedule, webhook, queue, chat), integration nodes, HTTP requests, JavaScript and Python code steps, error workflows, human approval steps, data tables.
- **AI nodes**: AI Agent node and AI steps (built on LangChain concepts, with a LangChain Code node), MCP Client node, MCP Server Trigger (exposes a workflow as an MCP server), instance-level MCP, human approval for tool calls, Guardrails node, light and metric-based evaluations, LangSmith and OpenTelemetry tracing (self-hosted).
- **n8n Assistant** (preview): a chat agent that builds, edits, tests and debugs workflows and can investigate failed production runs ("self-healing workflows"). Self-hosted, it needs a model key and a sandbox; the vendor recommends its sandbox service with Sysbox on Kubernetes or Daytona, and labels the bundled sandbox "for development and testing only" with weak isolation.
- **Deployment**: n8n Cloud (data stored in Frankfurt, EU) or self-hosted (Docker, Kubernetes); queue mode, Git version control and environments come with Business and Enterprise.
- **Pace**: several releases a day on the stable and beta channels (2.49.9 and 2.50.4 published 2026-11-30); repository created 2019.

## Pricing model
- **Licence**: Sustainable Use License 1.0 plus `LICENSE_EE.md` for `.ee` files. You may use or modify the software "only for your own internal business purposes or for non-commercial or personal use", and distribute it only free of charge for non-commercial purposes. The vendor's licence FAQ says "we do not call ourselves open source" and calls the model "fair-code". Hosting n8n as a service for others, or embedding it in a paid product, needs a commercial agreement.
- **Plans** (pricing page, 2026-11-30, annual billing, monthly billing advertised as 17% dearer): Starter €20/mo, 2.5k executions, 5 concurrent, 5 min max run; Pro from €50/mo, 10k executions, up to 50 concurrent, 40 min max run; Business €667/mo, 40k executions, self-hosted only (Cloud waitlist), SSO, Git, queue mode; Enterprise on quote. All plans have unlimited users and workflows. Community Edition: self-hosted, free.
- **Unit of billing**: one execution = one full workflow run, whatever the number of steps. Cloud overage fees are "capped" (Starter, Pro); Business/Enterprise quotas trigger overage charges or an upsell call.
- **Licence server**: Business and Enterprise keys ping n8n's licence server daily with usage data such as production execution counts; telemetry is on by default and can be turned off.

## LLM cost
- **🔑 Your own credentials**: any AI node can use your provider account (OpenAI, Anthropic, Gemini, OpenRouter, local models…); this is the only option on self-hosted and Cloud Enterprise.
- **💸 Gateway credits** (Cloud Starter/Pro, n8n ≥ 2.36.0): a node set to "Use Gateway credits" goes through an n8n-managed gateway under n8n's own provider accounts, billed per request from a prepaid balance "at the rates listed on the service pricing page". That page is rendered client-side and was not readable here, so the markup over provider list prices is not verified. Free credit at sign-up only; top-ups expire after 12 months and are non-refundable. Nodes fail at zero balance unless auto top-up is on. The pricing grid's "Gateway credits: Included" means the feature is available, not that tokens are included.
- **📦 Assistant credits**: 1,600 per month on Starter, 4,000 or 9,600 on Pro, consumed by tokens of Assistant conversations and self-healing investigations, not by workflow runs. Extra credits are bought separately; credit-to-token conversion is not published. Self-hosted, the Assistant runs on your own key.
- **Execution quotas do not cap tokens**: an AI Agent node that loops through tools for a whole run counts as one execution while making many LLM calls. The real limits are the Gateway balance (if used), the max run duration (5 or 40 min on Cloud) and your provider's own limits (inferred from the billing rules above).

## What it's for
Automating business processes that mix SaaS integrations, scheduled or event-driven triggers and LLM steps (triage, extraction, routing, chatbots), with each step inspectable, for teams who want to self-host and keep data in-house or who prefer a visual canvas over writing an agent framework.

## Notes
- **Not a fit**: building a commercial SaaS that resells n8n's capabilities or hosts it for customers (licence); organisations whose policy requires OSI-approved licences; agent logic complex enough to need code-level testing and versioning, where a code framework such as [LangGraph](langgraph.md) or [CrewAI](crewai.md) is more manageable.
- **Security record**: the GitHub advisories API lists 246 advisories for the repository (22 critical, 105 high), 232 of them published in 2026. Many critical ones are remote code execution or sandbox escapes through the Code, Expression, Git, Merge and XML nodes; CVE-2026-21858 (CVSS 10.0) is unauthenticated file access through webhook request handling. Inferred: anyone allowed to edit workflows comes close to running code on the host, so editor access deserves the same care as shell access, and a self-hosted instance needs prompt upgrades. A high count also reflects active disclosure; it is not a comparison with peers.
- **Data reach**: workflows hold credentials for every connected system; Gateway calls send prompt content to providers under n8n's account; a self-hosted Assistant with Daytona sends workflow data to a third party.
- **Vendor claims to weight**: "Trusted by Fortune 500 companies" and the 212k GitHub stars are vendor- or popularity-based signals, not production evidence; the "independent technical evaluation" of agent development tools linked from n8n's `llms.txt` is hosted by n8n.
- **Alternatives**: [Flowise](flowise.md) (Apache-2.0, LLM-centred builder; ⚠️ archived 2026-08), [Sim](sim.md), [Gumloop](gumloop.md) and [Relay.app](relay-app.md) (⚠️ shut down Sept. 2026) in the same family; Make, Zapier, Activepieces and Dify are not yet in the census.

## Source
- Product and pricing pages: https://n8n.io/, https://n8n.io/pricing/
- Licence: https://github.com/n8n-io/n8n/blob/master/LICENSE.md, licence FAQ https://docs.n8n.io/sustainable-use-license/
- Docs: Gateway credits https://docs.n8n.io/deploy/use-n8n-cloud/gateway-credits, Use Gateway credits https://docs.n8n.io/build/understand-workflows/use-gateway-credits, Assistant credits https://docs.n8n.io/deploy/use-n8n-cloud/assistant-credits, Set up n8n Assistant https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-n8n-assistant
- GitHub API: repository metadata, releases, security advisories (all pages) for `n8n-io/n8n`

*(verified on 2026-11-30)*
