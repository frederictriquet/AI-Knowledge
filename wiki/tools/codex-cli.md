---
tool: "Codex CLI"
title: "Codex CLI"
themes: [frameworks-tooling, security]
type: "CLI"
url: https://github.com/openai/codex
pricing_model: "Open-source CLI (Apache-2.0); usage through a ChatGPT plan (Plus $20, Pro from $100, Business $20/user/month billed annually) or an OpenAI API key"
llm_cost: "Built-in to an existing ChatGPT plan (usage allowance with 5-hour and weekly limits), extendable with purchased credits; or an API key at standard API rates, a custom provider (`model_providers`, own key) or a local model via `--oss` (Ollama, LM Studio)"
objectives: [code-generation]
family: "Coding agents & IDEs"
eco_icons: "🔓🔁💳"
llm_cost_icons: "🟢💸🔑"
summary: "OpenAI's terminal coding agent (Apache-2.0, Rust), also behind the IDE extension and desktop app. OS-level sandbox with permission profiles (workspace writes, network off by default, domain proxy). Runs on a ChatGPT plan allowance (Plus $20, Pro from $100) extendable with credits, or an API key at API rates; cloud features need ChatGPT sign-in. Custom providers and local models (Ollama, LM Studio) configurable"
---

# Codex CLI

**In one sentence** — OpenAI's open-source coding agent that runs in the terminal on the user's machine, explores and edits the repository and runs commands inside an OS-level sandbox, billed against a ChatGPT subscription allowance or an OpenAI API key.

## Type & integration
- CLI installed with a script (`curl -fsSL https://chatgpt.com/codex/install.sh | sh`), npm (`@openai/codex`), Homebrew or release binaries; releases are tagged `rust-v…` (latest `rust-v0.177.4`, 2026-12-12). The same agent backs the IDE extension (VS Code, Cursor, Windsurf) and the desktop app (`codex app`); Codex Web is the separate cloud agent.
- **Sandbox**: commands run under a permission profile enforced by the OS (Seatbelt on macOS, bubblewrap and seccomp-bpf on Linux, MXC on Windows). The default `:workspace` profile allows writes in the workspace with `.git` and `.codex` read-only, broad reads and no network; profiles add `read`/`write`/`deny` paths and domain allow/deny rules enforced by a local proxy. Requests for extra permissions go to the user or to an automated reviewer. `codex sandbox` applies a profile to any command. See [Agent containment](../concepts/agent-containment-sandboxing.md).
- Configuration in `config.toml` with layered precedence; administrators constrain choices through `requirements.toml` (for example the allowed permission profiles).
- API-key mode targets CI and automation; the docs warn against exposing Codex execution in untrusted or public environments.

## Pricing model
- CLI: free, Apache-2.0 (GitHub API `license.spdx_id`).
- Usage through ChatGPT plans (developers.openai.com/codex/pricing): Plus $20/month (CLI, IDE, web, iOS, cloud code review and Slack integration); Pro at $100, $200 or $500/month; Business $20/user/month billed annually ($25 monthly, 2+ users); Enterprise & Edu on quote. Free ($0) and Go ($8) list Codex only in the desktop app with GPT-6 Luna, subject to rollout.
- Eligible plans extend usage with credits or USD usage-based billing.

## LLM cost
- **Existing subscription 🟢**: signing in with ChatGPT draws on the plan's usage allowance, with no separate LLM bill. OpenAI gives ranges, not fixed limits: local messages per 5-hour window on Plus range from 18–150 (GPT-6.3 Astra) to 350–3,000 (GPT-6 Luna); weekly limits may also apply; Pro has no 5-hour limit. Fast and Ultrafast modes multiply consumption (2x to 8x depending on model and mode). Cloud tasks use more allowance than local messages.
- **Credits 💸**: beyond the allowance, purchased credits or pay-as-you-go are billed by consumption at OpenAI's token rates.
- **API key 🔑**: `codex login --with-api-key` bills standard OpenAI API rates and excludes cloud features (GitHub code review, Slack).
- **Other providers 🔑**: `model_providers.<id>` defines a custom provider (`base_url`, `env_key`), billed by that provider on your key; `--oss` runs a local model through Ollama or LM Studio (`oss_provider`) at no API cost. Enterprise deployments can route through Amazon Bedrock or an organization gateway. Provider keys are ignored in a project-local `.codex/config.toml` and belong in user-level config.

## What it's for
Agentic coding in the terminal or IDE for teams already on ChatGPT plans: the agent explores the repository, edits files and runs builds and tests inside a configurable sandbox, with the same agent available in CI through an API key.

## Notes
- **Sandbox limits stated by OpenAI**: broad default reads leave secrets outside the workspace readable; code planted in ignored directories such as `node_modules` can run outside the sandbox through the editor; deny globs are expanded at launch; stdio MCP servers are not sandboxed by default; wildcard domains or DNS access still permit exfiltration.
- **Unpredictable allowance**: OpenAI states that similar tasks consume different amounts (model, context, reasoning, tool use, caching), so plan capacity is hard to forecast; check the usage dashboard rather than the estimates.
- **Vendor focus**: cloud features (Codex Web, GitHub code review, Slack) and the ChatGPT allowance are OpenAI-only; custom and local providers cover the local agent. For tools built around many providers see [Aider](aider.md), [Continue](continue.md) or [Kilo Code](kilo-code.md). [Codex Security](codex-security.md) is the separate security-audit product built on Codex.
- **Popularity figure**: 138,238 GitHub stars on 2026-12-13 (GitHub API); stars measure attention, not fitness.

## Source
https://github.com/openai/codex (README, LICENSE) · GitHub API `repos/openai/codex` and `releases/latest` · https://developers.openai.com/codex/pricing (`.md` version) · https://developers.openai.com/codex/auth (`.md` version) · https://developers.openai.com/codex/config-reference (`.md` version: `model_providers`, `oss_provider`) · OpenAI, "Inside the Codex sandbox" (2026-11-18). *(verified on 2026-12-13)*
