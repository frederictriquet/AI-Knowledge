---
tool: "earshot"
title: "earshot"
themes: [tools-function-calling, evaluation]
type: "CLI / MCP server / Claude Code plugin + agent skills (Python, sound effects)"
url: https://github.com/Leonxlnx/earshot
pricing_model: "Open-source (MIT), free. Rendered sounds belong to whoever renders them, commercial use included, no credit required. Listening models under their own licences (CLAP Apache-2.0, AST BSD-3-Clause)"
llm_cost: "Built-in — the agent drives it through the CLI or MCP server; sound making and listening run locally on CPU with no LLM and no key. Optional Gemini critique (`earshot llm`, MCP `llm_critique`) on your own GEMINI_API_KEY, after explicit upload consent"
objectives: [code-generation]
family: "UI & frontend design skills"
eco_icons: "🔓"
llm_cost_icons: "🟢🔑"
summary: "Open-source (MIT) CPU tool that lets a coding agent make sound effects from words (922 designs rendered by code, no audio model, no audio files shipped) and 'hear' sound files through two local listening models (describe, rank, timing against cuts, launch-film critique); CLI, 20-tool MCP server, Claude Code plugin. ⚠️ listening needs the `listen` extra and ~1.1 GB of models; made sounds judged by ear by one non-blind listener; the README warns its search can please its own models without sounding better"
---

# earshot

**In one sentence** — local Python tool that gives a coding agent, which cannot hear, a way to make sound effects from a request in words (rendered by code from a catalogue of designs) and to measure and describe existing sound files through two open listening models.

## Type & integration
- **Install**: from GitHub only (`pip install "earshot @ git+https://github.com/Leonxlnx/earshot"` or `uv tool install "earshot[...] @ git+…"`); the `earshot` name on PyPI belongs to another project. Python 3.10+, CPU only; ffmpeg only for ogg/mp3/m4a/webm output and for reading video.
- **Extras decide what works**: the base install (numpy, scipy, soundfile, soxr, numba; about 350 MB, no model) makes sounds. `mcp` adds the MCP server; `listen` adds torch, transformers, librosa and the listening models; `measure`, `images`, `llm` and `all` exist too. `earshot[mcp]` alone gives an MCP server whose listening tools answer with the install command instead of a result.
- **Agent surfaces**: an MCP server with 20 tools (`claude mcp add earshot --scope user -e EARSHOT_THREADS=3 -- earshot mcp`): `make`, `make_set`, `sounds`, `build`, `measure`, `describe`, `match`, `rank`, `find`, `compare`, `ab`, `realness`, `timeline`, `sheet`, `critique`, `doctor`, `llm_critique`, `sfx_list`, `sfx_render`, `kit_render`. The repository is also a Claude Code plugin and marketplace (`/plugin marketplace add Leonxlnx/earshot`) with two skills (`earshot`, `real-sound`) and two commands (`/earshot:make`, `/earshot:make-set ui|game|arcade|film`); the plugin starts the `earshot` binary already on PATH and installs nothing itself. A Python API (`from earshot import api`) is also available.
- **Making** (`make`): a model-free parser reads the request (thing, material, surface, length, count, eight feel axes), ranks a catalogue of 922 designs in 384 families (interface, foley, ambience beds, game, chip, drums, film and motion hits, three music loops), renders a new take and checks it for clicks, cut tails, clipping and DC. 309 designs are learned from 692 public-domain recordings kept as parameters, not audio. When nothing fits, the answer says so and names the `earshot build` call that assembles the sound from recorded parts in a JSON recipe (99 recipes ship).
- **Film tools**: a bank of 252 code-stored effects and sound kits with presets (`calm`, `crisp`, `minimal`, `launch`); `forge`, an evolutionary search that tunes a synthesis recipe against the listening models and your own reference recordings; `fit`, which turns a recording into a synthesis recipe.
- **Listening** (`listen` extra): CLAP `laion/larger_clap_general` (text-audio embeddings) and the AudioSet tagger `MIT/ast-finetuned-audioset-10-10-0.4593`, pinned revisions, about 1.1 GB to download and 2.2 GB on disk, cached locally and never re-downloaded. `critique` scores a soundtrack against a profile of 7 launch films picked by the author and lists timestamped fixes; `timeline` reports what sounds when and how hits line up with cuts.

