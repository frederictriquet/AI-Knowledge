---
type: index
title: "Theme — RAG & context"
theme: rag-context
---

# 📚 RAG & context

> ⚙️ **Generated file** by `tools/build_index.py` — do not edit by hand.

_Augmenting the model through retrieval and managing context._

## Concepts (16)

### 🔴 Substance / core
- **[Context engineering (curating the attention budget)](../concepts/context-engineering.md)** — context engineering treats everything the model sees at each inference step (system prompt, tools, examples, message history, retrieved data) as a finite "attention budget" to be re-curated on every turn of an agent loop, the goal being the smallest set of high-signal tokens that makes the desired behaviour likely; prompt engineering, by contrast, optimizes one prompt written once.
- **[GraphRAG](../concepts/graphrag.md)** — build a knowledge graph and community summaries from the corpus, to answer the *global* questions that vector RAG fails to handle.
- **[Self-RAG](../concepts/self-rag.md)** — an LLM trained to decide *when* to retrieve and to *self-critique* the relevance and factual support of what it retrieves and generates, via "reflection tokens."
- **[Systematically improving your RAG](../concepts/systematically-improving-rag.md)** — treat a RAG system as a measurable product that you improve through metric-driven iterations, not as a fixed recipe.
- **[Vector memory: MIPS & ANN](../concepts/vector-memory-mips-ann.md)** — an agent's long-term memory is implemented as a maximum inner product search (MIPS) over a vector store, accelerated by approximate nearest neighbor (ANN) algorithms.

### 🟡 Tradeoff / intermediate
- **[Agentic RAG](../concepts/agentic-rag.md)** — an agent placed in front of retrieval that decides whether to search, where to search, reformulates, and iterates, instead of a fixed reactive RAG pipeline.
- **[Agentic RAG subtypes](../concepts/agentic-rag-subtypes.md)** — four families of agents for RAG: routing, query planning, ReAct, and plan-and-execute.
- **[Agentic chunking](../concepts/agentic-chunking.md)** — an LLM splits the text by unit of meaning and tags each piece with metadata, instead of applying mechanical fixed-size cuts.
- **[Corrective RAG (cRAG)](../concepts/corrective-rag.md)** — an LLM grader scores the retrieved passages; if poor → fallback to web search (Tavily) + query rewriting, otherwise an explicit refusal rather than a hallucination.
- **[HyDE (Hypothetical Document Embeddings)](../concepts/hyde.md)** — generate a *hypothetical* answer to the question, then search for documents close to that answer (and not to the question) to improve zero-shot retrieval.
- **[LLM Wiki: an LLM-maintained wiki instead of RAG](../concepts/llm-wiki-karpathy.md)** — rather than re-synthesizing from raw sources on every question (classic RAG), you have the LLM maintain a **persistent wiki** (interconnected markdown): a *compiled* knowledge layer whose value accumulates with each ingested source.
- **[RAG vs fine-tuning vs prompt engineering](../concepts/rag-vs-fine-tuning-vs-prompt-engineering.md)** — a comparison of the three levers for optimizing an LLM across four axes (approach, goals, resources, applications), presented as complementary and often combined.
- **[RAPTOR](../concepts/raptor.md)** — recursive *hierarchical* clustering and summarization of chunks (a tree), allowing retrieval at different levels of abstraction.
- **[Reranking (cross-encoders)](../concepts/reranking.md)** — re-ranking the retrieved top-k passages with a cross-encoder (query and passage go *together* through the model); the most cost-effective quality lever in practice, at the price of latency.

### 🟢 Overview / introductory
- **[Chunking strategies](../concepts/chunking-strategies.md)** — four families of chunking, from the most mechanical (fixed size) to the most costly (semantic, agentic), to be chosen according to the document's structure.
- **[Reports over RAG (RAG as a feature, not a benefit)](../concepts/reports-over-rag.md)** — Liu predicts a shift from "question-answer" RAG toward **report generation**, because the value of a report (decision support) far exceeds the time saved finding an answer.

## Tools (27)

- **[Agent Booster](../tools/agent-booster.md)** — _MCP server / CLI_
- **[Aider](../tools/aider.md)** — _CLI_
- **[Ansvar Compliance MCP (suite)](../tools/ansvar-compliance-mcp.md)** — _Suite of MCP servers (regulatory / legal data sources)_
- **[AWS Documentation MCP](../tools/aws-documentation-mcp.md)** — _Local MCP server (official AWS docs)_
- **[Chroma (ChromaDB)](../tools/chroma.md)** — _Vector database (library + server + Cloud SaaS)_
- **[CodeGraph](../tools/codegraph.md)** — _MCP server / CLI_
- **[Context7](../tools/context7.md)** — _MCP server + CLI/skill (library docs) — hosted service_
- **[cq (Shared Agent Learning)](../tools/cq.md)** — _Open standard + CLI / agent plugin / MCP server (multi-host)_
- **[Exa MCP](../tools/exa-mcp.md)** — _MCP server (web / neural search)_
- **[Firecrawl](../tools/firecrawl.md)** — _Web API + MCP server + CLI; self-hostable server_
- **[GitMCP](../tools/gitmcp.md)** — _Remote MCP server (GitHub repo → MCP)_
- **[Graphify](../tools/graphify.md)** — _Skill + CLI (AI coding assistants: Claude Code, Cursor, Codex, Gemini CLI…)_
- **[GraphMind](../tools/graphmind.md)** — _Desktop application / MCP server / CLI_
- **[Jevgrep](../tools/jevgrep.md)** — _CLI + Skill_
- **[LanceDB](../tools/lancedb.md)** — _Embedded open-source vector database (Apache 2.0) + cloud/Enterprise_
- **[LlamaIndex](../tools/llamaindex.md)** — _Python + TS framework (data/RAG + agents) + managed LlamaCloud/LlamaParse platform_
- **[Microsoft Learn MCP](../tools/microsoft-learn-mcp.md)** — _Remote MCP server (official Microsoft docs)_
- **[Milvus](../tools/milvus.md)** — _Open-source distributed vector database (Apache 2.0) + managed cloud (Zilliz)_
- **[Perplexity MCP](../tools/perplexity-mcp.md)** — _MCP server (hosted or local) over the Perplexity API Platform_
- **[pgvector](../tools/pgvector.md)** — _Open-source PostgreSQL extension (vector search)_
- **[Pinecone](../tools/pinecone.md)** — _Web service (managed vector database, proprietary)_
- **[Polaris (polarismcp.com)](../tools/polaris.md)** — _MCP server / CLI_
- **[Qdrant](../tools/qdrant.md)** — _Open-source vector database (Apache 2.0, Rust) self-host + managed cloud_
- **[Ref (ref.tools)](../tools/ref.md)** — _MCP server (up-to-date technical documentation)_
- **[turbopuffer](../tools/turbopuffer.md)** — _Web service (serverless vector + full-text search, proprietary)_
- **[Weaviate](../tools/weaviate.md)** — _Open-source vector database (BSD-3 core, Go) self-host + managed cloud_
- **[WhisperX](../tools/whisperx.md)** — _Library + CLI (Python)_
