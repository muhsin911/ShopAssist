# ShopAssist

ShopAssist is a learning project: an AI-assisted customer support desk for a fictional
online shop. Customers can review their own orders, ask questions about store policies,
and create support tickets. Support agents review requests and propose actions; people
approve all simulated refunds.

## Scope

- FastAPI backend and responsive React/TypeScript browser frontend
- PostgreSQL for application data and pgvector for policy retrieval
- Document RAG over synthetic PDFs and curated wiki/policy content, with citations
- Bounded Agentic RAG using authorized tools; optional hybrid vector-and-graph RAG study
- ReAct and LangGraph workflows with human approval
- Restricted MCP tools
- Backend pytest tests and GitHub Actions CI

All data is synthetic. The project does not connect to real payment providers or issue
real refunds.

Live customer and commerce data comes from authorized APIs, not the vector index. Public
web retrieval is optional, allowlisted, and disabled by default.

## Project documents

- [Build prompt](./PROJECT_PROMPT.md): implementation requirements and learning workflow
- [Status](./docs/STATUS.md): current phase, checks, and next step

## Current status

Phase 0 - repository and foundation in progress. See `docs/STATUS.md` for the current
checkpoint.