## Pricing model
- MIT for the code (LICENSE, GitHub API, `plugin.json`). Free, no hosted tier, no account.
- Output: sounds rendered by `make`, `sfx`, `kit` and `forge` are free for any use, commercial included, without credit. The learned designs come from CC0 or public-domain recordings (BigSoundBank, Kenney, VCSL, VSCO-2 CE, Karoryfer, CC0 Freesound uploads), each credited in a `CREDITS.md`. A `fit` of your own recording keeps that recording's licence.
- Maturity: personal account (Leon Lin), repository created on 2026-10-15, release v1.0.0 on 2026-11-20, last push on 2026-11-22; 7,428 stars and 594 forks on 2026-12-18.

## LLM cost
- **🟢 Built-in**: earshot itself calls no LLM. The agent reads its text answers in your existing session and subscription; making and listening run on your CPU.
- **🔑 Optional**: `earshot llm` / `llm_critique` sends the audio to Google Gemini (default model `gemini-3.8-flash`, `EARSHOT_GEMINI_MODEL` to change it) with your own `GEMINI_API_KEY`, only after explicit consent (`--yes-upload`); billed by Google on your key. The author states this critique has not been validated.
- **Context cost (inferred from file sizes, not measured)**: the `earshot` skill's `SKILL.md` is about 48 KB (roughly 12k tokens) and `real-sound` about 16 KB, loaded when they trigger; the 20 MCP tool schemas sit in every session where the server is registered. No token figure is published.
- **Compute**: each CLI listening call is a new process that loads the models (27 s measured by the author on a Ryzen 7 260 laptop, 20–40 s in the README), then `describe` of a short sound about 17 s, `rank` about 2.8 s per new file. The MCP server or one Python process keeps the models loaded; `MCP_TIMEOUT=60000` is advised on slow machines. `make` loads no model and takes a few seconds; the first call compiles the numba loops once.

## What it's for
Giving interfaces, games and short product films built by a coding agent their sound effects without a sound library or a paid generative audio API, and letting the agent check sound it cannot hear: whether a file is the kind of sound asked for, which of several candidates fits a description best, where the clean moment is in a long recording, and whether hits land on the cuts. The [cinetic](cinetic.md) motion-design skill by the same author calls it for film sound (`docs/INTEGRATION.md`).

## Notes
- **Validation by the author** (`docs/VALIDATION.md`, `docs/LIMITS.md`): on a held-out set of 125 files, a "strong" description match is the right kind of sound about 98% of the time at a 3% base rate but the exact variant only 61% of the time, and only half of the true matches reach "strong"; that band's ratio rests on 3 wrong pairs. Real-versus-synthesized detection reaches ROC-AUC 0.922 in grouped cross-validation. All of it was run on one sound library (Freesound and Mixkit picks for one film), 7 launch films and three synthesis code bases; the author lists other domains as untested.
- **Quality of made sounds**: judged by ear by one listener, the maintainer, on pages that were not blind; the sounds built last (current `ui` set, rebuilt film and motion hits, recorded-stroke drums, cookbook recipes) have not been judged by ear. The `forge` blind test is one listener, five sounds, 8 picks out of 15. The author states that earshot's listening models did not predict the judgements by ear, and that `forge` "optimises earshot's own models, which can be pleased without the sound getting better" (a Goodhart risk, see [benchmark grader validity](../concepts/benchmark-grader-validity.md)).
- **What it cannot judge** (`LIMITS.md`): taste and emotion, licences and provenance, speech content, anything above 14 kHz through the models, a synthetic layer hidden under a louder mix. Tags of events inside a busy mix are right about half the time when exposed, a quarter under music. The launch-film critique encodes one style (modern SaaS and AI launch films) and penalises films that do not follow it; `earshot profile` builds a profile from your own references.
- **Weight of popularity**: 7,428 stars in about two months on a single-maintainer project; no independent evaluation found.
- **Supply chain**: installed from a Git URL rather than a registry, with torch and Hub model downloads on the listening path. Pin a commit or the v1.0.0 tag.
- **Alternatives**: a curated CC0 library (Freesound with its CC0 filter, Kenney, Sonniss GDC bundles) when real recordings are wanted and no listening is needed; hosted generative sound-effect models when a sound outside the catalogue is needed quickly and a per-use API cost is acceptable; [cinetic](cinetic.md)'s own sound catalogue (Mixkit) for films made with that skill.

## Source
https://github.com/Leonxlnx/earshot (README, LICENSE, CHANGELOG, `pyproject.toml`, `.claude-plugin/plugin.json` and `marketplace.json`, `docs/LIMITS.md`, `docs/VALIDATION.md`, `earshot/llm.py`, `skills/` tree) · GitHub API `repos/Leonxlnx/earshot`, `releases/latest` and the repository tree. *(verified on 2026-12-18)*
