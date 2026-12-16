---
tool: "Security Audit Skill (Cloudflare)"
title: "Security Audit Skill (Cloudflare)"
themes: [security, multi-agent]
type: "Skill (any coding agent with sub-agents) + zero-dependency Node scripts"
url: https://github.com/cloudflare/security-audit-skill
pricing_model: "Open-source (MIT), free"
llm_cost: "Built-in — runs in your coding agent's model and subscription; the planner, merge, gate and validators are local Node scripts with no LLM. Measured by Cloudflare: about $17 to $51 per full audit of one repository at effort medium"
objectives: [code-generation, production]
family: "AI security audit of code"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Cloudflare's security-audit skill (MIT) for coding agents with sub-agents: full audit by parallel read-only reviewers per unit of files with a second check and cross-unit passes, diff review in CI against the audit baseline and an owner-written threat model file, and a deeper six-phase audit. Vendor-measured: $17–51 and 1–2.5 h per full audit at medium effort; one run finds about half of what repeated runs find; about half of medium and low findings are noise. ⚠️ No code runs by default, so findings are model claims checked by the same model; run it in a disposable container"
---

# Security Audit Skill (Cloudflare)

**In one sentence** — skill that turns a coding agent into a security auditor: parallel read-only reviewers audit a codebase unit by unit and a second agent checks each finding, a one-agent diff review then gates each change in CI against that audit, and an optional six-phase workflow adds a coverage ledger and sandboxed reproduction.

