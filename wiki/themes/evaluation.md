---
type: index
title: "Theme — Evaluation"
theme: evaluation
---

# 📊 Evaluation

> ⚙️ **Generated file** by `tools/build_index.py` — do not edit by hand.

_Measuring quality: evals, LLM judges, error analysis._

## Concepts (17)

### 🔴 Substance / core
- **[Agentic code review: from writing to verification](../concepts/agentic-code-review.md)** — When agents generate code faster than anyone can read it, the bottleneck moves from writing to **verification**: review becomes the highest-leverage skill, and the human shifts from "in the loop" to "on the loop".
- **[Data flywheel: collecting feedback](../concepts/data-flywheel-feedback.md)** — production data is the only durable asset of an LLM product: capturing user feedback (explicit and implicit) creates a *flywheel* that feeds evals, fine-tuning and guardrails alike — the competitive advantage that cannot be copied.
- **[Error analysis: look at your data](../concepts/error-analysis.md)** — Before any metric, manually read your product's traces, annotate undesirable behaviors, then build a taxonomy of failure modes and count their frequency.
- **[Eval-driven development](../concepts/eval-driven-development.md)** — Building an evaluation system specific to your domain is the foundation of an AI product: it creates the data → evals → improvement flywheel and unlocks everything else.
- **[Evaluating LLMs (task-specific evals)](../concepts/evaluating-llms.md)** — Off-the-shelf evals correlate poorly with application performance; Eugene proposes concrete evals, calibrated per task (classification, summarization, translation, toxicity), without ever giving up human evaluation.
- **[LLM-as-a-judge: doing it right](../concepts/llm-as-judge-correct.md)** — an LLM-as-a-judge is only valuable if it is aligned with the binary pass/fail judgment of a domain expert through an iterative protocol ("Critique Shadowing"), not through arbitrary 1-5 scores.
- **[Patterns for LLM systems in production](../concepts/llm-system-patterns.md)** — seven practical patterns to turn an LLM demo into a reliable product, organized along two axes: improve performance vs reduce cost/risk, and close to the data vs close to the user.
- **[Safety evaluation design (appropriate response rate, paired prompts, preregistration)](../concepts/safety-evaluation-design.md)** — a safety eval asks whether the model did the right thing for a given input, and Anthropic's recommendations, drawn from psychology's replication reforms, are to measure an appropriate-response rate against an expert rubric instead of a refusal rate, pair harmful with benign prompts to catch over-refusal, test multi-turn conversations with simulated users, fix the analysis before seeing results, and report uncertainty.
- **[Trajectory evaluation](../concepts/trajectory-evaluation.md)** — evaluate the sequence of decisions, tool calls and intermediate steps the agent took, not just the quality of its final answer.

### 🟡 Tradeoff / intermediate
- **[Contextual Retrieval](../concepts/contextual-retrieval.md)** — prefix each chunk with a short context (situating the chunk in its document) *before* embedding, to reduce retrieval failures caused by ambiguous chunks.
- **[Decision models for evals (threshold tuning and calibration)](../concepts/decision-models-for-evals.md)** — decision models (classification APIs that return a probability for a yes/no question, such as TypeSafe's Jev, Perplexity Decider, Liquid d1, Cloudflare Clef and OpenAI Decisions) can replace an LLM judge in pass/fail evals for a fraction of a cent per trace, but only after setting minimum precision and recall for the use case, tuning the decision threshold on labelled traces instead of keeping the default 0.50, and checking calibration before reading a score as a probability.
- **[Heterogeneous reviewers: low overlap between tools](../concepts/heterogeneous-reviewers.md)** — AI code reviewers overlap very little: rather than hunting for "the best" tool, run several with complementary strengths, like an ensemble.
- **[LLM-as-a-judge](../concepts/llm-as-a-judge.md)** — using an LLM, guided by a rubric of criteria, to automatically score an agent's outputs when there is no ground truth to compare against.
- **[LLM-evaluators (LLM judges) — Eugene's view](../concepts/llm-evaluators.md)** — a synthesis of two dozen papers on LLM-as-a-Judge: when and how to use them, their known biases, and how to align them with human criteria.
- **[TDD inside the agent loop](../concepts/tdd-in-the-agent-loop.md)** — telling a coding agent to run red-green-refactor by itself costs several times the tokens and showed no quality gain in a small exploratory eval, where non-TDD solutions were usually ranked higher. Most TDD benefits depend on a human in the loop; the author measures regression-test quality directly with mutation testing instead.
- **[Tool retrieval (RAG over tools)](../concepts/tool-retrieval.md)** — when you have hundreds of tools, **dynamically retrieve** a relevant subset per query instead of exposing them all in the prompt.

### 🟢 Overview / introductory
- **[RAG (Retrieval-Augmented Generation)](../concepts/rag.md)** — instead of answering from its training memory alone, the LLM **retrieves relevant passages from an external store** and injects them into the context to ground its answer on sources.

## Tools (16)

- **[Arize Phoenix / Arize AX](../tools/phoenix-arize.md)** — _Open-source library/app (Phoenix) + SaaS web service (Arize AX)_
- **[Braintrust](../tools/braintrust.md)** — _Web service (SaaS) + SDK_
- **[cinetic](../tools/cinetic.md)** — _Skill / Plugin (motion design, Remotion) + Node scripts_
- **[CodeRabbit](../tools/coderabbit.md)** — _Web service (GitHub/GitLab app) + IDE / CLI_
- **[Codex Security (OpenAI)](../tools/codex-security.md)** — _CLI (cs / codex-security) + TypeScript SDK + Codex plugin + GitHub Action; hosted Daybreak Defense Factory_
- **[Cursor BugBot](../tools/cursor-bugbot.md)** — _Web service (GitHub app)_
- **[dupehound](../tools/dupehound.md)** — _CLI / MCP server_
- **[earshot](../tools/earshot.md)** — _CLI / MCP server / Claude Code plugin + agent skills (Python, sound effects)_
- **[Greptile](../tools/greptile.md)** — _Web service (GitHub app)_
- **[Hallmark](../tools/hallmark.md)** — _Skill / Plugin (web design) + Node CLI linter_
- **[Inspect (UK AI Security Institute)](../tools/inspect-ai.md)** — _Library + CLI (Python), with a log viewer and a VS Code extension_
- **[Langfuse](../tools/langfuse.md)** — _Web service (cloud) + open-source self-host_
- **[LangSmith](../tools/langsmith.md)** — _Web service (SaaS) + SDK_
- **[PostHog (AI Observability)](../tools/posthog.md)** — _Web service (cloud) + open-source self-host, with an MCP server_
- **[PyRIT (Microsoft)](../tools/pyrit.md)** — _Python framework + CLI scanner (pyrit_scan, pyrit_shell) + browser GUI (CoPyRIT)_
- **[Sentry Seer](../tools/sentry-seer.md)** — _Web service (Sentry add-on)_
