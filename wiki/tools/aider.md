---
tool: "Aider"
title: "Aider"
themes: [frameworks-tooling, rag-context]
type: "CLI"
url: https://aider.chat/
pricing_model: "Open-source (Apache-2.0), free; no paid tier"
llm_cost: "BYOK — your API key for almost any provider (Anthropic, OpenAI, DeepSeek, OpenRouter, Bedrock, Vertex…) or a local model (Ollama, LM Studio); a GitHub Copilot OAuth token bills calls to the Copilot subscription"
objectives: [code-generation]
family: "Coding agents & IDEs"
eco_icons: "🔓"
llm_cost_icons: "🔑🟢"
summary: "⚠️ Slowing: last release 0.86.2 (Feb 2026), no commit since May 2026. Terminal pair-programming CLI (Apache-2.0): you add files to the chat, it edits them and git-commits each change; tree-sitter repo map ranked by graph within a token budget (1k default), architect/editor model split, lint/test loop. BYOK any provider or local model, or a Copilot subscription token"
---

# Aider

**In one sentence** — open-source terminal pair programmer that edits the files you add to the chat, commits each change to git, and gives the model a token-budgeted map of the rest of the repository built with tree-sitter.

## Type & integration
- Python CLI (`python -m pip install aider-install && aider-install`; PyPI `aider-chat` requires Python ≥3.10, <3.13). Runs in the repository; `aider --model sonnet --api-key anthropic=<key>`.
- **Working model**: the user chooses which files enter the chat; Aider edits them and, by default, commits every change with a generated message (`--no-auto-commits` disables it; attribution flags such as `--attribute-co-authored-by` control authorship). Undo goes through ordinary git.
- **Chat modes**: `code`, `ask` (discuss without editing), `architect` (an architect model proposes the change, an editor model writes the edits), `help`.
- **Repository map**: tree-sitter extracts definitions and references, a graph ranking over file dependencies keeps the most-referenced symbols, and the result is fitted into `--map-tokens` (default 1k tokens). The docs note the map "does expand the repo map significantly at times", for example when no file has been added yet. Replaced an earlier ctags-based map.
- **Lint & test loop**: `--lint-cmd`, `--test-cmd` and `--auto-test` run the project's checks after each edit and feed failures back to the model.
- Also: watch mode driven by code comments from any IDE, images and web pages as context, voice input, a browser UI, and a copy/paste bridge to web chat interfaces.

## Pricing model
Free, Apache-2.0 (GitHub API `license.spdx_id`). No hosted offer or paid tier.

## LLM cost
- **BYOK 🔑**: you pass a key per provider; Aider supports almost any API through its model layer, plus local models at no API cost.
- **Copilot subscription 🟢**: the docs describe using a GitHub Copilot OAuth token as an OpenAI-compatible key against `api.githubcopilot.com`; "Calls made through aider are billed through your Copilot subscription", and Aider still prints estimated costs.
- Aider prints the token count and estimated cost of each exchange. The repo map is resent with every request, so its budget is paid on every turn unless prompt caching covers it; `--cache-prompts` is off by default.

## What it's for
Directed edits where the developer knows which files are involved and wants each change as a reviewable git commit, with any model including local ones. The architect/editor split pairs a strong reasoning model with a cheaper editing model.

## Notes
- **Maintenance status**: last PyPI release 0.86.2 on 2026-02-12 (previous 0.86.1 in August 2025); last commit on `main` 2026-05-22, none since as of 2026-12-08; 2,034 open issues. Commits since September 2025 are mostly by the author, Paul Gauthier. The homepage still recommends Claude 3.7 Sonnet, o1 and GPT-4o. Check activity before adopting it for long-term use.
- **Less autonomous than agentic CLIs**: the workflow centers on files the user adds; Aider suggests shell commands (on by default) behind a confirmation that `--yes-always` removes. Claude Code, Codex CLI and OpenCode instead explore the repository and run tools in a loop; [Continue](continue.md) and [Kilo Code](kilo-code.md) work from the IDE.
- **Self-reported figures**: the homepage shows "GitHub Stars 44K" (the GitHub API reports 50,402 on 2026-12-08), "Installs 6.8M", "Tokens/week 15B" and "Singularity 88%" (share of Aider's own code written with Aider); none is independently verified. Aider publishes its own code-editing leaderboards; they are run by the vendor.
- **Repo map limits**: tree-sitter sees syntax, not types or imports, so references are name matches; quality depends on each language's grammar and tag queries. See [CodeGraph](codegraph.md) and [Serena](serena.md) for other ways to give an agent a structural view.
- **Analytics**: opt-in; when no flag is given, a random subset of users is asked to opt in. The docs state code, chats, keys and personal data are never collected. `aider --analytics-disable` turns it off permanently.

## Source
https://aider.chat/ (home, `docs/llms.html`, `docs/llms/github.html`, `docs/usage/modes.html`, `docs/git.html`, `docs/usage/lint-test.html`, `docs/more/analytics.html`, `docs/repomap.html`, blog post 2023-10-22 "repomap") · GitHub API `repos/Aider-AI/aider` (license, stars, open issues, releases, commits) · PyPI `aider-chat` JSON. *(verified on 2026-12-08)*
