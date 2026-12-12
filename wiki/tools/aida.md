---
tool: "AIDA (AI-Driven Security Assessment)"
title: "AIDA (AI-Driven Security Assessment)"
themes: [security]
type: "Autonomous pentest agent (CLI + web dashboard)"
url: https://github.com/Vasco0x4/AIDA
pricing_model: "Open-source (AGPL v3), free — community project, self-hosted"
llm_cost: "Model-agnostic — drives an existing agent CLI on its own login (Claude Code by default, Codex, Kimi, Qwen) WITHOUT an LLM API key (🟢); a token is needed only for an external OpenAI-compatible endpoint (--base-url, optional, 🔑)"
objectives: [production]
family: "Domain-specialized autonomous agents"
eco_icons: "🔓"
llm_cost_icons: "🟢🔑"
summary: "Open-source autonomous pentest agent (AGPL v3, v1.1.0) wiring an LLM via MCP to a Docker pentest container (built-in `aida-pentest`, or Exegol for 400+ tools) with Python payloads; recon → exploitation → CVSS 4.0 scoring. Drives Claude Code (default), Codex, Kimi or Qwen on their own login — **no LLM API key** — or an OpenAI-compatible endpoint. Fully self-hosted. ⚠️ Authorized testing only; commands auto-approved by default in container mode; optional localhost mode runs commands on the host"
---

# AIDA (AI-Driven Security Assessment)

**In one sentence** — autonomous penetration-testing agent that turns any LLM into a pentester: you set the scope, the agent does reconnaissance, exploitation and vulnerability mapping, and you review the findings.

> 🔐 **Usage frame**: a **dual-use offensive security** tool, intended for **authorized penetration testing** (pentest engagements, research, CTF, labs). Use only on systems for which you have explicit authorization.

## Type & integration
**CLI launcher + web dashboard** (`http://localhost:31337`). **Python** backend, **React** frontend, PostgreSQL, all started by `./start.sh` in Docker. The agent acts through **MCP tools**: `execute()` (command in the pentest container), `python_exec()`, HTTP manipulation, credential storage with placeholder injection, `add_card()` (finding with automatic **CVSS 4.0** score).

**Execution environments**:
- **Container mode** (default): the built-in `aida-pentest` container (~2 GB, standard Linux pentest tools: nmap, sqlmap, ffuf…); **400+ tools only with [Exegol](https://github.com/ThePorgs/Exegol)** (third-party container, switchable from the dashboard).
- **Localhost mode** (`./start.sh --localhost`): commands run **on the host** with the user's own privileges through a host daemon (`aida-host-agent`, Unix socket + shared-secret token); defaults to **closed** approval (every command needs a click).
- `./start.sh --lan`: dashboard shared on the local network (HTTPS, self-signed).

**Clients**: Claude Code (`python3 aida.py`, default), OpenAI Codex CLI (`--cli codex`), Kimi Code CLI, Qwen (auto-detected), external OpenAI-compatible API (`--base-url`); Claude Desktop, ChatGPT Desktop and Gemini CLI via MCP config.

## Pricing model
**Open-source, AGPL v3 license**, free. Community project (author: Vasco0x4); no commercial offering, no hosted service. Version **v1.1.0** (2026-04-15); dependency and feature commits through 2026-09.

## LLM cost
**Model-agnostic, LLM API key *not* required** 🟢🔑 — AIDA embeds no LLM:
- **Agent CLIs** (Claude Code, Codex, Kimi, Qwen) → AIDA launches the CLI, which uses **its own login/subscription** (🟢); the setup screen only asks to install and log in to the CLI (`codex login`…).
- **External OpenAI-compatible endpoint** via `--base-url` → that endpoint's key (🔑). **Optional.**
- The `api-key` in `.aida/api-key` / `AIDA_TOKEN` is **not an LLM key**: it authenticates the CLI to **AIDA's own backend, which runs locally** (`DEFAULT_BACKEND = http://localhost:8000/api` in `aida.py`; interactive login, key valid 1 year). `--mcp-api-key` is the bearer for the HTTP MCP transport.

⚠️ An autonomous pentest chains **many iterations** (scans, payloads, retries) → large token usage, charged to the CLI's subscription quota or to the endpoint's bill.

## What it's for
Automate vulnerability assessments on web apps, APIs and infrastructure: reconnaissance, scanning, exploitation, post-exploitation, orchestrated by the LLM with a human review of findings. Target: pentesters, red teams, security research — in authorized environments.

## Notes
- **Family 10 (domain-specialized autonomous agents)**: an agent dedicated to a discipline (offensive security), distinct from coding agents (family 1) and "capability" MCP servers (family 9, e.g. [Firefox DevTools MCP](firefox-devtools-mcp.md)). AIDA *consumes* tools via MCP, but as an **end-to-end domain agent**.
- ⚠️ **Autonomy by default**: in container mode, command approval defaults to **open** — the LLM runs commands against the target without per-command confirmation. Scope discipline (exclusions in the assessment, e.g. "no brute-force on /login") is a prompt, not an enforcement.
- ⚠️ **Localhost mode removes the isolation**: the LLM acts with your shell's privileges on your real filesystem; closed approval is the only guardrail.
- ⚠️ The project says to **run locally or on a LAN, never expose the dashboard publicly**; hardening listed by the author: Docker socket proxy, path-traversal prevention, localhost-only DB.
- **Track record — author-reported**: the README lists CVEs found with "Claude + AIDA" (e.g. CVE-2026-49869, CVSS 10.0, Kestra; Appsmith advisories). Attribution to the tool is the author's claim; the share of human work is not stated.
- Same author: [Neo-AI](neo-ai.md) (AI assistant for the Linux terminal; ⚠️ repo archived). Sibling autonomous pentester: [Shannon (Keygraph)](shannon.md) (white-box, open-core).
- Small project: ~508★, 83 forks, single maintainer plus occasional contributors.

## Source
- Repo & README: https://github.com/Vasco0x4/AIDA (GitHub API: `license.spdx_id` AGPL-3.0, not archived, no redirect, last push 2026-10-21, release v1.1.0 2026-04-15)
- `aida.py` (backend URL, token resolution, supported CLIs) and `Docs/INSTALLATION.md` (Localhost Mode)

*(verified on 2026-11-02)*
