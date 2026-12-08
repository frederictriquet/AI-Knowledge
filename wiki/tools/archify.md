---
tool: "Archify"
title: "Archify"
themes: [frameworks-tooling]
type: "Skill + CLI (Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Devin…)"
url: https://github.com/tt-a1i/archify
pricing_model: "Open-source (Apache-2.0; historical MIT grants kept), free; no hosted plan, account or paid tier per the project FAQ"
llm_cost: "Built-in: the host agent's model writes the diagram JSON; Archify takes no key and calls no LLM. Code Analysis is deterministic (no LLM per its docs). Skill body ~6.5k tokens per activation (estimate)"
objectives: [code-generation]
family: "Codebase knowledge: graphs, search & memory"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Agent skill + Node CLI: the agent writes typed JSON, Archify validates and renders it into a standalone interactive HTML diagram (10 types), one-page 'Explainer', PR walkthrough or video; built-in deterministic Code Analysis (cycles, coupling, hotspots). ⚠️ Created 2026-04, self-reported popularity metrics, unpinned install from the website, README promotes third-party API relays at 1–9% of official prices"
---

# Archify

**In one sentence** — agent skill that turns a description, a Mermaid draft or a repository into a validated, self-contained interactive HTML diagram (or a one-page "Explainer"), with a built-in, LLM-free code-structure diagnosis.

## Type & integration
**Agent Skill + Node CLI** (Node ≥ 18). Two skills: `archify` and the companion `archify-pr`, both installed by default. Install with `npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent <agent> --global --copy --yes`, or by asking the agent to read `https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt` and follow it. Targets: Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Devin; community integrations for DeepSeek Harness and Hermes Agent; `archify.zip` upload for Claude.ai (depends on Node access in the sandbox).

Pipeline: the agent writes a **typed JSON IR** (one schema per diagram type) → bundled validators check schema, layout, HTML/SVG, routes and label clearance → on failure, `validate --json` / `deliver --json` return rule codes and a list of `supportedFixes` (two correction rounds at most per `SKILL.md`) → the passing artifact atomically replaces the previous one ("last known good").

Outputs: 10 diagram types (Architecture, Workflow, Sequence, Data Flow, Lifecycle, ERD, Class, Tree, Timeline, Waterfall); **Explainer** pages (conclusion first, one panel per question, 4 styles); Story mode with 1080p WebM/MP4 export; PR/MR walkthroughs and Architecture Delta (before/after comparison); **Code Analysis** (dependency cycles, coupling, complexity hotspots, layer-rule breaks) as an offline HTML "atlas". Out of scope per the README: automatic Mermaid rendering, hosted sharing, WYSIWYG editing.

## Pricing model
- **Open-source, Apache-2.0** (GitHub API `license.spdx_id`; `LICENSE`). `NOTICE`: derived from `Cocoon-AI/architecture-diagram-generator` (MIT, 2025); MIT grants on code up to a pre-transition commit remain in `LICENSE-MIT`; the DeepSeek Harness adapter stays MIT.
- **Free**: `llms-full.txt` FAQ — "No hosted plan, account, or paid tier is required". Third-party paid services using the name are disclaimed by the project.

## LLM cost
- **Built-in 🟢**: the host agent's own model writes the JSON IR and repairs it; Archify takes no API key and resells nothing. It consumes the session's tokens/quota.
- **Code Analysis: no LLM** per `code-analysis/docs/USAGE.md` ("this workflow does not run an AI reviewer"; repository code, hooks and package scripts are not executed). Not tested here.
- **Order of magnitude (estimate, bytes ÷ 4, not measured)**: skill `description` 996 characters (~250 tokens) in every request once installed; `SKILL.md` 26 KB / 160 lines (~6.5k tokens, above the 5k recommended by the Agent Skills specification) per activation; an ordinary diagram also reads `authoring-defaults.md` (15 KB, ~4k) plus the mode's example and schema → roughly 10–15k input tokens before the JSON is written, plus the output and up to two repair rounds. An Explainer adds `explainer-authoring.md` (24 KB, ~6k); a failed gate pulls in `delivery-contract.md` (57 KB, ~14k).
- **Default behaviours that spend tokens**: Explainer `offer` mode is on by default (the always-loaded description says "By default, briefly offer a page…"); `archify-pr` offers diagrams while a material PR is prepared; a passing Architecture delivery ends with a Code Analysis offer (`codeAnalysisOffer`). Opt-in `always-on` adds a page to every eligible reply. Silence offers with `[archify explainer: on-demand]` and `[archify pr: on-demand]` in the agent's global rules file.

