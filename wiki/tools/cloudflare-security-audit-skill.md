---
tool: "Security Audit Skill (Cloudflare)"
title: "Security Audit Skill (Cloudflare)"
themes: [security, multi-agent]
type: "Skill (any coding agent with parallel sub-agents) + Node validators"
url: https://github.com/cloudflare/security-audit-skill
pricing_model: "Open-source (MIT), free"
llm_cost: "Built-in — runs in your coding agent's model and subscription; the validators are local Node scripts with no LLM"
objectives: [code-generation]
family: "AI security audit of code"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Cloudflare's security-audit skill (MIT) for any coding agent with parallel sub-agents: six phases (reconnaissance, coverage-led hunting, adversarial validation by a fresh agent, schema-checked findings, independent record verification, report), coverage ledger across runs, core attack classes plus 10 domain hunting guides. ⚠️ 78.5k stars on 13 commits by 3 contributors, no push since 2026-09-14; needs an OS-enforced sandbox to confirm anything; heavy multi-agent token use"
---

# Security Audit Skill (Cloudflare)

**In one sentence** — skill that turns a coding agent into a security auditor: isolated sub-agents map the codebase, hunt by attack class against a coverage ledger, and a separate verifier tries to disprove every candidate before it is reported.

## Type & integration
- **Install**: `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit` (add `--global` for all projects). Triggered by requests such as "security audit this codebase"; direct audit requests run the full mode, security questions run a lighter guidance mode.
- **Six phases**: (1) reconnaissance → `architecture.md` and `coverage-ledger.json`; (2) coverage-led hunting by isolated hunters, with coverage critics looking for gaps; (3) candidate validation by a fresh verifier that tries to disprove each candidate; (4) structured `findings.json` checked against `report-schema.json`; (5) independent verification of final source claims; (6) `REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`.
- **Verdicts**: `confirmed` (complete source trace and bounded observed result), `needs_validation` (an exact unresolved fact, no severity), `rejected` (disproved).
- **Attack-class guides**: web protocol and auth, client side, AI and LLM (prompt injection, agent tools, output handling), supply chain and release, cloud and deployment, memory safety and binaries, RPC and messaging, resource exhaustion, data isolation, desktop/mobile/local IPC.
- **Runs are additive**: later runs read prior ledgers and findings to target gaps and re-check changed source. Output defaults to `~/security-audit-skill/<repo>/run-<N>`, outside the repository.
- **Requirements**: an agent with tool use and parallel sub-agents; Node.js for the validators; an OS-enforced sandbox (no network, allowlisted environment, resource limits, scratch-only writes) for running target code — without it, leads stay `needs_validation`.

## Pricing model
**Open-source, MIT** (LICENSE "Copyright (c) 2025-2026 Cloudflare, Inc." + GitHub API), free.

## LLM cost
- **🟢 Built-in**: all reasoning runs in your agent's model and login; the two validators (`validate-findings.cjs`, `validate-coverage-ledger.cjs`) are zero-dependency Node scripts.
- **Context and token cost** (inferred from file sizes, not measured): the core path (`SKILL.md`, reconnaissance, hunting, attack classes, validation and reporting) is about 94 KB of instructions, all guides together about 183 KB; each parallel sub-agent loads part of it, then reads source. A full audit is many sub-agent sessions; the README's "a single run found roughly half of the vulnerabilities that repeated runs found in total" means full coverage takes several runs (Cloudflare test runs, vendor-reported).

## What it's for
A structured, repeatable security audit of one repository with the coding agent you already pay for, when you want evidence-backed findings and an explicit list of what remains unverified rather than a flat list of suspicions.

## Notes
- **Popularity, to weight**: 78.5k GitHub stars on a repository created 2026-06-18 with 13 commits from 3 contributors and no push since 2026-09-14 — stars measure attention, not audit quality. No published detection or false-positive figures.
- **Same-model verification**: "the agent that checks a finding is never the agent that found it" removes the finder's context, not the model's blind spots — see [heterogeneous reviewers](../concepts/heterogeneous-reviewers.md).
- **Solid parts**: schema-validated findings, a coverage ledger that makes gaps explicit, the rule that defence-in-depth gaps are hardening notes rather than vulnerabilities, and the refusal to execute target code outside a sandbox.
- **Origin**: the README presents it as the single-repo seed of Cloudflare's fleet-wide vulnerability harness, described in the blog post *Build your own vulnerability harness*.
- **Alternatives**: [Codex Security](codex-security.md) (CLI with cost limits and patch verification, OpenAI models); [Claude Security plugin](claude-security-plugin.md) (Anthropic, proprietary, Claude Code only, SARIF output and patch files); Claude Code's built-in `/security-review` for a lighter diff review; [Shannon](shannon.md) to prove findings by exploitation against a running app.

## Source
- Repo & README: https://github.com/cloudflare/security-audit-skill (GitHub API: `license.spdx_id` MIT, not archived, created 2026-06-18, last push 2026-09-14; contributors API: 3 contributors, 13 commits); raw LICENSE (MIT)
- Repository tree sizes (GitHub trees API)
- Blog: https://blog.cloudflare.com/build-your-own-vulnerability-harness (cited, not read)

*(verified on 2026-11-26)*
