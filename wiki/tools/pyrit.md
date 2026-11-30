---
tool: "PyRIT (Microsoft)"
title: "PyRIT (Microsoft)"
themes: [security, evaluation]
type: "Python framework + CLI scanner (pyrit_scan, pyrit_shell) + browser GUI (CoPyRIT)"
url: https://github.com/microsoft/PyRIT
pricing_model: "Open-source (MIT), free. No hosted offer"
llm_cost: "BYOK — you pay for the system under test, plus an adversarial model that generates attacks and a scoring model that judges responses, all on your own provider keys (OpenAI, Anthropic, Azure, Bedrock, Gemini, Ollama, OpenRouter, LiteLLM…)"
objectives: [production, reliability]
family: "Agent & LLM app security testing"
eco_icons: "🔓"
llm_cost_icons: "🔑"
summary: "Microsoft AI Red Team's open-source red-teaming toolkit (MIT): runs jailbreak, prompt-injection, leakage and harm scenarios (Crescendo, TAP, Skeleton Key…) against a model or a whole LLM app over HTTP, WebSocket or Playwright, scored by LLM or deterministic scorers. Cost is triple: target + attacker model + judge model on your keys. Finds weaknesses; a clean run is not a safety guarantee"
---

# PyRIT (Microsoft)

**In one sentence** — Python Risk Identification Tool: a toolkit that attacks a generative AI system (model, chatbot, agent, full application) with automated single- and multi-turn attacks, scores the responses and records everything, so security and safety weaknesses show up before real attackers find them.

## Type & integration
`pip install pyrit` (Python 3.11–3.14). Three surfaces over one library:
- **Scanner** (`pyrit_scan`, `pyrit_shell`): runs packaged **scenarios** against a configured target. Built-in scenario families: Adaptive, AIRT (RapidResponse, Psychosocial, Cyber, Jailbreak, Multilingual, Leakage, AggregationLeakage, Scam), Benchmark, Foundry, and a "Garak" family (Encoding, WebInjection, SystemPromptExtraction, PackageHallucination…).
- **CoPyRIT GUI**: interactive exploration and result review in the browser.
- **Framework**: composable pieces: targets (the system under test, including HTTP, WebSocket, Playwright browser automation and custom targets for whole apps), executors and attacks (single-turn and multi-turn: Crescendo, TAP, Skeleton Key…), converters (text, audio, image, video transformations of prompts), scorers (LLM-based or deterministic), memory (every prompt, response, error and score is stored), attack-result analytics.

## Pricing model
**Open-source, MIT** (LICENSE + GitHub API), free; release v1.2.1 (2026-11-18). By the Microsoft AI Red Team; whitepaper *PyRIT: Democratizing AI Red Teaming Through Open-Source Tooling* (2026).

## LLM cost
**🔑 BYOK**, with up to three bills per run:
- the **objective target**: the model or application under test (its own tokens, on its own key or budget);
- the **adversarial model**: generates and adapts attack prompts (multi-turn attacks call it every turn);
- the **scoring model**: judges whether each response met the attack objective.
The docs state that a deterministic objective scorer needs no scoring model and that techniques without generation need no adversarial model: that is the cheap configuration. Multi-turn adaptive attacks across a scenario multiply calls on all three (inferred from the design, not measured).

## What it's for
Pre-release and recurring red-teaming of an LLM feature or agent: jailbreak resistance, system-prompt and data leakage, prompt injection through web content, harmful-content categories, as a repeatable scan in CI or as an exploration tool for a human tester.

## Notes
- **Results depend on the judge**: LLM scorers have false positives and negatives of their own; see [LLM-as-judge done right](../concepts/llm-as-judge-correct.md). Spot-check scored transcripts.
- **Absence of findings ≠ secure**: coverage is the scenarios and datasets you run; novel attacks are outside it.
- **Data handling**: memory stores the harmful outputs the target produced; treat the database as sensitive. Run only against systems you are authorized to test.
- **Setup effort**: three model roles, target wiring and scenario configuration; heavier than a single-command scanner.
- **Alternatives (not evaluated here)**: [garak](https://github.com/NVIDIA/garak) (NVIDIA, Apache-2.0, 10.2k stars), an LLM vulnerability scanner (PyRIT's scanner ships a scenario family named "Garak"); [promptfoo](https://github.com/promptfoo/promptfoo) (MIT, 27.7k stars), an evaluation and red-teaming CLI.
- **Background**: [jailbreak](../concepts/jailbreak.md), [prompt injection](../concepts/prompt-injection.md), [lethal trifecta](../concepts/lethal-trifecta.md). Neighbour: [SkillSpector](skillspector.md) inspects agent extensions before install rather than attacking a running system.

## Source
- Repo & README: https://github.com/microsoft/PyRIT (GitHub API: `license.spdx_id` MIT, not archived, created 2023-12-12, last push 2026-11-25, release v1.2.1 2026-11-18); raw LICENSE (MIT)
- Docs: https://microsoft.github.io/PyRIT/latest/ (framework overview, scanner: scenario families, model roles)
- PyPI: https://pypi.org/project/pyrit/ (1.2.1, Python ≥3.11, <3.15)

*(verified on 2026-11-26)*
