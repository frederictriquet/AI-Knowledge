---
tool: "cinetic"
title: "cinetic"
themes: [frameworks-tooling, evaluation]
type: "Skill / Plugin (motion design, Remotion) + Node scripts"
url: https://github.com/Leonxlnx/cinetic
pricing_model: "Open-source (MIT), free. Depends on Remotion, free for individuals, non-profits and for-profit companies of up to 3 employees; larger companies need a Remotion Company License ($25 per seat per month for local video creation, including with AI agents)"
llm_cost: "Built-in — runs in the agent's model and login; no API key. Sounds, music and logos are fetched from free sources (Mixkit, incompetech, Simple Icons, svgl). Measured by the author at about 626k tokens and 95 minutes per film, about three times a plain Remotion baseline"
objectives: [code-generation]
family: "UI & frontend design skills"
eco_icons: "🔓🔁"
llm_cost_icons: "🟢"
summary: "Open-source motion-design skill (MIT; Claude Code, Codex, Cursor) that makes a coding agent direct and render a short product film in Remotion: story and beats first, a kit and 192 library moves, licensed sound, frame-measuring scripts and a 20-point rubric. ⚠️ ~626k tokens and ~95 min per film (author's figures, 3x baseline); judged rounds cover v0.1–1.0, not the v2 rework; blind LLM judge preferred it in 7 of 23 pairs; Remotion paid above 3 employees"
---

# cinetic

**In one sentence** — agent skill that turns a coding agent into the director of a short launch, update or teaser film rendered with Remotion, by imposing a story and beat plan before any animation, a premium-by-default kit, and a look-measure-fix loop on rendered frames.

## Type & integration
- **Install**: `npx skills add Leonxlnx/cinetic` (`-g -a claude-code -y` for a global Claude Code install; `-a` also targets Codex, Cursor and other agents the skills CLI supports), the Claude Code plugin marketplace (`/plugin marketplace add Leonxlnx/cinetic`, then `/cinetic:cinetic` or automatic loading on a video request), or the `cinetic.skill` release zip. Pin a version with `#v2.0.0`.
- **Requirements**: Node 22+, ffmpeg 6+ with ffprobe, Chromium (Remotion downloads its own headless shell). Network access while a film is made (sounds, music, logos); rendering works offline. `CINETIC_GL=swangle` renders on the CPU when the GPU is unstable.
- **Method** (`SKILL.md`, 24 KB): a five-line story (who, what it costs today, the turn, three to five steps, the payoff), a concept, then `BRIEF.md` and `BEATS.md` with one row per beat; a new beat every 0.8–2.2 s, one graphic world per film, joins that carry the subject, the real product shown in use.
- **Kit**: a Remotion project scaffolded by `new-film.mjs` (kinetic type, 3D camera, product UI driven by a pointer, transitions, imagery), a library of 192 finished moves searched by job (`frames.mjs library`), company marks with their source and licence recorded (`logos.mjs`), and a judged catalogue of sound effects and a music shortlist (`sfx.mjs`).
- **Checks**: `frames.mjs sheet` (36 frames in one still), `strip`, `joins`, `motion` (pops, dead stops, stepping) and `check` (pace, holds, empty frames, ending); the agent scores the film on a 20-point rubric and runs at least two motion passes and two polish passes before the final render, then writes `CREDITS.md`.

## Pricing model
- **cinetic**: MIT (LICENSE + GitHub API), free, no hosted tier. Personal account, repository created on 2026-09-28; 1,857 stars on 2026-12-14; latest release v2.0.0 (2026-11-29).
- **Remotion dependency**: free for individuals, non-profits and for-profit organisations of up to 3 employees (Remotion `LICENSE.md`). Above that, a Company License is required: the Remotion licence page lists $25 per month per seat for creating videos in a local environment, "including using AI agents", and $0.01 per render with a $100 monthly minimum for automated video products.
- **Assets**: Mixkit free licences for sound effects and music, CC BY 4.0 for the incompetech tracks (credit required), CC0 Simple Icons path data; company logos remain trademarks of their owners.

## LLM cost
- **🟢 Built-in**: the direction, code and critique run in your agent's model and subscription; the scripts are local Node code with no LLM and no API key.
- **Measured consumption (author's evaluation, `docs/evaluation.md`)**: about 626k tokens and 95 minutes of wall-clock time per film in round 7, 668k and 99 minutes in round 5, against 231k tokens and 33 minutes for the baseline (the same agent with Remotion's official agent skills). The model used is not named, so no money figure can be derived. On a subscription this draws on the usage allowance; with an API key it is billed per token.
- **Context cost (inferred from file sizes, not measured)**: 28 reference files totalling about 774 KB (film grammar 67 KB, type library 58 KB, UI library 48 KB, index 44 KB) sit behind a 24 KB `SKILL.md`; only the parts a film needs are meant to be read, but reviews of rendered stills add image tokens.
- **Compute**: rendering is described as "heavy"; previews are rendered at half size and the master once, and motion-blur renders multiply sub-frames (`render.sh --blur` estimates the cost, `--budget` caps it).

## What it's for
Producing short product films (launch films of 30–45 s by default, feature and update videos, loops, logo stings, vertical teasers, UI walkthroughs) from a coding agent, when a template-looking Remotion animation is not good enough and a motion designer is not available.

## Notes
- **What the evaluation shows, as stated by the author**: across six judged rounds on four briefs, cinetic met about 95% of the written expectations against 73% for the baseline, and won every comparison judged against its own house style. The neutral blind judge (a language-model "senior creative director" persona) preferred cinetic in 7 of 23 comparisons, 2 of 4 in the last round. The author states that the expectations were written alongside the skill and favour it ("read it as an upper bound"), that the house-style judge "is not independent evidence that viewers prefer the result", and that margins such as 35-31 fall within judge noise (an unchanged baseline film varied by up to 7 points between rounds). All judges are language models; no human panel. One run per brief per round.
- **v2 is not evaluated**: the judged rounds cover versions 0.1 to 1.0; v2.0.0 is a rework whose films are "tested by fresh agents" with no published results. No brief covers a UI walkthrough or a film longer than 25 s, while v2 targets 30–45 s launch films.
- **Imposed taste**: hard bans (serif wordmarks except a brand's own, cream paper, orange or amber accents, glow, purple, green, generated images, stock photos as wallpaper). The neutral judge often preferred exactly those looks. A supplied brand overrides the bans; without one, the films follow the author's taste.
- **Supply chain**: the agent runs Node scripts from a two-month-old repository owned by one personal account and downloads assets during a run. Read the scripts or pin a release before installing.
- **Alternatives**: Remotion's official agent skills (`remotion-best-practices`, the baseline of the evaluation) for a third of the tokens and time; a human motion designer for brand-critical films. For readable explanations rather than marketing films, see [human-readable output formats](../concepts/human-readable-output-formats.md).
- **Related**: [earshot](earshot.md), by the same author, makes and measures the film's sound effects in code (cinetic's `docs/INTEGRATION.md` path). [Hallmark](hallmark.md) applies the same approach (dealt directions, hard bans, measured gates, fresh-context review) to web pages.

## Source
https://github.com/Leonxlnx/cinetic (README, `skills/cinetic/SKILL.md`, `docs/evaluation.md`, CHANGELOG, LICENSE, `kit/package.json`, `kit/scripts/sfx.mjs` and `logos.mjs`) · GitHub API `repos/Leonxlnx/cinetic`, `releases/latest` and the repository tree · Remotion `LICENSE.md` (github.com/remotion-dev/remotion) and https://www.remotion.dev/license. *(verified on 2026-12-14)*
