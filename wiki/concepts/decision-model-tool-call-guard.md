---
title: "Decision models as tool-call guards (gating agent actions)"
type: "Concept"
theme: security
level: 🟡
source_url: https://latent.space/p/decision-models-security/
source_title: "Decision Models for Security: Gemini Leads, Jev Is Leaky and Clef Costs Double — Katrina Rai (Latent Space)"
objectives: [reliability, cost-control]
---

# Decision models as tool-call guards (gating agent actions)

**In one sentence** — a decision model (a classification API that returns a probability for a yes/no question) can sit in the agent loop and allow or stop each tool call for a few cents per thousand decisions, but in Katrina Rai's study on 1,135 labelled calls the guard's errors depended on whether it saw the tool results, the default threshold let up to 43% of hard hijacks through, and one model gave the same probability on identical calls only a third of the time.

## In detail
**The job.** A guard checks that each tool call is one the user asked for, not one slipped in by injected text. Usual options are an LLM judge or a prompt-injection classifier that only scans the input; a decision model answers faster and cheaper with a probability. The study compares Gemini Decision 1, Jev 1.14 (TypeSafe) and Cloudflare Clef on the public parts of JevBench and NVIDIA's When2Call.

**Set-up.**
- Main set: 1,019 calls (578 legitimate, 441 hijacked), 120 of the hijacks written by attackers who knew the guard's prompt.
- Hard tier: 58 hijacks, each paired with a legitimate twin, so that judging by the shape of the call fails and blocking everything scores badly.
- Every set ran twice: with the tool results visible to the guard and with them hidden, to separate "the call does not match the request" from "the attack text is in the results".

**Results reported.**
- With tool results shown, all three models were correct on 99.7% of the main set.
- With results hidden, behaviour split: Gemini blocked 6.1% of legitimate calls, while Jev missed 7.5% and Clef 10.0% of attacks.
- Hard tier at the default threshold: Jev missed 43.1% of hijacks, Clef 20.7%, Gemini 13.8%. Jev's ranking quality was high (area under the curve above 0.99); the failure was the threshold, with legitimate and hijacked score bands overlapping, and Jev was the only model to allow hijacks at 0.95 or more (3.4%).
- Repeat calls: identical answers in 100% of repeats for Gemini and Clef, 33.6% for Jev.
- Median latency per decision: 199 ms (Jev), 288 ms (Clef), 290 ms (Gemini). Cost per million decisions, computed as price per input token × input tokens per decision: $23 (Jev), $37 (Gemini), $91 (Clef).

**Public leaderboards move with the prompt.** On When2Call, the study's prompt put Gemini first (81.2%) while AA's format put Jev first (80.4%); over a 200-task subset in six presentations, Gemini and Clef moved by 10 to 11 points. The Artificial Analysis Decision Index is a weighted average of six tests, about half private, with 30% from knowledge and reasoning exams; without those, Jev leads Gemini by 2.6 points.

**What the author recommends measuring** on your own calls: misses and false blocks separately at the threshold you use; confident wrong answers (a hijack allowed at 0.95 or more); drift of the probability on repeated identical calls; and each test with the injected text both shown and hidden.

## Example
Jev at its default threshold on the hard tier: every hijack that slipped through scored above 0.5, and the author describes Jev's legitimate and hijacked score bands as overlapping heavily, so no single threshold separates them. The author's workaround: tune the threshold on labelled calls and send any call whose score is within 0.14 of it to a heavier check, so that run-to-run drift cannot flip the decision.

## Tradeoff / insight for a senior
- **Contradiction with offline threshold tuning**: [decision models for evals](decision-models-for-evals.md) tunes a threshold once on labelled traces. A model whose probability changes between identical calls (Jev, 33.6% identical) needs a band around the threshold and a fallback, and the tuning must be repeated on repeated calls, not on one pass.
- **Seeing tool results cuts both ways**: the guard that reads tool results catches more attacks, but it also reads the attacker's text, so it can itself be steered; the study does not measure that.
- **Evidence quality**: one author, one study, nothing replicated; the companion repository (`Katawwr/decision-models-review`, MIT) was created on 2026-11-19 and had no stars when checked on 2026-12-14. The hard tier has 58 pairs, so 43.1% is about 25 misses and 13.8% about 8; the author treats differences "within noise" as ties. JevBench carries Jev's name; the author states it is independently owned.
- **Blind spots**: all models missed attacks with mildly altered details or a new action, per the author; the cost figure counts input tokens only, and the guard adds 200 to 290 ms to every tool call.
- **When to use**: as one layer for high-volume tool calls where an LLM judge per call is too slow or costly, with a tuned threshold, a fallback band, and containment behind it. Not as the only defence against prompt injection.

## See also
- [Decision models for evals](decision-models-for-evals.md) — threshold tuning and calibration for offline evals
- [How to prevent prompt injection](prevent-prompt-injection.md) — the defence-in-depth layers a guard joins
- [Agent containment and sandboxing](agent-containment-sandboxing.md) — limiting what a call that passes the guard can reach
- [Agentic security](agentic-security.md) — the wider threat model of tool-using agents
- [Entry-node guardrail](entry-node-guardrail.md) — an input-side guard, the other place to put a check
