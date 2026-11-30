---
tool: "Codex Security (OpenAI)"
title: "Codex Security (OpenAI)"
themes: [security, evaluation]
type: "CLI (cs / codex-security) + TypeScript SDK + Codex plugin + GitHub Action; hosted Daybreak Defense Factory"
url: https://github.com/openai/codex-security
pricing_model: "Open-source CLI/SDK (Apache-2.0), free. Hosted Daybreak Defense Factory / Codex Security Cloud: plan and price not documented (❓)"
llm_cost: "ChatGPT sign-in (draws on the Codex allowance of your plan) or your own key: OpenAI API, Amazon Bedrock, Vertex AI, OpenRouter, Fireworks AI, Cheaper Inference. No cost limit unless --max-cost is set"
objectives: [code-generation]
family: "AI security audit of code"
eco_icons: "🔓"
llm_cost_icons: "🟢🔑"
summary: "OpenAI's security scanner for a codebase (Apache-2.0 CLI/SDK, Codex plugin, GitHub Action): standard or deep scans of a repo, paths or a diff, validation of each finding, patch generation and fix verification, SECURITY.md and threat models, imports from Trivy/Snyk/Wiz/SonarQube. Runs on a ChatGPT login or an API key. ⚠️ Pre-1.0 (npm 0.11.0); no cost cap by default; some findings gated behind Trusted Access for Cyber"
---

# Codex Security (OpenAI)

**In one sentence** — OpenAI's agent-driven code security scanner: a coordinator and investigator subagents hunt vulnerabilities in a repository, independent reviewers check the claims, and the tool then proposes and verifies patches.

## Type & integration
- **Surfaces**: the Codex Security plugin inside Codex; the CLI (`npm install -g @openai/codex-security`, then `cs login` and `cs scan .`; Node 22.13+/24/26 and Python 3.10+); a TypeScript SDK; a GitHub Action (weekly scan example); Docker Compose bulk scans; the hosted Daybreak Defense Factory (GitHub app, scheduled scans, team triage).
- **Scans**: whole repo, selected paths, or `--diff origin/main`; **Standard** or **Deep** mode (deep repeats standard scans and deduplicates); `--max-time` advisory investigation time; multi-repository and component plans.
- **After the scan**: validate candidate findings, generate patches, verify an existing fix, classify severity against your own rubric, suggest owners from Git history.
- **Policy**: `cs policy` drafts or updates `SECURITY.md` and saves threat models outside the repository; scans read existing `SECURITY.md` files as guidance.
- **Integrations**: import findings from Trivy, Snyk, Wiz, SonarQube Cloud, GitHub, Endor Labs; export SARIF/JSON/CSV; track in Linear, Jira or GitHub.

## Pricing model
- **CLI and SDK**: **Apache-2.0** (LICENSE + GitHub API), free; npm `@openai/codex-security` 0.11.0 (2026-11-24), first published 2026-07-28.
- **Daybreak Defense Factory / Codex Security Cloud**: optional hosted service; ❓ the docs consulted name no eligible plan or price ("when Codex Security Cloud is available to your account").

## LLM cost
- **🟢 ChatGPT sign-in**: scans draw on your Codex allowance; the progress view shows the percentage of the allowance window used.
- **🔑 Own key**: `OPENAI_API_KEY` / `CODEX_API_KEY` (required in CI), Amazon Bedrock, Vertex AI, OpenRouter, Fireworks AI, Cheaper Inference.
- **Cost drivers**: the coordinator runs at high reasoning effort with investigator subagents and low-effort reviewers; deep scans repeat standard scans. **No cost limit unless set**: `--max-cost USD` stops workers once the estimate passes the limit, and in-flight requests can finish above it. Estimates use standard API list prices and exclude ChatGPT allowance and discounts. The GitHub Action example sets an estimated $5 limit per scan.

## What it's for
A security pass over a repository or a change set before release, with validated findings and candidate patches, for teams already on Codex or the OpenAI API — locally, in CI, or across many repositories.

## Notes
- **Maturity**: pre-1.0, frequent releases, and features removed between versions (the local `serve` dashboard is gone).
- **Access gating**: some cybersecurity requests and protected findings require OpenAI's Trusted Access for Cyber (Daybreak programs); a policy refusal stops a deep scan's retries and keeps partial results.
- **Claims**: the README publishes no detection rate or false-positive measurement. The independent reviewers are fresh model calls, often from the same model family as the finder — see [heterogeneous reviewers](../concepts/heterogeneous-reviewers.md).
- **Alternatives**: Claude Code's built-in `/security-review` for a diff review inside Claude Code; Anthropic's [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) GitHub Action (MIT, Claude API key, no push since 2026-02-11, default model Opus 4.1); the [Cloudflare security-audit skill](cloudflare-security-audit-skill.md) for any agent; the [Claude Security plugin](claude-security-plugin.md) (Anthropic, proprietary, Claude Code only, SARIF output and patch files); [Shannon](shannon.md) to prove findings by exploiting a running app; per-PR reviewers in the AI code review family.

## Source
- Repo & README: https://github.com/openai/codex-security (GitHub API: `license.spdx_id` Apache-2.0, not archived, created 2026-07-13, last push 2026-11-26); raw LICENSE (Apache License 2.0)
- `sdk/typescript/docs/cli.md` — authentication, providers, progress and cost, `--max-cost`
- Docs: https://learn.chatgpt.com/docs/security (Daybreak Defense Factory, plugin, CLI, SDK), https://learn.chatgpt.com/docs/security/setup
- npm: `@openai/codex-security` (0.11.0)

*(verified on 2026-11-26)*
