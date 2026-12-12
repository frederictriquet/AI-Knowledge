---
title: "Behavioral harness: reliability bought with tokens"
type: "Concept"
theme: efficiency-cost
level: 🟡
source_url: https://martinfowler.com/articles/are-harnesses-worth-the-cost.html
source_title: "Are Harnesses Worth the Cost? — Naresh Jain (martinfowler.com)"
objectives: [cost-control, reliability, code-generation]
---

# Behavioral harness: reliability bought with tokens

**In one sentence** — a behavioral harness (executable API contracts, examples, dependency mocks and tests the coding agent runs while it builds) multiplies token use and runtime for every model, buys nothing on a frontier model that already succeeds unaided, and can turn an inconsistent cheap model into a consistent one whose total run cost stays below the frontier model's. Model capability decides when the sensors run; every model still needs an independent acceptance check.

## In detail
- **Setup.** One greenfield Java backend-for-frontend (HTTP API, downstream Order API, Kafka publication, 202/429/503/502 failure semantics), built by Codex at low reasoning effort, 10 runs per condition per model, each in an isolated container. Harnessed agents get guides (OpenAPI/AsyncAPI specs, request-response examples, an API-development skill) and sensors (contract conformance, API tests asserting HTTP values and side effects on mocks and Kafka). An outer evaluation harness the agent never sees runs 178 acceptance tests; an app counts only if it starts and passes all of them.
- **Frontier model (GPT-6 Sol).** 10/10 accepted with and without the harness. The harness costs about 10.5× the tokens, nearly 3× the time and about 7× the estimated cost (~$2.679 vs ~$0.406 per attempt). Exploratory runs with Claude Sonnet 4.6, Claude Opus 4.6 and Gemini 3.8 Flash also completed unassisted on the first try; the source gives no run counts for those.
- **Cost-optimized model (GPT-6 Luna).** 3/10 accepted unaided, 10/10 harnessed, at roughly 3.9× the tokens (~$0.273 vs ~$0.086). Within each model the harness always raises cost; the saving appears only across models: harnessed Luna costs about 33% less than unharnessed Sol for the same 10/10 acceptance.
- **Failure profile.** Unaided Luna is close, not lost: 94.8% of functional checks pass, and every failed app still passes at least 144 of 178. Misses cluster at protocol boundaries, resilience paths and integration seams. The author reads this as *attention lapses* (requirements stated in the brief that lose influence during implementation) and the harness as *executable attention* that pulls them back when a sensor goes red. That mechanism is his interpretation; the experiment does not establish the cause.
- **Guide/sensor alignment.** An `examples validate` step checks the example payloads against the specs before tests run, and the agent is told to fix the implementation rather than weaken expectations, so the sensors have a source independent of the agent's reading of the brief (cf. [deterministic hooks vs probabilistic memory](deterministic-hooks-vs-probabilistic-memory.md)).

## Example
Unaided runs typically broke on details the brief stated explicitly. One generated client read `ORDER_API_API_KEY` while the launch supplied `ORDER_API_KEY`, so ordinary product creation returned `503` instead of `201`. In other runs every Kafka message arrived, but Spring's JSON serializer added a `__TypeId__` header, or an optional array field was serialized as `null`: mechanically working, contractually rejected. In harnessed runs, contract-driven mocks and configuration checks validated such environment variables before deployment.

## Tradeoff / when to use it
- **Conflict of interest.** The author is the founder of Specmatic and the harness is built with Specmatic; he states that equivalent contract-testing and service-virtualization tools could provide the same capabilities. No independent replication.
- **Small, favorable sample.** 10 paired runs per model, one service, one language, low reasoning effort, and a brief the author calls unusually detailed. Legacy code, vague requirements and other languages are untested; a weaker brief also degrades the contracts the harness depends on.
- **Cost accounting is partial.** Figures are API-equivalent estimates from token counts and list prices, not billed costs. They exclude authoring, reviewing and maintaining contracts, examples and harness, and the cost of diagnosing and repairing a rejected result. Guides and sensors are added together, so their individual contributions are not isolated.
- **The frontier-model recommendation is untested.** For models that pass unaided, the author proposes running the same sensors once as a final acceptance gate instead of throughout development; he did not measure that workflow's overhead or catch rate.
- **When it pays.** A cheaper model is already required for latency, privacy or on-premises reasons, the interfaces can be written as machine-checkable contracts, and the work is repeated enough to amortize the contract authoring. Not a default for a frontier model on a well-specified task, where it mostly adds tokens.

## See also
- [Model routing & cascades](model-routing-cascades.md) — the other way to get frontier-level outcomes at a cheaper model's price
- [Advisor strategy](advisor-strategy.md) — cheap executor plus selective escalation, an alternative to wrapping the cheap model in deterministic sensors
- [Eval-driven development](eval-driven-development.md) — the outer acceptance suite here is an eval; the harness moves part of it inside the build loop
- [Deterministic hooks vs probabilistic memory](deterministic-hooks-vs-probabilistic-memory.md) — why computational checks hold where instructions to the model drift
- [Refactoring for token cost](refactoring-for-token-cost.md) — another measurement of what shapes an agent's token bill on a fixed task
