---
tool: "Ansvar Compliance MCP (suite)"
title: "Ansvar Compliance MCP (suite)"
themes: [rag-context, governance-alignment-ops]
type: "Suite of MCP servers (regulatory / legal data sources)"
url: https://github.com/Ansvar-Systems
pricing_model: "Hosted Ansvar Gateway (Free €0 / Solo €29 / Premium €249 per seat / Team €490 per seat, €35 per extra run) + public Apache 2.0 connectors, mostly archived (141 of 151 org repos). Vendor: Ansvar Systems AB (Sweden)"
llm_cost: "No LLM — verbatim retrieval of official text; BYO client (Claude, Cursor…)"
objectives: [production]
family: "Specialized knowledge & data sources (MCP servers)"
eco_icons: "🎁🔁"
llm_cost_icons: "🟢"
summary: "⚠️ Open-source servers archived (141 of 151 public repos, including the EU flagship); the maintained fleet is not public. MCP servers (Ansvar AI, Stockholm) exposing the *verbatim* text of regulations: EU (GDPR, AI Act, DORA, NIS2…), per-country law (UK, FR, DE…), data protection/cybersecurity/competition/finance by authority. Zero LLM summarization (client-side BYOK); hosted Gateway Free €0 / Solo €29 / Premium €249 per seat / Team €490 per seat. US scope removed (404)"
---

# Ansvar Compliance MCP (suite)

**In one sentence** — a family of MCP servers (by **Ansvar AI**, Stockholm) that give AI agents *structured, verbatim* access to official regulatory and legal texts — you ask in natural language and get the **exact official text**, not an LLM-generated summary. The public open-source repos are archived; the flagship README points to the maintained `ansvar-mcp-fleet`, which is not public.

> This note covers the **whole suite**. The best-known entry point is `EU_compliance_MCP`; the org's public repos hold analogous servers per country and authority, and 141 of its 151 public repos are archived (GitHub API).

## Type & integration
**MCP servers** (read-only) queryable from Claude Code, Claude Desktop, Cursor, Cline, and any MCP-compatible client. Two data architectures depending on the server:
- **Embedded database** (SQLite FTS5) holding the verbatim text (e.g. the EU one, based on EUR-Lex), with daily freshness checks.
- **Live government APIs** for some scopes (e.g. eCFR.gov, California LegInfo, regulations.gov for the US servers, which return 404 — see Notes).

Common principle: **zero LLM summary / paraphrase**, serving citable official text. Mostly written in TypeScript. GitHub org: `Ansvar-Systems` (**151 public repos, 141 archived**, GitHub API), vendor **Ansvar AI** (ansvar.eu — "cited answers for compliance, legal, and security teams").

## Coverage (catalogue excerpts)
Catalogue of the public repos, most of them archived; the coverage of the non-public fleet is ❓.
- **EU — `EU_compliance_MCP`** (flagship, archived; last push 2026-07-22): ~49–61 regulations (GDPR, **AI Act**, DORA, NIS2, MiFID II, eIDAS, MDR, Chips Act…), thousands of articles/recitals/definitions + **ISO 27001 / NIST CSF** mappings.
- **National law by country**: UK (`UK-law-mcp`, 3,243 acts), Luxembourg (4,551), Ireland (3,972), France (Civil/Criminal/Labor Codes), Germany, Italy, Spain, Netherlands, Sweden, Finland, Denmark, etc.
- **Data protection by authority**: CNIL-like per country — ICO (UK), AEPD (ES), Garante (IT), BfDI/BfD (DE), CNPD, IMY (SE), DPC (IE), FDPIC (CH)…
- **Cybersecurity by authority**: BSI (DE), NCSC (UK/IE/FI), CCN-CERT (ES), MSB (SE), CIRCL (LU)…
- **Competition**, **financial regulation** (BaFin, CNMV, FI, MFSA…) and **energy** by country.

## Pricing model
- **Public MCP connectors, Apache 2.0 license** (a few repos under `NOASSERTION`), self-hostable for free, but **141 of the 151 public repos are archived** (no further updates). The `EU_compliance_MCP` README points to `ansvar-mcp-fleet`, which returns 404 (not public). Gateway + licensed data = proprietary.
- **Ansvar Gateway** (hosted, 100% EU/Hetzner, OAuth), per ansvar.eu/pricing: **Free €0** = 100 searches/day per seat (concurrency 1, B2B account + VAT required); **Solo €29**; **Premium €249 per seat** (/month, or €2490/year, ~5000 searches/day/seat); **Team €490 per seat** (€35 per extra run); **Company** on quote. Advisory from €2000.
- Free tier = **100 requests/day per seat** (per ansvar.eu/limits, checked 2026-06-15).

## LLM cost
**No LLM** 🟢 — no inference: the servers retrieve and present the official text. You bring your client (BYO Claude/Cursor subscription); the LLM cost is that client's, not the servers'. The value = **fidelity** (exact, citable text), not generation.

## What it's for
An "AI-readable" compliance/legal reference for anyone building products for European markets (and beyond): searching, cross-referencing and citing regulations directly inside the agent. Mappings to frameworks (ISO/NIST), audit artifacts, sector-based applicability rules.

## Notes
- **Family 8 (knowledge sources via MCP)**: the archetype of the category. A technical cousin of [Polaris (polarismcp.com)](polaris.md)/[Cavemem](cavemem.md) (SQLite FTS5 + local MCP) but on **business domains** (law/regulation) instead of code.
- ⚠️ **Vendor disclaimer**: the *control mappings* are "interpretive aids, not official guidance" — verify against official sources, consult a lawyer. An aid tool, **not legal advice**.
- ⚠️ **US scope removed**: `US_Compliance_MCP` and `US-law-mcp` (HIPAA, CCPA, GLBA, FERPA, COPPA, SOX, FDA 21 CFR Part 11) are referenced by search engines but return **HTTP 404** (deleted/renamed/private as of 2026-06-15). Watch if they reappear.
- ⚠️ **Longevity for a reader choosing today**: the public servers are archived, so a self-hosted copy freezes code and regulatory content at its archive date (EU flagship: last push 2026-07-22), and the "daily freshness checks" get no fixes. The maintained `ansvar-mcp-fleet` is not public; the vendor's commercial offer is the hosted Gateway: a dependency on one small vendor.

## Source
- GitHub org: https://github.com/Ansvar-Systems (151 public repos, 141 archived) · flagship (archived): https://github.com/Ansvar-Systems/EU_compliance_MCP · `ansvar-mcp-fleet` (named in the flagship README; 404) · npm: `@ansvar/eu-regulations-mcp`
- Vendor: https://ansvar.eu/ (Ansvar AI, Stockholm) · https://ansvar.eu/pricing
- MCP directories: mcpservers.org, lobehub, pulsemcp

Coverage details and US scope (404) from the GitHub API, READMEs and web search, checked 2026-06-15.

*(verified on 2026-12-08 — GitHub API, EU_compliance_MCP README, ansvar.eu/pricing)*