## Type & integration
- **Install**: clone the repository and copy `skills/security-audit` (links resolved, not symlinked) into the skills directory of the harness: OpenCode, Claude Code, Codex, Antigravity, GitHub Copilot or Pi / oh-my-pi. Needs Node.js 18+ and git; the scripts have no other dependencies.
- **Where to run it**: the README asks to start the agent outside the audited repository (otherwise it loads that repository's agent instructions) and expects a disposable container or VM with the repository mounted read-only, one writable output directory and network limited to the model provider. The container kit in `containers/` does not apply that network rule by default.
- **Modes**, chosen by the agent from the request:
  - **Full audit (unit review, default)**: `plan-units.cjs` splits the files into units of about 12 files; one read-only reviewer per unit runs in parallel and makes two passes (inputs to the operations they reach; required controls to the missing one); `merge-units.cjs` writes the report and a baseline. Later steps, listed per repository by `advise.cjs`: second check (1 agent per 10 findings), cross-unit pass (7–9 agents), dependency check against OSV with a reachability decision, lifecycle pass (about 20 agents), entry-point pass, variant search, history lens on past security fixes. Output: `FINAL-REPORT.md`, `final.json`, `findings.json`, SARIF, `baseline.json`.
  - **Diff review**: `build-packet.cjs` builds one prompt from the review rules, the relevant attack classes, the threat model file, the diff and the baseline; one read-only agent does one pass; `gate.cjs` writes a merge request comment, SARIF or Code Quality reports and the pipeline status. A defect already in the baseline is not reported again and never blocks a merge. GitLab CI and GitHub Actions examples are included.
  - **Six-phase audit**: reconnaissance, coverage-led hunting, adversarial validation, schema-checked `findings.json`, independent record verification, reporting; verdicts `confirmed`, `needs_validation`, `rejected`. Needs an OS-enforced sandbox to execute target code; without it leads stay `needs_validation`.
  - Guidance mode for security questions, and a procedure to draft the **threat model file** (attackers, properties that must hold, defects wanted and not wanted, what a finding must show) that the owners then correct.
- **Report sections**: findings ranked by the second check's severity, with attacker, path, missing control, impact, fix and verdict (`confirmed` or `unclear`; **conditional** when one fact outside the repository decides); primitives (weaknesses that need another defect); facts for the owners; refuted items with the reason.
- **Consent points**: the agent shows the plan, agent count, time and estimated cost before starting agents, and asks before sending public package names to OSV or fetching dependency source.

## Pricing model
**Open-source, MIT** (LICENSE + GitHub API), free.

## LLM cost
- **🟢 Built-in**: every agent runs on your harness's model and login; the scripts are local and call no LLM.
- **Measured by Cloudflare** (README, one model at effort `medium`, 3–6 agents at a time): about $17 and 1–1.7 h for a service of 47 units; about $20 and 2 h for 65 units; about $31 and 2.6 h for 56 units with much session and token code; 225 agents, about $51 and 2.5 h for a framework of 183 units. A small repository takes 20–40 minutes. The default effort is `high`, whose cost is not published.
- **Incremental audit** (`--baseline --stale-only`): about 13% of the units and 16–20% of the tokens of a full audit in Cloudflare's runs.
- **Coverage multiplies cost**: one run finds roughly half of what repeated runs find together, so high-stakes code needs a second unit pass (about a third more for the ranked third of units) or a second full audit (twice the cost).
- **Six-phase audit**: 120–150 agents and 6–9 h; the README states it "cost several times a full audit and found fewer of the known defects".

## What it's for
A repeatable security audit of one repository with the coding agent you already pay for, then a cheap per-change gate in CI that knows what the audit already found, with an explicit list of what stays unverified.

## Notes
- **Findings are claims, not proofs**: the default audit executes no code; each finding is a model's reading of the source checked by a second agent. The README: "most high findings were real, and about half of the medium and low ones were noise or overstated."
- **Same-model verification**: the README asks for "the same model and effort for the driver and every agent", while Cloudflare's blog post runs its internal triage system (VVS) on a different model from discovery; the public skill therefore removes the finder's context but not the model's blind spots (see [heterogeneous reviewers](../concepts/heterogeneous-reviewers.md) and [vulnerability discovery harness](../concepts/vulnerability-discovery-harness.md)).
- **Measurement is published, results are not**: `bench/` holds 451 case files from real advisories (vulnerable, fix, benign and added variants), a no-skill control arm and a dev/test split; its README states a ±14-point 95% interval on recall with about 50 vulnerable dev cases. The result tables stay in an untracked `.work/` directory, so the README's quality statements cannot be checked from outside. One audit variant rewrites the attack-class guides in ASD-STE100 to test whether wording changes detection; no result is published.
- **Harness support**: tested on one small repository (5 units) with `gpt-6.1-sol` and `claude-opus-5-5` at medium effort: Claude Code 18–19 min, OpenCode 36–40 min, Codex 26 min (gpt-6.1-sol only, and not working inside the provided container); Antigravity and GitHub Copilot not tested by the maintainers.
- **Keep reports private**: the report and baseline list unfixed defects.
- **Popularity, to weight**: 88,198 stars on 2026-12-16 for a repository created 2026-06-18; 101 commits, 66 of them by one author, 25 of 27 contributors with one or two commits. Stars measure attention, not audit quality.
- **Solid parts**: schema-checked findings and baselines with stable ids, explicit gaps and questions for the owners, the rule that defence-in-depth gaps are hardening notes, refusal to run target code outside a sandbox, and published cost measurements.
- **Alternatives**: [Codex Security](codex-security.md) (CLI with cost limits and patch verification, OpenAI models); [Claude Security plugin](claude-security-plugin.md) (Anthropic, proprietary, Claude Code only, SARIF and patch files); Claude Code's built-in `/security-review` for a lighter diff review; [Shannon](shannon.md) to prove findings by exploitation against a running app.

## Source
- Repo, README, `bench/README.md`: https://github.com/cloudflare/security-audit-skill (GitHub API: MIT, not archived, created 2026-06-18, last push 2026-12-16, 88,198 stars; contributors API: 27 contributors; commits API: 101 commits)
- Repository tree sizes and file list (GitHub trees API)
- Blog, read in full: https://blog.cloudflare.com/build-your-own-vulnerability-harness (2026-06-18), archived in `sources/cloudflare-blog/`

*(verified on 2026-12-16)*