## What it's for
Producing a shareable, explorable diagram or one-page answer from an agent conversation (architecture overview, request sequence, incident timeline, PR walkthrough), and a quick structural health check of a repository (cycles, coupling, hotspots) without LLM cost.

## Notes
- **Simpler alternative**: asking the agent for a Mermaid block needs no install, renders natively on GitHub/Obsidian and costs a few hundred tokens. Archify is worth its cost only when the interactive HTML artifact (path tracing, presentation, video, Explainer) or Code Analysis is actually needed. Not a fit for quick diagrams, Markdown-native docs reviewed in PRs, or teams that need a hosted collaborative canvas (the project FAQ itself points to Excalidraw/Eraser for that).
- vs [Graphify](graphify.md) / [CodeGraph](codegraph.md): those give the agent a queryable code map to cut exploration tokens; Archify's Code Analysis produces a human-facing diagnosis and its diagrams are communication artifacts, not agent memory.
- **Validation checks form, not truth**: an agent-drawn diagram of a codebase remains the agent's claim. The project limits interactions to "authored" relationships and "infers no impact, risk, or merge safety"; `SKILL.md` asks to verify conditional steps against the source before README use. Read it as a hypothesis, not proof (cf. [comprehension debt](../concepts/comprehension-debt.md)).
- **Code Analysis prerequisites** (`LANGUAGE-REFERENCE.md`): JS/TS, Python and Java run in Node; Go needs `go.mod` + Go 1.18+; Rust needs Cargo/rustc 1.71+; C/C++ need a compilation database, libclang and matching Python clang bindings.
- ⚠️ **Supply chain**: the install pulls `skills@latest` from archify.si (not pinned to a release or to the GitHub tree), and the "read llms.txt" path has the agent execute remote instructions. A skill runs with the agent's permissions (cf. [Agent Skills](../concepts/agent-skills.md), [lethal trifecta](../concepts/lethal-trifecta.md)). Prefer a pinned release copy reviewed before use.
- **Network**: an update check GETs a fixed manifest (`https://archify.si/skill-updates/archify/stable.json`, only an `accept` header, redirects refused — `scripts/check-update.mjs`, `scripts/update-contract.mjs`) about every 24 h; it never installs anything. Disable with `ARCHIFY_UPDATE_CHECK_DISABLED=1`; `ARCHIFY_UPDATE_NOTICE_DISABLED=1` keeps pages free of the update banner.
- ⚠️ **Hype to weight**: 106,200 stars and 7,361 forks for a repo created 2026-04-15 (GitHub API, 2026-12-08) — popularity, not proof of quality; star authenticity not assessed. "200K+ installs" is a static, self-made badge; "#1 GitHub Trending" rests on the creator's own screenshot.
- ⚠️ **Sponsors**: the README promotes, with referral links, API relays for Claude/OpenAI/Gemini at "as low as 8.82%, 4%, and 8% of official rates" (OpenLux), "starts at 1% of official rates" (Infistar) and "savings of up to 80%" (PackyCode). Such prices suggest unofficial resellers (inferred, not verified): routing code through them is a provider-terms and confidentiality risk. The author also features Devin as a "Devin Ambassador".
- Very active, very young: release v3.3.5 on 2026-12-06, three releases in a week; 376 open issues.

## Source
- Repo, README, `LICENSE`, `LICENSE-MIT`, `NOTICE`: https://github.com/tt-a1i/archify (GitHub API: `full_name` tt-a1i/archify, `license.spdx_id` Apache-2.0, not archived, created 2026-04-15, latest release v3.3.5 2026-12-06)
- `archify/SKILL.md`, `archify/references/update-awareness.md`, `archify/scripts/check-update.mjs`, `archify/scripts/update-contract.mjs`, `archify/modules/code-analysis/docs/USAGE.md`, `LANGUAGE-REFERENCE.md`
- Install instructions: https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt · FAQ: https://archify.si/llms-full.txt

*(verified on 2026-12-08)*
