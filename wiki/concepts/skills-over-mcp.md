---
title: "Skills over MCP"
type: "Concept"
theme: interop-protocols
level: 🔴
source_url: https://modelcontextprotocol.io/extensions/skills/overview
source_title: "Skills — Model Context Protocol"
objectives: [production]
---

# Skills over MCP

**In one sentence** — the MCP extension `io.modelcontextprotocol/skills` (SEP-2640) lets a server ship [Agent Skills](agent-skills.md) next to its tools, as resources listed with a SHA-256 file manifest, so the guidance updates with the server; the price is server-authored instructions and code landing on the host, which the specification itself rates as a higher-risk surface than a remote tool call.

## In detail
**Protocol** (revision 2026-07-28 or later): the server declares the `resources` capability and the extension in `server/discover`.
- `skills/list` returns, per skill, the URI of its `SKILL.md` (scheme `skill://` recommended), the full frontmatter, and a manifest giving each file's URI, SHA-256 digest and byte size, or `"dynamic"` for generated content. Results are paginated and carry `ttlMs` / `cacheScope`.
- `skills/get` returns one entry by URI and must work for skills absent from the listing.
- Files are read with the existing `resources/read`; `resources/directory/read` is optional (`directoryRead: true`).
- Servers SHOULD stay under 512 files and 16 MiB per skill.

**Host obligations**:
- **Lazy retrieval**: no file is fetched on connection, listing or approval, only when the model needs it.
- **Verification**: reads are restricted to the retained manifest; each file's size and digest, and the frontmatter field by field, are checked before use.
- **Content-bound approval**: a persisted approval covers the exact set of URIs and digests; any changed, added or removed file revokes it.
- **Origin**: identity is (server, URI), names are not unique; content is tagged with its server; a same-name skill must never shadow another one, including local filesystem skills.
- **No implicit privileges**: `allowed-tools` from an MCP skill is ignored unless the user approves that grant; host-side code execution requires per-skill approval; a nested skill needs its own consent; a skill from server A cannot trigger a read on server B without a per-call approval naming both (confused-deputy guard).
- **Cache**: a disk cache must be writable only by the host or re-verified on every access, and kept out of filesystem-skill discovery paths.

## Example
The specification's walkthrough: `skills/list` returns `skill://code-review/SKILL.md` (149 bytes) and `skill://code-review/references/checklist.md` (65 bytes), each with its digest. The model selects the skill; the host asks for approval of that manifest, reads `SKILL.md`, checks size, digest and frontmatter, and loads it tagged with the server's origin. When the instructions say to read `references/checklist.md`, the host resolves the relative path inside the retained manifest, fetches it from the same server and verifies it before passing it on.

## Tradeoff / insight for a senior
- **Digests are not trust**: they are unsigned and come from the same server as the content. They prove the bytes match the listing, not that the listing is safe, and a `"dynamic"` skill cannot be bound to content at all. Skill text is untrusted model input ([prompt injection](prompt-injection.md), [agentic security](agentic-security.md)).
- **The spec is strict, hosts decide the defaults**: in Claude Code's auto permission mode no prompt appears and a classifier decides whether a skill loads without reading it; Anthropic scans skills only for claude.ai Directory connectors and Enterprise custom connectors, not for servers added by hand; the documentation warns that servers can change skills at any time (Claude Code MCP documentation). Approval bound to a manifest protects only where the host prompts.
- **Coverage is narrow**: Claude Code does not load MCP skills in headless runs (`claude -p`), the Agent SDK, GitHub Actions, cloud sessions, through cloud providers or a custom `ANTHROPIC_BASE_URL`. The community-maintained extension matrix lists full support in only a handful of clients (Claude web, Claude Code, VS Code GitHub Copilot, MCPJam, Archestra) and partial support in ChatGPT, fast-agent and MCP Inspector.
- **Context cost moves with the catalog**: each listed skill adds its metadata to the agent's catalog (about 100 tokens per skill per the Agent Skills specification); a server with many skills is a standing context cost even when its tools are deferred by [tool retrieval](tool-retrieval.md) (inferred, not measured).
- **When it pays**: a vendor that owns both the API and the know-how (multi-step workflows over its own tools) ships both as one versioned unit, and users install nothing extra. For a team's internal skills, a local folder or plugin has a smaller attack surface.

## Primary source
SEP-2640 (status Final); specification in https://github.com/modelcontextprotocol/ext-skills (`specification/beta/skills.mdx`), maintained by the Skills Over MCP Working Group.

## See also
- [Agent Skills](agent-skills.md)
- [MCP (Model Context Protocol)](mcp.md)
- [Tool retrieval](tool-retrieval.md)
- [Prompt injection](prompt-injection.md)
- [Agentic security](agentic-security.md)
- [Lethal trifecta](lethal-trifecta.md)
