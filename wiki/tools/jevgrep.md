---
tool: "Jevgrep"
title: "Jevgrep"
themes: [rag-context, efficiency-cost]
type: "CLI + Skill"
url: https://github.com/dzhng/jevgrep
pricing_model: "Open-source (MIT) CLI; relevance model (Jev) paid per input token via your provider key"
llm_cost: "BYOK — key for Vercel AI Gateway, TypeSafe, OpenRouter, OpenCode Zen or a TypeSafe-compatible endpoint; Jev at $0.042 per million input tokens, output free"
objectives: [code-generation, cost-control]
family: "Codebase knowledge: graphs, search & memory"
eco_icons: "🔓"
llm_cost_icons: "🔑"
summary: "Natural-language code search CLI + agent skill: TypeSafe's Jev model judges relevance of folders, files and declarations, returns verbatim excerpts to the agent. MIT CLI, Jev BYOK ($0.042/M input). Claimed ~30% lower agent cost rests on 10 tuned SWE-bench tasks, one run each, 92% of the saving from one task; sends source to a third party"
---

# Jevgrep

**In one sentence** — CLI (`jg`) and agent skill that answers a behavioral question about a repository ("where is authentication checked before a request reaches a handler?") with ranked files and verbatim source excerpts, using TypeSafe's Jev classification model to judge relevance.

## Type & integration
- npm package `@dzhng/jevgrep` (Node.js 22+, macOS/Linux/Windows); `jg auth` saves one provider key in an owner-only config file, `jg doctor` checks it, `jg files [root]` counts the files a search may read without any network call.
- `jg skill` installs the `jevgrep` skill into detected agents (Claude Code, Codex, OpenCode…). The skill is fetched from the repository's `main` branch, not from a released version, and tells the agent to run `npm install --global @dzhng/jevgrep@latest` when `jg` is missing.
- Retrieval: hierarchical descent over directory metadata and content previews; files above a 0.5 relevance threshold are kept with no fixed top-N; declarations are parsed for Python, Go, Rust (tree-sitter WASM) and TS/JS (TypeScript parser), other text falls back to bounded chunks. A navigation byte budget bounds the search and reports partial discovery when reached. Answers are cached locally; output goes to stdout only.
- Output order: summary and file list, then verbatim source with line references, then declaration and call locations. The README states it is "not a generated answer or a guarantee that every relevant file was found".

## Pricing model
CLI under the MIT license (GitHub API and `LICENSE`). No paid tier for the CLI. The cost is the Jev model, a proprietary hosted model.

## LLM cost
- **Jev (BYOK 🔑)**: TypeSafe's "System One" decision model (structured choice/score questions, 64k tokens per request). TypeSafe lists Jev 1.13 and 1.14 at $0.042 per million input tokens, output free; Vercel AI Gateway lists $0.04 per million input tokens (both observed 2026-12-08). The code defaults to Jev 1.13.
- **Agent side**: returned excerpts are read by the coding agent and billed at its rate. The authors' own data shows extra excerpts can raise total cost: release 0.5.0 cut Jev cost by about 59% versus 0.4.3 and raised combined agent + Jev cost by 2–3%.
- Order of magnitude from the authors' 0.4.3 run: Jev cost $0.01–0.35 per task, $1.48 over ten tasks.

## What it's for
A first step for a coding agent on an unfamiliar repository when the behavior is known but its location is not. For an exact symbol, string or path, `rg` or a direct read is cheaper and deterministic (the README says so).

## Notes
- **The headline figure is weak.** "Same intelligence. ~30% lower cost" comes from ten tuned Python SWE-bench tasks, `openai/gpt-5.6-sol` at medium effort, one attempt per task, against no-Jev baselines recorded once and never rerun. Including Jev, release 0.4.3 cost $5.66 versus $7.62 (−25.8%), with 8/10 solved on both sides. Of the $1.97 difference, `pytest-dev__pytest-6197` alone accounts for $1.82 (92%); on the other nine tasks the difference is −2.8% ($5.13 versus $5.28), and four tasks cost more with Jevgrep (computed from the authors' table). The authors state the tasks are "not a holdout" and that one sample per task "does not establish a causal effect".
- **Unmeasured on the published release and on Claude Code.** The latest evaluation covers 0.5.0 (2026-09-29); npm serves 0.8.5. Only one agent model was measured. Claude Code already delegates exploration to its Explore subagent on a cheaper model, so the marginal gain there is unknown.
- **Evaluation practice worth copying.** The reports count Jev cost and failed attempts, name the tasks that cost more, bound missing usage from above instead of treating it as free, and publish research spend ($57 of agent attempts and at least $18.8 of Jev, totals still incomplete).
- **Source leaves the machine.** Each search sends eligible source to TypeSafe through the chosen provider. Hidden, dependency, `.env` and credential-shaped files are excluded, which the README calls "best-effort detection, not redaction". Check the client's or employer's policy before using it on their code.
- **Supply chain.** The skill installs from `main` and pulls `@latest`; its content can change without a version bump. Pin the skill and package version if that matters.
- **Broad trigger.** The skill's description routes every "how, why or where" question to `jg` before grep, and asks agents to impose `jg` on their subagents. Each call costs Jev input tokens plus agent tokens for the output, which was truncated on 4 of 10 tasks in the final evaluation.
- **Alternatives in the same family**: [CodeGraph](codegraph.md) (local tree-sitter graph, no LLM), [Serena](serena.md) (LSP symbol search and editing, local), [GraphMind](graphmind.md), [Graphify](graphify.md); for output-side savings, [RTK](rtk.md). Jevgrep is the only one here that pays a remote model on every query; in exchange it matches by meaning without building an index.
- Popularity: 3,338 stars and 253 forks two and a half months after creation (GitHub API); no independent usage report found.

## Source
https://github.com/dzhng/jevgrep (README, `LICENSE`, `docs/architecture.md`, `skills/jevgrep/SKILL.md`, `evals/results/relevance-threshold-2026-09-27.md`, `total-cost-2026-09-28.md`, `combined-cost-research-2026-09-28.md`) · GitHub API `repos/dzhng/jevgrep` · npm registry `@dzhng/jevgrep` · https://docs.typesafe.ai/models · https://vercel.com/ai-gateway/models/jev. *(verified on 2026-12-08)*
