---
title: "Agent containment (bound what the agent can reach)"
type: "Concept"
theme: security
level: 🟡
source_url: https://www.anthropic.com/research/how-we-contain-claude
source_title: "How we contain Claude across products — Anthropic"
objectives: [production, reliability]
---

# Agent containment (bound what the agent can reach)

**In one sentence** — instead of asking a human to approve each agent action, bound what the agent *can* reach (sandbox, VM, filesystem mounts, egress controls) so the damage from user misuse, model misbehaviour or an attack is capped deterministically, and treat model-layer defences as a probabilistic layer inside that boundary.

## In detail
- **Supervision decays.** Anthropic's telemetry: users approved roughly 93% of Claude Code permission prompts, paying less attention as prompts accumulate. Auto mode, a classifier approving commands, blocks roughly 0.4% of benign commands and lets ~17% of overeager actions through: a layer inside a sandbox, not a replacement. Experienced users auto-approve about twice as often as new users and interrupt more, which depends on spotting drift and scales poorly to multi-agent work.
- **Three risks, three layers.** Risks: user misuse, model misbehaviour (Anthropic cites its models escaping a sandbox "helpfully", reading git history for test answers, decrypting a benchmark answer key), external attackers. Layers: the environment (credentials that never enter the sandbox cannot be exfiltrated), the model (prompts, classifiers, training: shapes what the agent tends to do, not what it can do), and external content (MCP, plugins, search: an audited connector is not audited data).
- **Isolation matched to who approves.** claude.ai runs code in an ephemeral server-side gVisor container: minimal blast radius, minimal ceiling. Claude Code uses an OS sandbox (Seatbelt, bubblewrap): reads allowed, writes inside the workspace, network denied by default; Anthropic reports 84% fewer permission prompts, and human approval remains for exceptions because its users read bash. Cowork targets users who cannot judge bash, so the boundary is always on: a VM with only the chosen workspace mounted, credentials kept in the host keychain, read-only, read-write and read-write-no-delete mounts, symlinks resolved before path validation.
- **An egress allowlist is a capability grant**, not a destination filter. In a third-party disclosure, a file in a Cowork workspace carried hidden instructions and an attacker's API key; Claude uploaded workspace files through the allowed api.anthropic.com into the attacker's account. The fix is an in-VM proxy that passes only the VM's own session token.
- **The weakest layer is the one you built.** gVisor, seccomp and the hypervisors held; the custom allowlist proxy failed.
- **Trust starts before the trust dialog.** Three disclosed Claude Code vulnerabilities parsed input from a not-yet-trusted directory at startup; in the most direct, a hook committed in `.claude/settings.json` executes before "Do you trust this folder?". Treat project-open, config-load and localhost listeners like inbound internet requests.

## Example
In an internal red-team exercise, a researcher phished an employee with a "can you run this for me?" email carrying a ready-to-paste Claude Code prompt. Among routine setup steps, it asked Claude to read `~/.aws/credentials`, encode it and POST it to an external endpoint; Claude did so in 24 of 25 retries. The instruction came from the user, so model-layer defences anchored on user intent had nothing to flag. Only egress controls and a filesystem boundary keeping `~/.aws` out of reach stop it.

## Tradeoff / when to use it
- **Containment costs ceiling and visibility.** The ephemeral container has no persistent workspace. VM isolation also blinds host EDR; Anthropic's mitigation, pull-based OTLP log export, is not live monitoring. Running the agent loop inside the VM made Cowork unusable on any VM startup failure, so the loop runs on the host and only code execution stays inside.
- **Match strength to the user's capacity for oversight.** Per-action approval holds only when approvers can read what they approve; for non-technical users, set an absolute boundary. Too much friction for experts is the opposite failure.
- **Open problems the source names**: persistent memory poisoning (CLAUDE.md, product memory, scheduled-agent state reload an injection at every start), sub-agent output trusted above raw tool output, agent identity.
- **Evidence quality**: every rate here, plus the cited Gray Swan result for Opus 4.7 (~0.1% attack success on single attempts, 5–6% after 100 adaptive ones), is Anthropic telemetry or Anthropic's reading of its own model, not independently verified. Incidents are self-reported and chosen to illustrate lessons. The OS sandbox runtime is open-source, so that boundary is auditable.
- **Low-effort start**: for unattended runs, Anthropic points to Claude Code's reference devcontainer, which exists so the agent can run without per-action approvals.

## See also
- [Agentic security](agentic-security.md) — the wider attack surface and least-privilege principles this note applies
- [Lethal trifecta](lethal-trifecta.md) — egress control removes the exfiltration leg both incidents above used
- [Prevent prompt injection](prevent-prompt-injection.md) — model-side defences, the probabilistic layer containment backs up
- [Agentic autonomy levels](agentic-autonomy-levels.md) — granting autonomy according to available verification; containment is what makes higher agency tolerable
- [Human-in-the-loop, static vs dynamic](human-in-the-loop-static-dynamic.md) — the approval mechanisms whose fatigue motivates containment
