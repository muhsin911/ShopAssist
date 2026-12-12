# ShopAssist Build Status

- Current phase: Phase 0 - repository and foundation
- Completed: Initial project documentation merged to main; backend package scaffold generated locally
- Not completed: FastAPI app, typed settings, database integration, Docker setup, frontend, CI, and smoke tests
- GitHub repository: git@github.com:muhsin911/ShopAssist.git
- Runtime: Docker-only; no host virtual environment
- RAG plan: Document RAG for synthetic PDFs and curated wiki/policy content with PostgreSQL/pgvector and cosine distance; later bounded Agentic RAG; optional hybrid vector-and-graph study; public web retrieval disabled by default
- Checks: Documentation diff check passed; no automated tests run
- Other decisions: Backend pytest only; frontend lint/type-check/build; CI only, no CD or Azure
- Next action: Continue Phase 0 by implementing and validating the backend in Docker