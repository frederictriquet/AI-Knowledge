---
title: "Parallel agent teams (the C-compiler case study)"
type: "Concept"
theme: multi-agent
level: 🟡
source_url: https://www.anthropic.com/research/building-c-compiler
source_title: "Building a C compiler with a team of parallel Claudes — Anthropic"
objectives: [code-generation, reliability, cost-control]
---

# Parallel agent teams (the C-compiler case study)

**In one sentence** — 16 Claude Opus 4.6 instances, each looping in its own container on a shared git repo with no orchestrator, wrote a from-scratch Rust C compiler that builds Linux 6.9 for just under $20,000 of API spend: per the author, what makes it work is the verifier and the split into independent units, and the result is a single experiment by an Anthropic researcher, not proof that the method generalises.

## In detail
- **Harness**: a bash `while true` loop relaunches `claude --dangerously-skip-permissions -p` with the same prompt (the author: run it in a container). The prompt asks the agent to break the problem into small pieces, track its work and keep going. Each agent runs in a Docker container, clones a bare upstream repo and pushes back to it.
- **Coordination is lock files in git**: an agent claims a task by writing `current_tasks/<task>.txt`; git's synchronization forces a second claimant to pick another task. Merge conflicts are frequent and resolved by the agents. No orchestrator, no inter-agent messaging, no high-level goal management: each agent picks the "next most obvious" problem.
- **The verifier carries the project.** The author: the task verifier must be "nearly perfect, otherwise Claude will solve the wrong problem". That meant compiler test suites, build scripts for open-source packages, a test for each observed failure mode, and a CI gate once new features kept breaking old ones.
- **Harness built for the model's limits** ([context engineering](context-engineering.md)): against context pollution, print a few lines, log the rest, put `ERROR` and its reason on one line for grep, precompute summaries; against time blindness, a default `--fast` option runs a 1% or 10% sample, deterministic per agent and random across VMs, so regressions are reproducible while coverage stays complete; against fresh-container amnesia, READMEs and progress files updated frequently.
- **Parallelism needs independent units.** Many failing tests: one per agent. After a 99% pass rate: one open-source project per agent (SQLite, Redis, libjpeg, Lua). The kernel is one giant task: every agent hit the same bug, fixed it and overwrote the others.
- **Specialised roles**: deduplicating re-implemented code, compiler performance, output-code efficiency, Rust design critique, documentation.
- **Scale**: nearly 2,000 sessions over two weeks, 2 billion input and 140 million output tokens, 100,000 lines, clean-room (no internet, Rust standard library only).

## Example
To unstick the kernel build, the author used GCC as a known-good oracle. A harness compiles most kernel files with GCC and a random remainder with Claude's compiler: if the kernel works, the bug is outside that subset; if it breaks, recompiling part of the subset with GCC narrows it down. Each agent can then chase a different file. Delta debugging was still needed afterwards for pairs of files that fail only together.

## Tradeoff / when to use it
- **Limits of the artifact** (the author's list): no 16-bit x86 code generator (its 16-bit output exceeds 60kb against Linux's 32k limit, so it calls GCC for real mode); its own assembler and linker remain buggy and the demo uses GCC's; not a drop-in replacement; with all optimisations on, its output is less efficient than GCC with all optimisations off; Rust quality well below an expert's. Attempts to fix these kept breaking existing functionality; the author places the result near the limit of Opus 4.6's abilities.
- **Evidence quality**: n = 1, run by an Anthropic researcher on his employer's model and framed as a capability benchmark of what models can just barely achieve. The 99% applies to "most" compiler test suites. "A fraction of what it would cost me" comes with no figure.
- **A favourable domain**: large existing test suites and a reference implementation to diff against. Work without a near-perfect automated verifier lacks the mechanism that kept 16 unsupervised agents on track; the agents optimise what the tests check.
- **Not for monolithic tasks** unless an oracle can split them; adding agents to one shared bug adds conflicts, not progress.
- **Cost and risk**: the author calls the spend extremely expensive next to the most expensive Claude Max plans. He warns that "it is easy to see tests pass and assume the job is done" and is uneasy about shipping code nobody personally verified.

## See also
- [Centralized vs decentralized networks](centralized-decentralized-networks.md) — this team is decentralised: shared repo state, no central coordinator
- [Collaboration strategies](collaboration-strategies.md) — role assignment, used here for dedup, performance and documentation agents
- [Deep agents](deep-agents.md) — file system as external memory, here README and progress files
- [TDD in the agent loop](tdd-in-the-agent-loop.md) — tests as the steering signal an unsupervised loop depends on
- [Agentic code review](agentic-code-review.md) — the verification bottleneck when agents write 100,000 lines nobody reads
- [Comprehension debt](comprehension-debt.md) — the cost of shipping a codebase no human wrote or read
