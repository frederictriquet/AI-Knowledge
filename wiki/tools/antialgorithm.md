---
tool: "antialgorithm"
title: "antialgorithm"
themes: [prompting]
type: "Skill / Plugin (creative direction) + Python scripts"
url: https://github.com/mankidev/antialgorithm
pricing_model: "Open-source (MIT), free"
llm_cost: "Built-in — runs in the agent's model and login; no API key. The four Python scripts call no model and no network. Context cost estimated from file sizes: about 2.5k tokens for SKILL.md per trigger, about 2k more for visuals.md on visual work, plus the rendered PNGs the agent opens to look at"
objectives: [code-generation, non-coder-practices]
family: "UI & frontend design skills"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Open-source creative-direction skill (MIT; Claude Code, Codex, Cursor, OpenCode) that makes the agent state its default pick for a name, slogan, story, poster or UI, then move away from it for a reason taken from the project; random seeds from system randomness, a cross-session log of past moves, SVG roughening and an SVG text checker. ⚠️ No measurement: the README's before/after compares an unselected batch with picks from about a dozen runs; triggers on any open creative choice"
---

# antialgorithm

**In one sentence** — skill that makes the agent name the most average answer to an open creative choice ("the default here is X"), then replace it with a choice justified by a fact about the project, drawing a random starting point when the request carries no context.

## Type & integration
- **Install**: `npx skills add mankidev/antialgorithm` (skills CLI, for Claude Code, Codex, Cursor, OpenCode and others), `git clone` into the skills folder, or as a Claude Code plugin (`/plugin install antialgorithm --marketplace mankidev/antialgorithm`). Release v1.1.0 of 2026-12-13.
- **Trigger**: any creative choice left open to the agent: ideas, names, story, game mechanics, visual style, colour, poster or page layout, app or web interface, slogans, titles, creative copy; also "too generic", "typical AI", "cliche". Excluded by its description: code identifiers, bug fixes, choices the user already made, and texts whose form the user's rules set (README, commit message, release notes, licence).
- **Procedure** (`SKILL.md`, about 10 KB):
  - start from the request's real context; if the request is thin and the work short, produce from a seed and ask one question at the end; if the work is long, ask one question first;
  - name the default, avoid it unless the context calls for it, and avoid the "well-known opposite" (dark instead of bright, minimal instead of busy);
  - one sentence of justification per choice, taken from the project;
  - a list of default-text marks to avoid (closing offer to redo, unrequested headers, triplets, mirrored slogans, summarising last line, even sentence rhythm);
  - a list of the skill's own escapes that turn into defaults (analog or printed look, cream ground, sea-and-tide names, fake-precise numbers, borrowed frames such as a map or a timetable);
  - a three-question check before showing: could it answer another project, is it what most would make first, can its fit be said in one sentence.
- **Visual work** (`visuals.md`, about 8 KB, loaded only for visuals): pick a making method (print, screen, camera, material) and reproduce that method's marks instead of the smooth "AI finish"; for interfaces, change layout, method and type together rather than reskinning the default shell (top bar, sidebar, stat cards).
- **Scripts** (Python 3, no network calls in the code):
  - `seed.py visual|text|idea` draws axes (method, colour, layout, type, verb, scale, setting, region, object) from lists written by the author, with `random.SystemRandom`; `--keep` fixes an axis, `--only` rerolls one; no seed argument, so a draw cannot be reproduced;
  - `moves.py` lists and records the main move of each off-default answer;
  - both write to `~/.local/state/antialgorithm/history.jsonl` (or `$XDG_STATE_HOME`, or `$ANTIALGORITHM_HISTORY`), capped at 300 entries and shared by every project;
  - `rough.py` perturbs lines, shapes, spacing and letters of an SVG for hand-made methods;
  - `check.py` renders an SVG at full and icon size and lists text off an edge, under a shape, low-contrast or too small; needs numpy, Pillow and `rsvg-convert` or cairosvg; slow on screens with many labels.

## Pricing model
**Open-source, MIT** (LICENSE file and GitHub API), free.

## LLM cost
- **🟢 Built-in**: the skill is instructions run by your agent; the scripts call no model.
- **Context**: estimated from file sizes (bytes / 4), about 2.5k tokens per trigger and about 2k more for visual work. The visual loop adds the rendered PNGs the agent opens, and the skill asks for a check-fix-recheck cycle before showing.
- **Hidden cost**: the trigger is wide, so the skill loads on many creative requests where the user may want the standard answer; the skill itself says to give the standard version when asked.

## What it's for
Requests where the user leaves the creative choice to the agent and the usual result is the most common one: product or project names, taglines, story premises, game mechanics, posters and SVG illustrations, interface layouts.

## Notes
- **No evidence of effect**: the only comparison is the README image, and the README states its asymmetry: "The top row is one batch of six runs without the skill, none left out. The bottom row is picked from about a dozen runs made while the skill was still being written." No blind comparison, no judge, no user study. Third-party listings found on 2026-12-16 (skillsllm.com, skills-hub.ai, aiindigo.com) repeat the README.
- **The randomness is the author's taste**: seeds avoid the model's default by drawing from fixed lists the author wrote (about fifteen making methods in each of four families, plus colour, layout, type, setting and region lists). Diversity is bounded by those lists, and a seed can fight the subject; the skill allows one reroll per axis.
- **Self-limiting rules are prompt-only**: the list of escapes that become defaults and the move log rely on the model reading and obeying them; nothing enforces them. `check.py` is the only automated check, and it covers SVG text legibility, not originality.
- **Cross-project state**: the history file is global to the user account; the skill asks the model to record the move "not the project or the user's content", an instruction, not a filter.
- **When not to use it**: brand or design-system work where the look is fixed; documentation, commit messages and other texts with a set form (excluded by the description, but only if the model applies it); when reproducible output matters (no seed argument); teams that want rules checked by a linter rather than stated in a prompt.
- **Precedence**: the skill states that the user's CLAUDE.md, AGENTS.md and memory rules win over it, including a gray-only interface rule.
- **Popularity, to weight**: 1,525 stars and 92 forks on 2026-12-16 for a repository created 2026-11-14; 92 commits, 58 of them by contributor `vlasky` and 26 by the owner. Stars measure attention, not output quality.
- **Alternatives**: [Hallmark](hallmark.md) for web pages, with defaults checked by a browser linter and reviewer subagents (heavier context); [cinetic](cinetic.md) for motion design in Remotion; for text alone, a dedicated editing pass against generated-text tics, which the skill itself recommends after its own rules. See [agent skills](../concepts/agent-skills.md) for the mechanism.

## Source
- Repo, README, `SKILL.md`, `visuals.md`, `scripts/seed.py`, `scripts/history.py`, `scripts/moves.py`, `.claude-plugin/plugin.json`, LICENSE: https://github.com/mankidev/antialgorithm (GitHub API: MIT, not archived, created 2026-11-14, last push 2026-12-13, 1,525 stars, 92 forks; releases API: v1.0.0 of 2026-11-20, v1.1.0 of 2026-12-13; contributors API: 7 contributors)
- Web search for independent evaluations (2026-12-16): catalog listings only, no measurement.

*(verified on 2026-12-16)*
