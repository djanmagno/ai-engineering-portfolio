# AI Engineering Portfolio — Djan Magno

> **Building production-grade AI systems in public.** This repo documents the hands-on journey from foundations to a deployed agentic application — with eval harness, observability, and real commerce domain knowledge baked in.

---

## What I'm building

A 26-week learning arc spanning three technical tracks:

| Track | Focus | Output |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation end-to-end | Deployed RAG app + eval harness |
| **MCP + Agents** | Tool protocols, multi-agent orchestration, security | MCP server + orchestrated agent v1 |
| **Capstone** | Agentic commerce assistant (VTEX-like domain) | Cloud-deployed agent with RAG, tool use, eval, observability |

**The angle:** eval design + harness engineering + 5 years of commerce domain knowledge. Most AI demos never reach production because the gap between "it works locally" and "it works under real load with real data" is underestimated. That gap is what this portfolio is designed to close.

---

## Repository structure

```
ai-engineering-portfolio/
├── rag/                  # RAG experiments — chunking, vector DBs, retrieval evals
├── mcp-servers/          # Custom MCP servers (starting with obsidian-wrapper)
├── agents/               # Agent loops, orchestration, security checklist
├── capstone/             # Agentic commerce assistant — the main deliverable
└── mini-experiments/     # Quick explorations (nanoGPT forks, tokenizer mods, etc.)
```

---

## Tech stack

- **LLMs:** Claude (Anthropic API), AWS Bedrock
- **RAG:** Chroma / Pinecone, RAGAS eval framework
- **Agents:** MCP protocol, tool-use patterns from Anthropic's "Building Effective Agents"
- **Observability:** OpenTelemetry GenAI spec, Langfuse
- **Language:** Python

---

## Progress

| Checkpoint | Date | Status | Deliverable |
|---|---|---|---|
| CP 0.1 | 05/07/2026 | 🟡 In progress | Repo live + structure |
| CP 0.2 | 12/07/2026 | ⬜ Planned | Signal scanning skill |
| CP 1.1 | 26/07/2026 | ⬜ Planned | Transformer foundations + nanoGPT fork |
| CP 1.2 | 09/08/2026 | ⬜ Planned | Vector DB + RAG toy |
| CP 1.3 | 23/08/2026 | ⬜ Planned | RAG v0.2 + eval harness + first public demo |
| CP 2.1 | 06/09/2026 | ⬜ Planned | MCP server live |
| CP 2.2 | 20/09/2026 | ⬜ Planned | Multi-agent orchestrator |
| CP 2.3 | 04/10/2026 | ⬜ Planned | Eval harness + OWASP security checklist |
| CP 3.1 | 18/10/2026 | ⬜ Planned | Capstone v1 local |
| CP 3.2 | 01/11/2026 | ⬜ Planned | Capstone design doc |
| CP 3.3 | 15/11/2026 | ⬜ Planned | Deploy to AWS Bedrock |

---

## Writing

- **LinkedIn:** hands-on posts every 2 weeks starting week 3 — patterns, lessons learned, and what surprised me
- **Substack:** quarterly deep-dives at [@djanmagno](https://substack.com/@djanmagno)

---

## Background

5 years in commerce tech (solution engineering, VTEX ecosystem). Now going deep on the AI engineering stack, not just using LLMs, but understanding how to build reliable, observable, eval-driven systems around them.

---

*Work in progress — updated every checkpoint.*
