---
tool: "Claude Security plugin (Anthropic)"
title: "Claude Security plugin (Anthropic)"
themes: [security, multi-agent]
type: "Claude Code plugin (skills, agents, hooks, mod) + `claude-security` shell command + GitHub Action"
url: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security
pricing_model: "Proprietary (Anthropic, all rights reserved), free to install; limited revocable licence for internal use with Anthropic products only. Hosted Claude Security: public beta for Claude Enterprise, price not verified (❓)"
llm_cost: "Built-in in a Claude Code session (your plan's usage or your key); the `claude-security` shell command uses your Claude Code login, provider variables, gcloud or a credential command; the raw sandbox script and the GitHub Action need a Claude API key or a cloud provider (Bedrock, Vertex, Foundry). No spend cap documented"
objectives: [code-generation]
family: "AI security audit of code"
eco_icons: "🔒"
llm_cost_icons: "🟢🔑"
summary: "Anthropic's in-session version of Claude Security: agents map the repo, hunt by component and independent verifiers try to disprove each finding; reports in Markdown, JSONL and SARIF, triage of other scanners' SARIF, patch files never applied for you, threat model, attack-surface analysis, GitHub Action. ⚠️ Beta (v0.13.1), proprietary licence tied to Anthropic products; no isolation in a session; long multi-agent runs with no documented spend cap"
---

# Claude Security plugin (Anthropic)

**In one sentence** — plugin from Anthropic's official marketplace that runs a team of agents as security researchers on a repository or a diff, keeps only the findings that survive independent verification, and can turn them into patch files you apply yourself.

## Type & integration
- **Install**: `/plugin install claude-security@claude-plugins-official`, then `/reload-plugins`. Auto-update follows the marketplace setting (on by default for `claude-plugins-official`).
- **Jobs** (`/claude-security` menu or plain words): scan the codebase, scan changes (branch diff, PR diff, checked-out commit), triage an existing finding list (SARIF or a prior report, three agents per finding), suggest patches. Extra commands: `/claude-security:threat-model` (writes `.claude-security/threat-model.md` on your yes) and `/claude-security:attack-surface-analysis` (reachable-but-unneeded code, pre-login reachability, option combinations that switch off a security feature).
- **Scan effort**: `low` = one researcher for the whole target; `medium` = up to 48 components with one researcher each, plus a pass outside them; `high` = up to twice as many components (still 48 max), two researchers each, plus a cross-boundary pass. `--change-scan-effort high` on a diff adds researchers and also reports flaws older than the change.
- **Verification**: each candidate goes to verifiers told to disprove it from the code; a finding cannot claim more confidence than its verification earned, and the run's verification record is computed in code rather than stated by the model. A later scan re-checks the last verified report's findings on unchanged code.
- **Output**: `CLAUDE-SECURITY-<timestamp>/` with `RESULTS.md`, `RESULTS.jsonl` (stable finding ids across scans), `RESULTS.sarif` (SARIF 2.1.0), a revision stamp; credential values redacted by an agent (best effort). Patches: one `F<n>.patch` per finding in `patches/`, written only when independent reviewers vouch for fix, no new flaw, unchanged behaviour; nothing is applied, committed or pushed.
- **Other surfaces**: `claude-security` shell command in a Linux sandbox (kernel ≥ 5.19, not macOS, not WSL 2); GitHub Action for PR reviews (one comment review, optional blocking via a required check) and scheduled whole-repo scans; `/claude-security:hosted` reads findings from the hosted product through its connector.
- **Requirements**: Claude Code, Python ≥ 3.9 (≥ 3.10 for the sandbox), a git checkout for diffs and patches.

## Pricing model
**Proprietary, free to install** (`LICENSE`: "Copyright (c) 2026 Anthropic, PBC. All rights reserved"; limited, non-transferable, revocable licence to install, run and modify for internal use, solely with Claude Code or other Anthropic products). Not open source, despite the repository's Apache-2.0 badge, which covers other folders. The hosted Claude Security product is in public beta for Claude Enterprise; its price is not published on the product page (❓).

## LLM cost
- **🟢 In a session**: every agent runs on your Claude Code login or key, on the models of your account (Opus 5.5 or Fable 5.2 recommended; parts of a scan may be downgraded to Opus 4.8 by cyber safeguards). Claude Mythos models are reserved to the hosted app.
- **🔑 In CI and the raw sandbox script**: a Claude API key or a cloud provider (`scripts/sandbox.py` takes its credential from environment variables, `gcloud` or `--credential-command`, "not from a `/login` sign-in"); the `claude-security` command can also use your Claude Code login. The CI guide recommends a dedicated Console workspace with a monthly spend limit, sets job timeouts of 240 to 360 minutes, and warns that Fable, the Action's default model, "costs several times as much as Opus", so its samples pin Opus.
- **Order of magnitude** (vendor-documented, no token figures published): a scan asks once to confirm "its time and token cost"; an attack-surface analysis "can take one to two and a half hours and uses many tokens"; `--change-scan-effort high` costs "several times" a `high` scan; a whole-repo scheduled scan "can take hours and cost much more than a review, even on a small repository". The README documents no budget or token cap, only effort levels and model choice.

## What it's for
A verified, repeatable security audit of code you own, from inside Claude Code, when you want machine-readable findings (SARIF, stable ids) to feed other tooling and patches you review before applying.

## Notes
- **Not a defence against hostile code**: a session scan "adds no isolation of its own" (the repo's `.git/config`, `.claude/` settings and hooks apply), and the instruction to treat repository text as evidence "is not a defense against a hostile repository". For untrusted code, use the Linux sandbox or sandbox the whole session. In CI, "anyone who can push can also edit the workflow, use its model credential and pass the check".
- **Permissions**: the plugin pre-approves only file reads and its own questions. In auto mode a classifier judges each later call; in manual mode a "don't ask again" rule can be wider than the plugin's scripts and covers your own source files.
- **Same-model verification** (inferred: the README names no separate verifier model): verifiers are separate agents of the same model family; they remove the finder's context, not shared blind spots — see [heterogeneous reviewers](../concepts/heterogeneous-reviewers.md). Scans are nondeterministic, and the vendor positions it as a complement to SAST, dependency scanning and code review.
- **No published detection or false-positive figures** for the plugin; the product page's claims ("reasons through your code like a security researcher") are vendor marketing.
- **Data reach**: the live scan view (a mod, on by default) runs inside Claude Code and reads the agents' prompts, calls and answers, the scanned files and your settings. Usage counts go through Claude Code telemetry unless `DISABLE_TELEMETRY` or equivalent is set.
- **Maturity**: version 0.13.1, 12 commits on the plugin folder since 2026-07-22, labelled beta on the product page.
- **Alternatives**: [Cloudflare security-audit skill](cloudflare-security-audit-skill.md) (MIT, any agent with sub-agents); [Codex Security](codex-security.md) (Apache-2.0, OpenAI models, `--max-cost`); [security-guidance](security-guidance.md) for continuous review of each turn and commit rather than on-demand audits; Claude Code's built-in `/security-review` for a lighter diff review.

## Source
- Plugin README, `CI.md`, `LICENSE`, `.claude-plugin/plugin.json` (version 0.13.1): https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security
- GitHub commits API on `plugins/claude-security` (12 commits, 2026-07-22 → 2026-11-25)
- Product page and FAQ: https://claude.com/product/claude-security
- Claude Code docs, plugin security and auto-update: https://code.claude.com/docs/en/plugins/security, https://code.claude.com/docs/en/discover-plugins

*(verified on 2026-11-30)*
