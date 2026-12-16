# AI tools — census

Exploration base for AI tools, organized around **three major usage domains**:

| Domain | File | Coverage |
|---------|---------|------------|
| **Generating code** | [generating code](guides/generate-code-with-ai.md) | ✅ well stocked |
| **Embedding AI in a product** (integrated LLM, security, business agents) | [AI in a product](guides/ai-in-production.md) | 🟦 in progress |
| **AI for people who don't code** (marketing, sales…) | [for people who don't code](guides/ai-for-non-coders.md) | 🚧 to be built |

Each tool appears in the **topic page** of its objective(s), grouped by function **family** (tables generated from the frontmatter), and has a **detailed note** in [`tools/`](tools/). Candidates still to be triaged are in `tool-candidates.md` (repo root).

🗺️ Cross-cutting view: [**SDLC × AI tools — which tool for which phase**](sdlc-by-phase.md) (Mermaid diagram).

## Families by domain

**Generating code**
[1. Coding agents & IDEs](guides/generate-code-with-ai.md#fam-coding-agents-ides) · [2. Code knowledge](guides/generate-code-with-ai.md#fam-codebase-knowledge-graphs-search-memory) · [3. Token & behavior optimization](guides/control-token-cost.md#fam-token-agent-behavior-optimization) · [4. Workflow / methodology / spec-driven](guides/generate-code-with-ai.md#fam-workflow-methodology-spec-driven-development) · [5. Browser automation (MCP)](guides/generate-code-with-ai.md#fam-browser-automation-mcp-servers) · [6. Terminal / shell assistants](guides/generate-code-with-ai.md#fam-ai-assistants-for-terminal-shell) · [**7. AI code review**](guides/generate-code-with-ai.md#fam-ai-code-review) · [**8. Documentation & external MCP sources**](guides/generate-code-with-ai.md#fam-documentation-external-knowledge-sources-mcp-servers) · [**9. CI/CD, delivery & ops (AI)**](guides/generate-code-with-ai.md#fam-ci-cd-delivery-ai-assisted-operations) · [**10. UI & frontend design skills**](guides/generate-code-with-ai.md#fam-ui-frontend-design-skills) · [**11. AI security audit of code**](guides/generate-code-with-ai.md#fam-ai-security-audit-of-code)

**Embedding AI in a product**
[1. RAG infrastructure / vector databases](guides/ai-in-production.md#fam-rag-infrastructure-vector-databases) · [2. Generalist multi-agent frameworks](guides/ai-in-production.md#fam-general-purpose-multi-agent-frameworks-for-developers) · [3. MCP knowledge sources (business data)](guides/ai-in-production.md#fam-specialized-knowledge-data-sources-mcp-servers) · [4. Multi-agent orchestration & enterprise automation](guides/ai-in-production.md#fam-multi-agent-orchestration-enterprise-automation) · [5. Autonomous agents specialized by domain](guides/ai-in-production.md#fam-domain-specialized-autonomous-agents) · [6. Security — tools via MCP](guides/ai-in-production.md#fam-security-tools-exposed-via-mcp) · [7. Computer / desktop control](guides/ai-in-production.md#fam-computer-desktop-control) · [**8. LLMOps — evaluation & observability**](guides/build-reliable-llm-systems.md#fam-llmops-evaluation-observability) · [**9. LLM gateways / routers**](guides/control-token-cost.md#fam-llm-gateways-routers) · [**10. MCP development frameworks & infrastructure**](guides/ai-in-production.md#fam-mcp-development-frameworks-infrastructure) · [**11. Agent & LLM app security testing**](guides/ai-in-production.md#fam-agent-llm-app-security-testing) · [**12. Speech-to-text & transcription**](guides/ai-in-production.md#fam-speech-to-text-transcription)

**AI for people who don't code** — 🚧 to be defined.

## Reading grid: components of a loop → tool families

*[Loop engineering](concepts/loop-engineering.md)* (Addy Osmani) describes an autonomous agent loop in **6 components**. Each maps to a family of the census — handy for navigating between **theory** (`concepts/`) and **tools** (`tools/`):

| Loop component | Census family/families | Example tools |
|---------------------|---------------------------|-------------------|
| **Automations** (planning: `/loop`, `/goal`, GitHub Actions) | native Claude Code/Codex + [Agents & IDEs → orchestrators](guides/generate-code-with-ai.md#fam-coding-orchestrators-multi-agent-systems) | orchestrators that plan/restart agents |
| **Worktrees** (isolate parallel work) | [Agents & IDEs → orchestrators](guides/generate-code-with-ai.md#fam-coding-orchestrators-multi-agent-systems) | Conductor, Crystal, Orca, Supacode, Vibe Kanban |
| **Skills** (codify project knowledge, `SKILL.md`) | [Workflow / spec-driven](guides/generate-code-with-ai.md#fam-workflow-methodology-spec-driven-development) | Superpowers, gstack, BMAD-METHOD, Cavekit, Spec Kit |
| **Plugins / Connectors** (external tools via MCP) | [Browser automation](guides/generate-code-with-ai.md#fam-browser-automation-mcp-servers) & [MCP docs](guides/generate-code-with-ai.md#fam-documentation-external-knowledge-sources-mcp-servers) · product side: [business sources](guides/ai-in-production.md#fam-specialized-knowledge-data-sources-mcp-servers), [security](guides/ai-in-production.md#fam-security-tools-exposed-via-mcp), [desktop](guides/ai-in-production.md#fam-computer-desktop-control) | browser (Playwright…), docs (Context7, Ref…), data (Ansvar), security (Burp…) |
| **Sub-agents** (separate ideation / verification) | [Agents & IDEs → orchestrators](guides/generate-code-with-ai.md#fam-coding-orchestrators-multi-agent-systems) & [Code review](guides/generate-code-with-ai.md#fam-ai-code-review) | Liza, Ruflo (disciplined); CodeRabbit, Greptile (verification) |
| **State / Memory** (persistent memory on disk) | [Code knowledge](guides/generate-code-with-ai.md#fam-codebase-knowledge-graphs-search-memory) | Cavemem, GraphMind, Serena |

## Legend

**Type**: Application · MCP server · Plugin · Skill · CLI · IDE extension · Library · Web service

**Economic model** (icon):

| Icon | Meaning |
|-------|------|
| 🔓 | Open-source |
| 🎁 | Freemium (free + paid offer) |
| 🔁 | Subscription |
| 💳 | Pay-as-you-go |
| 🔒 | Proprietary / paid |

**LLM cost** — *who provides the LLM and how it is billed* (icon):

| Icon | Meaning |
|-------|------|
| 🟢 | *Built-in* — runs in/with Claude Code (or an existing subscription), or observes your own calls → no separate LLM cost |
| 📦 | *Included* — the vendor provides the LLM within the tool's price → predictable/capped cost |
| 💸 | *Resold per usage* — the vendor provides the LLM but bills by consumption (often with markup) |
| 🔑 | *BYOK* (Bring Your Own Key) — you provide your API key and pay the LLM provider directly per usage |
| ❓ | *Unverified* — LLM cost mechanism not publicly documented / not confirmed |

> One product can touch several families; it is classified by its primary use. Table row format: `**[Name](url)** · [📄](note) | Type | eco icon | LLM icon | one-line summary`.
