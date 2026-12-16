---
title: "Human-readable output formats (controlled language, diagrams, HTML, video)"
type: "Concept"
theme: prompting
level: 🟡
source_url: https://x.com/karpathy/status/2105819303471976479
source_title: "Andrej Karpathy on X: We'll be spending a lot more time trying to understand the outputs of language models (2026-10-02)"
objectives: [non-coder-practices, reliability]
---

# Human-readable output formats (controlled language, diagrams, HTML, video)

**In one sentence** — when the bottleneck moves from producing model output to understanding it, the requested format matters: Andrej Karpathy ranks prose in the ASD-STE100 controlled language, then diagrams, then interactive HTML pages, then bespoke explainer videos, each easier to absorb than the last, but each richer format is also harder to verify and costlier to produce, and none of the ranking is measured.

## In detail
**Premise.** Karpathy expects that "as LLMs get better, they will do more and more of the legwork autonomously, and a lot more of our work will rise up the abstractions into oversight and understanding". The output format is therefore part of the prompt and is chosen for the human reader; [structured outputs](structured-outputs-instructor.md) cover output read by a program.

**The four formats, in his order** (each introduced with "But even better"):
1. **Prose in ASD-STE100.** Ask the model to explain something in ASD-STE100, "a controlled language specification originally developed for aerospace maintenance documentation". He states that models are "well-versed" in it and that its constraints give text he often finds "a lot more readable". Because the specification is "quite stringent", he sometimes asks for "80% of the way to ASD-STE100".
2. **Diagrams or images** instead of prose.
3. **Web pages**: ask for the output "in HTML" to get an interactive page with animations.
4. **Bespoke explainer videos**, the format he is "most bullish on", for example "Create a 3b1b style video explainer on X. Use my ElevenLabs API key for audio narration", or a free alternative running on local compute.

He frames the last two as "large, custom, discardable software artifacts" that only make sense because intelligence and code are becoming abundant.

**What ASD-STE100 is.** Simplified Technical English, maintained by the ASD Simplified Technical English Maintenance Group (STEMG). It began as the AECMA Simplified English Guide (1986) to make aircraft maintenance documentation readable for people with basic English, became an international specification in 2005 and an international standard in 2025. Issue 9 (15 January 2025) is available as a free official copy on request (asd-ste100.org).

**Why it can help (reasoning, not measured).** A controlled language forces short declarative sentences, one idea each, with a restricted vocabulary. That removes hedges and compound sentences carrying several claims, which makes each statement easier to check (argument of a Menon Lab post, written by a team that builds retrieval systems: https://themenonlab.blog/blog/asd-ste100-simplified-technical-english-prompting).

## Example
An illustrative prompt for an error message or a contract clause: "Explain this about 80% of the way to ASD-STE100. Short sentences, one idea per sentence. Keep the exact technical terms, every number and every caveat from the input." The "80%" softening is Karpathy's; the fact-retention instruction is an addition that targets the main failure of simplified prose, dropping qualifications. Read the result against the original for the numbers and conditions before acting on it.

## Tradeoff / insight for a senior
- **Evidence**: one practitioner's experience ("Something I've had success with"), with no measurement; the "even better" ranking is a preference. The post drew 57,212 likes and 8.35 million views (fxtwitter API, 2026-12-14), a measure of attention that says nothing about effect. A widely shared fact-loss figure for strict ASD-STE100 prompting has no traceable primary source.
- **Look-alike compliance**: the STEMG white paper "ASD-STE100 and AI" (June 2026) states that automated STE compliance checks have "varying levels of accuracy" and that AI can "compromise controlled natural language discipline" and "introduce undetected inaccuracies". Expect STE-flavoured text, which is fine for personal reading. Regulated documentation that must comply with STE still needs trained writers and a checker; the STEMG endorses no AI tool.
- **Lost nuance**: STE was built for procedures and descriptions. Content whose caveats are the substance (risk analysis, research results) loses meaning when compressed; keep the default style or require every caveat explicitly.
- **Diagrams as code**: [Simon Willison (2026-11-28)](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) argues that a diagram or poster generated as code (SVG, HTML canvas, a Blender script) stays editable element by element, uses real fonts for text, and can be diffed, unlike a bitmap from an image model; he keeps image models for photorealism. His own example shows the limit: the environment did not render the SVG, so the model could not see its layout errors until he pasted screenshots. Ask for code-defined diagrams only with a render-and-check loop. One worked example, no measurement; he notes that some image models now offer layout control.
- **Readability against verifiability**: a clean diagram can hide a wrong arrow, and an animated page or narrated video persuades more than a paragraph while being harder to audit line by line. Easier understanding feeds the [comprehension debt](comprehension-debt.md) risk of accepting output without judgment unless the claims are checked against the source.
- **Cost, not quantified by the source** (the estimates here are deduced, not measured): controlled-language prose is short and adds little; an interactive HTML page likely costs thousands of output tokens plus fix-up turns; a video adds animation code, rendering, a text-to-speech service billed by usage and local compute. "Discardable" artifacts are cheap only under a flat-rate plan or at low volume.
- **Secrets**: "use my ElevenLabs API key" hands a credential to the agent; pass it through the environment, not the prompt (see [agent containment](agent-containment-sandboxing.md)).
- **Language**: the standard covers English only; in other languages only the general habit (short sentences, one idea each, fixed terms) carries over.
- **When not to use**: output consumed by a program (use [constrained decoding](constrained-decoding.md)), certified technical documentation, and texts where hedging is the content.

## See also
- [Comprehension debt & cognitive surrender](comprehension-debt.md)
- [Human-in-the-loop: static vs dynamic interrupts](human-in-the-loop-static-dynamic.md)
- [Finding your unknowns](finding-your-unknowns.md)
- [Structured outputs](structured-outputs-instructor.md)
- [Constrained decoding](constrained-decoding.md)
- [Agent containment](agent-containment-sandboxing.md)
