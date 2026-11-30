---
tool: "SkillSpector (NVIDIA)"
title: "SkillSpector (NVIDIA)"
themes: [security, tools-function-calling]
type: "CLI + Python library (LangGraph workflow); optional MCP server; Pi and OpenCode extensions; Docker image"
url: https://github.com/NVIDIA/SkillSpector
pricing_model: "Open-source (Apache-2.0), free. No hosted offer"
llm_cost: "Static scan (--no-llm) uses no LLM. Optional semantic pass: local agent CLI login (claude, gemini, opencode) or your own API key (OpenAI, Anthropic, Bedrock, Gemini, NVIDIA Build, Azure, any OpenAI-compatible endpoint), or a local model through Ollama"
objectives: [code-generation, production]
family: "Agent & LLM app security testing"
eco_icons: "🔓"
llm_cost_icons: "🟢🔑"
summary: "Security scanner for agent skills and MCP servers (Apache-2.0, NVIDIA): static pass (71 patterns in 17 categories, AST, YARA, OSV.dev lookups) plus an optional LLM pass on your agent login or API key; 0–100 risk score, SARIF output, baseline suppression, MCP Registry snapshot diffs. ⚠️ No published evaluation of its own detection rate ('high recall, moderate precision' is self-assessed); default Anthropic model is Opus"
---

# SkillSpector (NVIDIA)

**In one sentence** — scanner that answers "is this skill safe to install?" by running static analyzers and an optional LLM review over an agent skill, a skill collection or an MCP server before it reaches your coding agent.

## Type & integration
- **Install**: `pip install skillspector` (or `uv tool install`), Python 3.12–3.13 for prebuilt YARA wheels; `skillspector[mcp]` adds an MCP server. Docker image for a no-Python install. Pi and OpenCode extensions scan from inside an agent session.
- **Inputs**: a local skill directory, a single `SKILL.md`, a Git repository, a URL or a zip; `--recursive` for a collection, a batch scanner, and diffs between two MCP Registry snapshots (`registry.modelcontextprotocol.io`).
- **Stage 1, static** (no LLM): 11 static analyzers covering 71 patterns in 17 categories (prompt injection, data exfiltration, privilege escalation, supply chain, excessive agency, system-prompt leakage, memory poisoning, tool misuse, anti-refusal, trigger abuse, dangerous code via AST, taint tracking, YARA signatures, MCP least privilege, MCP tool poisoning…), plus dependency CVE lookups against OSV.dev.
- **Stage 2, semantic** (optional): LLM analyzers re-read the skill for intent the patterns miss.
- **Output**: terminal, JSON, Markdown or SARIF 2.1.0; a 0–100 risk score with a recommendation; a baseline file so re-scans report only new findings; `--fail-on-incomplete` for CI gates.
- Part of NVIDIA's Verified Skills pipeline, which scans and signs skills before publishing them to NVIDIA's skills catalog.

## Pricing model
**Open-source, Apache-2.0** (LICENSE + GitHub API), free; PyPI package `skillspector` 2.13.7. No account, no hosted tier.

## LLM cost
- **Static scan**: no LLM, no token cost (`--no-llm`).
- **🟢 Agent login**: providers `claude_cli`, `gemini_cli` and `opencode_cli` call the local agent binary with its own authentication, so the semantic pass draws on that subscription.
- **🔑 API key**: OpenAI (default `gpt-5.4`), Anthropic (default `claude-opus-4-6`, `claude-sonnet-4-6` for the meta-analyzer), Bedrock, Gemini on Google Cloud, NVIDIA Build, MiniMax, Azure OpenAI, any OpenAI-compatible gateway; Ollama for a local model at no API cost. The `codex_cli` provider is disabled because its read-only sandbox can read host files.
- **Cost drivers**: the Anthropic default is an Opus model and SkillSpector sends no prompt-cache controls, so each scan pays full input price. The JSON report records provider-reported token usage per analyzer node (a local report field, not telemetry sent anywhere) so CI can compute cost; it attaches no price.

## What it's for
Vetting third-party skills and MCP servers before installing them in Claude Code, Codex, Gemini CLI or OpenCode, and gating a skill repository or an internal skill registry in CI.

## Notes
- **Figures to weight**: the README opens with "26.1% of skills contain vulnerabilities" and "5.2% show likely malicious intent", citing Liu et al. 2026, *Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale* (arXiv:2601.10338; the paper exists, its figures were not checked here). They describe the skill ecosystem, not SkillSpector's accuracy. The tool's own "high recall, moderate precision" is self-assessed; no precision/recall measurement is published. 27.7k GitHub stars since 2026-03-21.
- **A clean score is not a proof**: static patterns catch known shapes; the LLM pass is a judgment on untrusted text, and that text can itself target the reviewing model (inferred, not tested). Signature bundles are parsed for content, not verified (stated in the README).
- **Network**: the static scan still queries OSV.dev for dependency CVEs (optional local snapshots exist).
- **Why it matters**: a skill runs with the agent's permissions; a malicious one combines private data access, untrusted content and an exfiltration channel — see [lethal trifecta](../concepts/lethal-trifecta.md), [prompt injection](../concepts/prompt-injection.md), [agentic security](../concepts/agentic-security.md).
- **Neighbours**: [PyRIT](pyrit.md) attacks a running LLM application instead of inspecting a skill before install; [Burp MCP Server](burp-mcp-server.md) is a security tool an agent drives, not a check on the agent's own extensions.

## Source
- Repo & README: https://github.com/NVIDIA/SkillSpector (GitHub API: `license.spdx_id` Apache-2.0, not archived, created 2026-03-21, last push 2026-11-25); raw LICENSE (Apache License 2.0)
- `docs/INFERENCE_USAGE.md` (usage fields in the JSON report)
- PyPI: https://pypi.org/project/skillspector/ (2.13.7)
- Cited research: https://arxiv.org/abs/2601.10338

*(verified on 2026-11-26)*
