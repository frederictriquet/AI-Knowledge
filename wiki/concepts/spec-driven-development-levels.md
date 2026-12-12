---
title: "Spec-driven development: spec-first, spec-anchored, spec-as-source"
type: "Concept"
theme: prompting
level: 🟡
source_url: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
source_title: "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl — Birgitta Böckeler (martinfowler.com)"
objectives: [code-generation, reliability]
---

# Spec-driven development: spec-first, spec-anchored, spec-as-source

**In one sentence** — "spec-driven development" (SDD) covers three different commitments: write a spec before coding with AI (spec-first), keep that spec to evolve the feature (spec-anchored), or edit only the spec and regenerate the code (spec-as-source); a hands-on trial of Kiro, spec-kit and Tessl finds the tools mostly at the first level, with a review load that can exceed writing the code.

## In detail
- **What a spec is.** A structured, behaviour-oriented natural-language artifact (or set of artifacts) describing functionality and guiding a coding agent; the closest shared definition is a product requirements document. It is distinct from the *memory bank* (rules files, product and architecture descriptions), which applies to every session, whereas a spec applies only to tasks touching that functionality.
- **The three levels** build on each other. Every SDD approach the author found is spec-first; few say how the spec is maintained afterwards.
- **Three tools, as tried in September 2025** (article dated 15 October 2025; a snapshot of fast-moving products):
  - *Kiro*, the lightest: Requirements (user stories with GIVEN/WHEN/THEN acceptance criteria) → Design → Tasks, one markdown file each, inside a VS Code-based editor; its memory bank is called "steering". It stays at the spec-first level.
  - *[spec-kit](../tools/spec-kit.md)* (GitHub): a CLI plus slash commands; a constitution of "immutable" principles, then a repeated Specify → Plan → Tasks cycle driven by templates and checklists. The checklists act as a definition of done but are interpreted by the model, so nothing guarantees them. GitHub's blog presents specs as living artifacts, yet the tool opens a branch per spec, which ties a spec to a change request rather than a feature: spec-first in practice, in the author's reading.
  - *Tessl* (private beta at the time): a CLI that doubles as an MCP server, the only one aiming at spec-anchored and exploring spec-as-source. In the version tried, one spec maps to one code file, generated code carries `// GENERATED FROM SPEC - DO NOT EDIT`, and `tessl build` regenerates it. Regenerating from the same spec still produced different code; tightening the spec for repeatability ran into the old difficulty of writing an unambiguous, complete specification.
- **Observations.**
  - *Problem size*: Kiro and spec-kit each impose one workflow. On a feature the author sized at 3–5 story points, spec-kit's steps and files felt like overkill; the author estimates plain AI-assisted coding would have delivered it in the same time with more control.
  - *Review burden*: spec-kit's markdown files were repetitive with each other and with existing code, some already contained code; the author would rather review code.
  - *False sense of control*: larger context windows did not mean instructions were followed. spec-kit's research step described existing classes, and the agent regenerated them as duplicates; elsewhere it over-applied a constitution article.
  - *Functional vs technical spec*: the boundary stayed unclear in spec-kit's own tutorial and docs.
  - *MDD parallel*: spec-as-source resembles model-driven development, where UML or textual-DSL models fed custom code generators and never took off for business applications. LLMs remove the parser and generator overhead but bring non-determinism and lose the tool support that checked specs for validity and completeness; the risk is inflexibility *and* non-determinism.

## Example
Asked to fix a small bug, Kiro's requirements step produced 4 user stories with 16 acceptance criteria, including: "As a developer, I want the transformation function to handle edge cases gracefully, so that the system remains robust when new category formats are introduced." The author's verdict: a sledgehammer to crack a nut.

## Tradeoff / when to use it
- **Evidence quality.** One practitioner, short trials: a single surviving Kiro design document, a spec-kit feature never finished, Tessl in private beta. The author has no long-term usage reports on real codebases and notes that two of the three tools are harder to introduce into an existing codebase, so brownfield fit is untested. Not a benchmark.
- **What holds.** Spec-first itself is useful; the author writes specs for agents too. The doubts target heavy tooling and the two upper levels.
- **Who it is not for.** Small fixes (see Example). Large, unclear features, which need product and stakeholder work that the tools assume a developer will do. The source gives no positive sizing rule between the two.
- **Simpler alternative.** A hand-written spec handed to the agent, then small iterative steps; the author argues small steps have historically kept teams in control, which sits uneasily with heavy up-front spec design.
- **Vocabulary.** The term is already semantically diffused, sometimes meaning no more than "detailed prompt": ask which level someone means before comparing tools.

## See also
- [GitHub Spec Kit](../tools/spec-kit.md) — tool note for one of the three tools reviewed
- [Finding your unknowns](finding-your-unknowns.md) — specs as one way to close the map–territory gap, and their limits
- [Comprehension debt](comprehension-debt.md) — what generated code costs when nobody reads it
- [Agentic code review](agentic-code-review.md) — the verification load SDD shifts onto spec and code review
- [TDD in the agent loop](tdd-in-the-agent-loop.md) — the test-first analogy often drawn with SDD
