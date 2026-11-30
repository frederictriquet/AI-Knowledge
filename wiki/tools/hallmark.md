---
tool: "Hallmark"
title: "Hallmark"
themes: [prompting, evaluation]
type: "Skill / Plugin (web design) + Node CLI linter"
url: https://github.com/Nutlope/hallmark
pricing_model: "Open-source (MIT), free. Optional image generation through Together AI's paid API (FLUX1.1 [pro], $0.04 per megapixel)"
llm_cost: "Built-in — runs in the agent's model and login; optional TOGETHER_API_KEY for generated comps/stills, billed by Together per image (BYOK)"
objectives: [code-generation]
family: "UI & frontend design skills"
eco_icons: "🔓"
llm_cost_icons: "🟢🔑"
summary: "Open-source web design skill (MIT, by Together AI; Claude Code, Codex, Cursor, OpenCode) against 'AI slop' pages: hard Floor + waivable Reflex gates, 50 themes dealt per build, hero-first build, `sloplint` checks in a real browser at 8 widths, two fresh-context reviewer subagents, redesign/audit that verifies links and handlers survive. ⚠️ No independent evaluation (the site's '26 issues → 0' is counted by its own linter); heavy per-build context"
---

# Hallmark

**In one sentence** — skill that makes a coding agent design web pages away from the defaults every model falls into (eyebrows above headings, tracked-capital labels, purple-to-blue gradients, invented metrics), by dealing a visual theme, building around the page's job, and linting the result in a real browser before a fresh-context review.

## Type & integration
- **Install**: `npx skills add nutlope/hallmark -g` (all projects; without `-g`, current project only), or as a Claude Code plugin (`/plugin marketplace add nutlope/hallmark`). Invoked as `/hallmark <prompt>` (Claude Code, Cursor, OpenCode) or `$hallmark` (Codex), or by describing a new build. Node 18+; the browser checks also need `puppeteer-core` and Chrome (static checks run without them).
- **Gate tiers**: the **Floor** (16 rules, never shipped: tokens for every colour/font, focus-visible, reduced-motion fallback, no invented metric/testimonial/logo, no eyebrow or tracked capitals, hero visible at 1280×800, ~80 words per screen…); **Reflex** gates (model defaults, waivable with a recorded reason); **Finish** checks (craft, never blocking).
- **Build flow**: project pre-flight (fonts, palette, framework, locked `design.md`) → one question (material, audience, action, tone) → `theme.mjs deal` offers three of 50 themes not in the build log, `draw` deals the page anatomy from its job → hero built alone, linted and reviewed by a subagent in fresh context → rest of the page → `sloplint.mjs --render` at eight widths → finish review subagent (`recapture` / `rebuild` / `fix` / `ship`).
- **Verbs** (only when Hallmark is named): `/hallmark redesign <path>` keeps content and wiring, with `sloplint --before` / `--kept` failing the run if a link, field, handler or heading disappears; `/hallmark audit <path>` only reports.
- **Images**: screenshots of your real product via `capture.mjs` (runs your app or dev server), 755 openly licensed Wikimedia photos credited on the page, or generated stills (Together API).
- **Files written**: `.hallmark/` (pre-flight cache, build log, comps), `tokens.css` + `base.css`, imports appended to existing stylesheets, a decision stamp as the first CSS comment. Optional edit-time Floor hook for Claude Code (`install-hook.mjs`).

## Pricing model
**Open-source, MIT** (LICENSE + GitHub API), free; no hosted tier. Publisher: Together AI ("Powered by Together AI" in `SKILL.md`). The commercial link is the optional image step on Together's API.

## LLM cost
- **🟢 Built-in**: the design work runs in your agent's model and subscription; the linter and scripts are local Node code with no LLM.
- **🔑 Optional BYOK**: when `TOGETHER_API_KEY` is set, the skill adds a comp step (first-viewport mock-ups) and can generate page images with `imagegen.mjs` → `api.together.xyz`, default model `black-forest-labs/FLUX.1.1-pro`, listed by Together at **$0.04 per megapixel** (~1 MP for a 1280×800 comp, ~1.6 MP for a 1536×1024 still). The README does not mention this step.
- **Context cost (inferred from file sizes, not measured)**: a page build loads `SKILL.md` plus the layout, anatomy, imagery, craft, patterns, genre, theme and gates files — about 110–135 KB of instructions, on the order of 30k input tokens — then two reviewer subagents that re-read their prompts and screenshots (image tokens), plus lint-fix rounds. The skill caps verification (one inspection, one fix batch, at most one confirming round) and has a `--fast` mode; it states that "loading more is the largest avoidable cost".

## What it's for
Building landing pages, marketing sites and new screens with an AI agent when the default output looks generic: a distinct visual direction per build, accessibility and layout floors enforced by code, and no fabricated social proof.

## Notes
- **Claims, to weight**: "refuses to look AI-generated" is not measured with human judges. The site's comparison ("Opus 5.5 alone: 26 issues, with Hallmark: 0") counts issues with Hallmark's own linter — circular. ~60k GitHub stars since 2026-04-27: popularity, not evidence.
- **Codified taste**: many Floor rules are aesthetic choices stated as "never" (italic word in a heading, middle dots, tracked capitals); they can clash with a brand guide unless a `design.md` locks the system. The theme deal varies one user's builds; it does not stop 50 shared themes and identical bans from becoming a recognizable look across users.
- **Narrow default scope**: word caps (450 visible words, ~80 per screen) and the one-question intake fit marketing pages; docs, dashboards and app screens go through separate branches (`flow.md`).
- **Reviewer = same model**: the fresh-context review removes the builder's context, not its model biases — see [heterogeneous reviewers](../concepts/heterogeneous-reviewers.md).
- **Solid parts**: deterministic enforcement (a 230 KB linter and an optional edit-time hook) rather than prompt-only rules — cf. [deterministic hooks vs probabilistic memory](../concepts/deterministic-hooks-vs-probabilistic-memory.md); the no-invented-facts rule; the redesign wiring check; photo licensing (stock sites excluded because their terms bar AI selection). No telemetry found in the main scripts (targeted search, not an audit).
- **Neighbours**: [Ponytail](ponytail.md) and [Caveman](caveman.md) also shape agent behaviour through a skill; [dupehound](dupehound.md) targets "slop" on the code side (duplication). Other design skills cited by the author are listed in `tool-candidates.md`.

## Source
- Repo & README: https://github.com/Nutlope/hallmark (GitHub API: `license.spdx_id` MIT, not archived, created 2026-04-27, last push 2026-11-11, no GitHub releases; `SKILL.md` version 2.0.0); raw LICENSE (MIT, "Hallmark contributors")
- `skills/hallmark/SKILL.md`, `references/comp.md`, `scripts/imagegen.mjs` (Together endpoint and default model), repository tree sizes (GitHub trees API)
- Site: https://www.usehallmark.com/
- Image pricing: https://www.together.ai/pricing (FLUX1.1 [pro], $0.04 per megapixel)

*(verified on 2026-11-23)*
