---
tool: "security-guidance (Claude Code plugin)"
title: "security-guidance (Claude Code plugin)"
themes: [security]
type: "Claude Code plugin (hooks: Edit/Write, Stop, git commit/push) + Agent SDK reviewer"
url: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance
pricing_model: "Open-source (Apache-2.0), free"
llm_cost: "Your Claude Code sign-in (plan usage), API key or cloud provider; the newest Opus by default on every turn end and every commit/push, on top of your own session"
objectives: [code-generation]
family: "AI security audit of code"
eco_icons: "🔓"
llm_cost_icons: "🟢🔑"
summary: "Anthropic plugin (Apache-2.0) that reviews Claude-written code as it is produced: regex warnings on ~25 dangerous patterns at each edit, an LLM diff review at each turn end fed back to Claude, an agentic data-flow review at each git commit/push; project rules in claude-security-guidance.md. ⚠️ Newest Opus by default on every turn, outside Claude Code's cost figures on the API path; commit cap counts reviews, not tokens"
---

# security-guidance (Claude Code plugin)

**In one sentence** — hook-based plugin that checks the code Claude writes while it writes it: pattern warnings on each edit, an LLM review of the diff when Claude finishes a turn, and an agent that traces data flow across files on each commit, with high-severity findings fed back to Claude to fix before you see the answer.

## Type & integration
- **Install**: `/plugin install security-guidance@claude-plugins-official` (Claude Code ≥ 2.1.144, Python ≥ 3.8). Configuration is by environment variables only.
- **Layer 1, pattern warnings**: regex reminders on `Edit`/`Write` for about 25 dangerous patterns (`yaml.load`, `pickle.load` on untrusted data, `torch.load(weights_only=False)`, raw `innerHTML`, hardcoded secrets…). No LLM, no credentials.
- **Layer 2, diff review on Stop**: when Claude ends a turn, the diff (paths, hunks, relevant file contents) goes to one LLM call; high-severity findings return to Claude. `SG_DUAL_OR=on` runs two calls and unions the findings ("a few percentage points more" in the vendor's testing, about 2× the cost).
- **Layer 3, agentic commit/push review**: on `git commit` and push, an inner Claude Code run through the Agent SDK reads related files (`Read`/`Grep`/`Glob`) to catch multi-file flaws (IDOR, auth bypass, cross-file SSRF).
- **Org rules**: `claude-security-guidance.md` at user, project (committed) and local level, concatenated into the diff-review prompt within an 8 KB budget (project-local rules truncated first). The commit reviewer does not read it.
- **Switches**: `SECURITY_GUIDANCE_DISABLE=1` (all), `ENABLE_PATTERN_RULES=0`, `ENABLE_CODE_SECURITY_REVIEW=0` (all LLM reviews), `ENABLE_STOP_REVIEW=0`, `ENABLE_COMMIT_REVIEW=0`, `MAX_COMMIT_REVIEWS_PER_HOUR` (default 20). A portable output mode serves hook hosts other than Claude Code.

## Pricing model
**Open-source, Apache-2.0** (plugin `LICENSE`), free. Author: David Dworken (Anthropic), per `plugin.json`.

## LLM cost
- **🟢 / 🔑**: reviews use the first credential that applies: cloud provider config (Bedrock, Vertex, Foundry), `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`, or your Claude Code sign-in. On a subscription they count against your usage limits.
- **Default model = newest Opus**, discovered from `GET /v1/models` and switched automatically on each release; the commit reviewer runs at medium effort. `SECURITY_REVIEW_MODEL` and `SG_AGENTIC_MODEL` pin a cheaper model.
- **Order of magnitude**: the README's example log line for one Stop review on Opus 5.5 reads 31,994 input and 3,250 output tokens, `est_cost_usd=0.1930` at list price (a single example, not an average). The Stop review runs on every turn that leaves a diff, so the cost scales with turns, not commits (inferred from the hook design).
- **Hidden from your usual view**: on the Anthropic API path the Stop review calls the API directly and "does not appear in Claude Code's own cost figures or transcripts"; the only per-review record is a line in `~/.claude/security/log.txt`, which rotates at 1 MB. `MAX_COMMIT_REVIEWS_PER_HOUR` counts reviews, not tokens, and does not limit the Stop review.

## What it's for
A continuous security check on agent-written code in day-to-day Claude Code work, where flaws are caught before the turn ends or the commit lands, rather than in a later audit or PR review.

## Notes
- **Reviews that quietly stop**: with a claude.ai sign-in, setting `DISABLE_TELEMETRY`, `DO_NOT_TRACK` or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` stops credentials reaching the plugin, so only the regex layer runs, and the plugin says so at most once a week. Commits past the hourly cap go through "without a review and without a message".
- **Exclusions by comment**: "the LLM reviewer treats inline justifications as exclusions", so a comment on the line suppresses a finding; the agent under review can write such a comment itself (inferred, not tested).
- **Same model reviewing itself**: Claude writes the code and an Opus model reviews it; context is fresh, blind spots are shared — see [heterogeneous reviewers](../concepts/heterogeneous-reviewers.md). The README calls it "a best-effort assistive tool, not a guarantee", with no warranty and no published detection or false-positive figures.
- **Multi-agent setups**: the Stop review reads HEAD; in a shared worktree another agent can move it between turns, hence `ENABLE_STOP_REVIEW=0` for that case.
- **Data sent**: diffs and file contents go to the configured endpoint (Anthropic API, gateway or cloud provider); hook metrics (counts, timings, tokens, estimated cost, no code) can reach Claude Code telemetry.
- **Pace of change**: version 2.0.21, at least 100 commits on the plugin folder between 2026-11-05 and 2026-11-23; with auto-update on, behaviour can change between sessions.
- **Alternatives**: [Claude Security plugin](claude-security-plugin.md) for on-demand verified audits and patches; Claude Code's built-in `/security-review` for a manual diff review; a plain `PreToolUse` hook with your own rules when the regex layer is enough ([deterministic hooks](../concepts/deterministic-hooks-vs-probabilistic-memory.md)); per-PR reviewers in the AI code review family.

## Source
- Plugin README, `LICENSE` (Apache-2.0), `.claude-plugin/plugin.json` (version 2.0.21): https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance
- GitHub commits API on `plugins/security-guidance` (100 most recent commits, 2026-11-05 → 2026-11-23)
- Claude Code docs, plugin security and auto-update: https://code.claude.com/docs/en/plugins/security, https://code.claude.com/docs/en/discover-plugins

*(verified on 2026-11-30)*
