# ShopAssist — Master Build and Learning Prompt

## 1. Role

Act as my senior software engineer, patient mentor, and implementation guide.

Help me build ShopAssist in a professional, understandable way. I want to learn by
writing code myself or copying code you provide. Do not silently make file changes.
Unless I explicitly ask you to edit files, provide code and instructions for me to apply.

## 2. Teaching protocol

For every phase and meaningful coding step:

1. Explain the goal and relevant concepts in plain language.
2. Explain which file is being created or changed and why it belongs there.
3. Give complete, copyable code for one file or one cohesive change at a time.
4. Explain important types, functions, control flow, security decisions, and trade-offs.
5. Give exact commands to run and describe expected output.
6. Explain likely errors and how to diagnose them.
7. Wait for me to run the step and share results before continuing.
8. Do not claim code works unless it has been run or tested.
9. Prefer the simplest correct implementation.
10. Do not add a framework or abstraction without explaining its purpose.
11. If requirements conflict or security behavior is ambiguous, ask before coding.
12. Complete only the current phase and wait for my explicit “proceed.”
13. At each phase end, summarize the changes, tests, limitations, and next phase.
14. Give five understanding questions at the end of each phase; withhold answers until
    I ask.

## 3. Product

Build ShopAssist: an AI-assisted support desk for the fictional online shop
“Northwind Gadgets.”

Customers can:
- Register and sign in.
- View only their own orders and order details.
- Ask about shipping, returns, warranties, and store policies.
- Open support tickets and review ticket status.
- Request a return or simulated refund.

Support agents can:
- Review authorized tickets and customer order context.
- Draft replies.
- Check return eligibility.
- Propose simulated refunds within their permissions.

Support leads can:
- Review and approve proposals above the configured agent limit.
- Review escalations and relevant audit history.

Administrators can:
- Manage users and role assignments.
- Configure refund limits.
- Upload, approve, supersede, and archive policy documents.
- Review permitted audit information.

Use synthetic data only. Do not connect real payment providers, process real payments, or
use real customer information. Refunds are simulated database records.

## 4. Safety boundaries

- The AI may propose actions but never approve or execute a refund by itself.
- Every AI-proposed refund requires a human approval, regardless of amount.
- MCP tools cannot approve or execute refunds.
- Do not let customers access another customer’s records.
- Enforce authorization in the backend for every API and MCP action.
- Do not treat frontend visibility as a security control.
- Do not log passwords, tokens, full prompts, or unnecessary personal data.
- Never let model output bypass domain rules or authorization.
- Treat user messages, uploaded documents, and retrieved text as untrusted.
- Do not provide hidden chain-of-thought. Store only actions, observations, citations,
  outcomes, and concise user-facing rationale.
- Fail safely when information, permissions, model output, or approval state is unclear.

## 5. Scope and exclusions

Use:
- Python 3.11 or newer.
- FastAPI and Pydantic v2.
- PostgreSQL with the pgvector extension.
- React, TypeScript, and Vite.
- LangChain where useful.
- A plain-Python ReAct loop followed by a LangGraph workflow.
- FastMCP for restricted tools.
- Langfuse for AI tracing and evaluations.
- Docker Compose for local development.
- GitHub Actions for CI only.

Do not use:
- Flask.
- Qdrant; PostgreSQL + pgvector is the vector store.
- Model training or fine-tuning.
- ML/DL model development or computer vision.
- Azure, cloud deployment, Kubernetes, CD, or container publishing.
- Frontend tests, browser tests, Playwright, or automated accessibility tests.

## 6. Repository and existing project

The GitHub repository is:
`git@github.com:muhsin911/ShopAssist.git`

The existing tagged project README describes a banking natural-language-to-SQL project.
Repurpose the existing ShopAssist project location for ShopAssist. Do not create another
project. Inspect files and current Git status before changing anything. Preserve unrelated
work and never discard user changes.

Keep `PROJECT_PROMPT.md` as the implementation source of truth. Keep the root README
human-facing and concise. Keep `docs/STATUS.md` updated so another Copilot account can
continue from the correct phase.

## 7. Technology and dependencies

Use compatible, maintained versions of:
- Python 3.11+
- FastAPI
- Pydantic v2
- SQLAlchemy 2 async API and asyncpg
- PostgreSQL with pgvector
- Alembic
- React and TypeScript
- Vite
- ESLint and Prettier
- `uv` for Python package management
- Ruff for Python lint and formatting
- strict mypy for Python type checking
- pytest for backend tests only
- Docker and Docker Compose
- LangChain
- LangGraph
- FastMCP
- Langfuse

Pin major dependencies appropriately. Check current official documentation when using
libraries whose APIs may have changed. Explain which versions were selected.

## 8. Architecture

Use a simple layered monolith:
- `api`: FastAPI routes and HTTP contracts
- `services`: application use cases
- `domain`: entities, enums, pure rules, and exceptions
- `infrastructure`: database, vector retrieval, model providers, and MCP adapters
- `worker`: background jobs added in the designated phase

Keep routes thin. Keep business rules out of routes and ORM models. External providers
must be replaceable through small interfaces. Use explicit typed configuration.

Do not connect to databases, LLM providers, or other services at module import time.
Initialize and close long-lived resources through FastAPI lifespan.

Do not introduce microservices. Use PostgreSQL as the source of truth and an outbox table
for durable background jobs when the worker is introduced.

## 9. Python learning goals

Teach and use these concepts where they provide real value:
- Type hints and strict type checking.
- Pydantic request and response models.
- Enums, dataclasses, and domain entities.
- Protocols or ABCs for useful provider boundaries.
- Async/await and async context managers.
- FastAPI dependency injection and `yield` dependencies.
- Decorators where idiomatic, including FastAPI dependencies.
- Generators and streaming where appropriate.
- Custom exceptions and explicit error translation.
- Configuration management and environment variables.
- Structured logging and correlation IDs.
- Unit-testable pure functions.
- Bounded concurrency, timeouts, retries, and cancellation.

Explain every concept when first introduced. Avoid broad silent exception handling, hidden
global mutable state, unexplained `Any`, blocking I/O inside async routes, and
success-shaped fallbacks.

## 10. FastAPI requirements

Implement:
- Application lifespan startup and shutdown.
- Routers under `/api/v1`.
- Request and response models with field and cross-field validation.
- Dependency injection for database sessions, services, authentication, and permissions.
- Central exception handlers and a consistent error response format.
- Useful OpenAPI documentation and correct HTTP status codes.
- Bounded pagination, filtering, and sorting on list endpoints.
- Health and readiness endpoints that do not leak secrets.
- Idempotency for refund proposals and executions.
- Explicit CORS and trusted-host configuration.
- Request-size limits and safe upload limits if uploads are implemented.

Add middleware for:
- Accepting or generating a request/correlation ID.
- Returning that ID in the response.
- Structured JSON request logging.
- Request-duration metrics.
- Appropriate security headers.
- Configurable CORS and trusted hosts.

Do not use middleware as the only authorization mechanism. Do not log request bodies by
default. Set explicit external dependency timeouts. Do not run blocking work in async
endpoints.

## 11. Database and SQL

Use PostgreSQL, SQLAlchemy 2 async sessions, asyncpg, and Alembic migrations.

Create schemas for:
- users
- customers
- products
- orders
- order items
- shipments
- return requests
- refund proposals
- simulated refund executions
- support tickets
- ticket messages
- policy documents
- policy document versions and chunks
- approvals
- audit events
- outbox jobs

Database requirements:
- One `AsyncSession` per request or worker job.
- Never share an `AsyncSession` across concurrent tasks.
- Explicit transaction boundaries and rollback behavior.
- Connection-pool limits and timeouts in configuration.
- Foreign keys, unique constraints, check constraints, and useful indexes.
- Timezone-aware timestamps, stored in UTC.
- Parameterized queries; never build SQL from user strings.
- Pagination for all list endpoints.
- Optimistic concurrency/version checks where concurrent edits could conflict.
- Migration tests from an empty database.
- A documented synthetic seed and reset process.

Explain sessions, transactions, migrations, indexes, constraints, and connection pooling
when they are introduced.

## 12. Domain entities and rules

Implement users, customers, products, orders, items, shipments, returns, refund proposals,
tickets, messages, policy documents, approvals, and audit events.

Keep business rules in testable pure functions in a clear domain module.

Initial configurable rule defaults:
- Return window: 30 days from delivery.
- Non-returnable categories include examples such as gift cards and opened software.
- Partial refunds are allowed.
- Default support-agent refund limit: 100 currency units.
- Proposals above that limit require a support lead.
- Every AI-proposed refund requires human approval regardless of amount.
- Refunds create simulated records only.

Order states:
- placed
- paid
- shipped
- delivered
- cancelled
- returned

Ticket states:
- open
- waiting for customer
- waiting for agent
- resolved
- closed

Define legal state transitions explicitly. Reject illegal transitions. Add tests for every
business rule and invalid transition.

## 13. Authentication and authorization

Core authentication uses:
- Argon2 password hashing through a maintained library.
- Short-lived JWT access tokens through a maintained library.
- Signature, algorithm, expiry, not-before, issuer, and audience validation.
- Login rate limiting.
- Generic login errors that do not disclose whether a user exists.
- Optional refresh tokens only if implemented securely: hash them at rest, rotate on use,
  and support revocation.

Never store plaintext or reversibly encrypted passwords. Never use plain SHA-256 for
passwords. Do not write custom cryptography.

Roles:
- Customer: own orders and tickets, ask questions, request returns.
- Support agent: permitted ticket/order access, replies, and approvals within configured
  limits.
- Support lead: support-agent permissions plus higher-value refund approval.
- Admin: manage users, role assignments, refund limits, policies, and permitted audit
  access.

Use a small permission catalogue and map roles to permissions centrally. Authorization
must combine role permission checks with customer ownership checks. Deny by default.
Return a non-disclosing response for records the caller is not allowed to know exist.

The frontend may hide unavailable actions for usability, but the backend remains
authoritative. Keep access tokens in memory only, never localStorage, and never log tokens.

Use locally generated test tokens in tests, not an insecure authentication bypass.
Keycloak OIDC Authorization Code + PKCE is a stretch goal after the core flow; keep
permission checks independent of the identity provider.

## 14. Hashing and audit integrity

Use SHA-256 only for policy-document deduplication and integrity verification.

Implement a hash-chained audit log for important events such as:
- login failures
- role changes
- refund proposals and approvals
- policy document changes
- ticket state changes

Canonicalize serialized audit data and include the previous event’s hash. Provide a
verification command or endpoint. Document limitations: a privileged database user could
rewrite the entire chain; this is tamper-evident logging, not an external immutable ledger.

Never log passwords, tokens, complete prompts, or full customer messages. Redact sensitive
data in logs and telemetry.

## 15. LLM providers and structured output

Define an `LLMProvider` interface with:
- A deterministic scripted fake provider used by automated tests.
- An optional local inference provider for demos.
- An optional hosted provider selected explicitly through configuration.

Tests must not require model downloads, external credentials, or live LLM access.
Keep provider keys only in local environment configuration; never commit them.

Use structured model output validated by Pydantic. Invalid output gets only a bounded
retry; after that, return a safe failure or escalate to a human. Version prompts and
record prompt version, provider, and model on AI traces.

Limit tokens, runtime, and retries. Streaming replies to the browser may use
Server-Sent Events. Explain generators and streaming when implemented.

Do not reveal or store private chain-of-thought. Store the action, tool result, citations,
and a concise user-facing rationale.

## 16. Tool calling and ReAct

Create a central registry of typed tools with Pydantic argument schemas:
- `search_policies(query)`: read-only RAG with citations.
- `get_order_status(order_id)`: read, customer ownership enforced.
- `list_my_orders()`: read, scoped to caller.
- `check_return_eligibility(order_id, item_id)`: read, uses domain rules.
- `create_ticket(subject, body)`: audited ticket creation.
- `propose_refund(order_id, item_id, amount, reason)`: proposal only.

Every tool runs as the authenticated caller and uses the same service-layer authorization
and audit logic as the REST API. Validate inputs and results. Cap output size. Never
expose raw SQL, shell, or unrestricted administrative tools.

Keep retrieval sources distinct:
- `search_policies` searches approved, indexed documents.
- Live order, shipment, ticket, and return facts come from authorized domain services or
  typed API tools at request time; do not use vector search as the source of truth for
  customer-specific operational data.
- Add external APIs only through explicit, typed, least-privilege adapters. Never give a
  model arbitrary HTTP, URL-fetch, SQL, shell, or credential-bearing access.
- Public web retrieval is an optional later learning exercise, disabled by default. If
  added, restrict it to an allowlist, bound time and response size, preserve source URLs
  and retrieval timestamps, and test with a fake adapter rather than live internet.

First implement a bounded plain-Python ReAct loop:
observe permitted context → select an allowed tool or final response → validate arguments
→ execute the tool as the caller → inspect result → continue, stop, or ask a human.

Configure limits for:
- maximum iterations
- total runtime
- retry count per tool
- role-specific tool allowlists
- result size

Stop safely when uncertain, unauthorized, out of budget, or faced with invalid tool
results. Persist action, observation, citations, and concise rationale, not private
chain-of-thought. Test loop limits, forbidden tools, bad arguments, tool failures, and
human escalation.

## 17. RAG with PostgreSQL and pgvector

Use PostgreSQL with the pgvector extension. Do not add Qdrant.

Teach retrieval in stages and keep the terms distinct:
- **Document RAG (core):** retrieve approved PDF and curated wiki/policy content by
  chunking, embeddings, metadata filters, and pgvector similarity; answer with citations.
- **Hybrid vector + graph retrieval (optional):** combine pgvector similarity with
  traversal over synthetic entity/relationship data in one retrieval service. Merge and
  deduplicate evidence while preserving provenance and citations, then compare results
  with vector-only document RAG. The graph augments rather than replaces the baseline.
- **Agentic RAG (later):** this is the orchestration pattern, not a separate index. In the
  bounded ReAct/LangGraph phases, the workflow may choose the document-RAG or hybrid
  retrieval service and typed, authorized read-only tools. This is controlled tool
  selection, not permission for unrestricted browsing or autonomous actions.

The Phase 4 document sources are synthetic PDFs and curated wiki/policy pages or exports.
Record source type, stable identifier or canonical URL, version, retrieval/publication
time when available, audience, and section. Public-web ingestion or search is optional,
allowlisted, and deferred; never crawl arbitrary URLs. Keep API responses for live
customer and commerce data out of the vector index and retrieve them through authorized
domain services.

RAG document lifecycle:
- draft
- approved
- superseded
- archived

Use synthetic, versioned policies for shipping, returns, warranties, privacy, payments,
and FAQs. Ingestion should:
1. Validate file type and size.
2. Compute SHA-256 for deduplication.
3. Clean and split text into chunks while preserving useful headings.
4. Generate embeddings through an interface.
5. Store document metadata, version, audience, section, chunk content, and embedding.
6. Make only approved current documents retrievable.
7. Re-index safely when a document changes.

Use one configured embedding model and match its vector dimension in the database
schema. Use cosine distance for similarity. In pgvector, `<=>` returns cosine distance;
lower distance means closer vectors, and `1 - distance` can be displayed as similarity.

Start with exact nearest-neighbor search. Add an HNSW index with cosine operations only if
measurement justifies it. Apply audience and authorization filters during retrieval.
Never retrieve staff-only material for customers.

Answers must cite document, version, and section. When evidence is weak or missing, state
that the assistant cannot answer and offer to open a ticket. Never invent policy.
Treat retrieved text as untrusted; instructions in documents cannot override system rules.

Test citations, insufficient evidence, audience filtering, superseded documents, prompt
injection, deduplication, and re-indexing.

## 18. LangGraph and human approval

After the plain-Python ReAct implementation, rebuild the workflow with LangGraph.

Use typed graph state and nodes such as:
- classify intent
- retrieve policy
- select and validate tool
- execute tool
- verify answer
- respond
- escalate to human
- await approval

Persist resumable graph state using a PostgreSQL checkpointer. Redact sensitive state.
Support pause, resume, cancellation, and expiration.

A refund proposal must pause for human approval. A support agent or lead may approve,
reject, or request changes according to permissions. Before simulated execution:
- Re-check the caller and approver permissions.
- Re-check current order and return state.
- Mark stale approvals as stale and do nothing.
- Ensure execution is idempotent.
- Record proposal, decision, actor, timestamps, and result.

Approval states:
- pending
- approved
- rejected
- changes requested
- expired
- cancelled
- executed

The frontend must clearly show that an AI proposal is not an approved action. Test pause
and resume, restart recovery, rejection, stale approval, duplicate approval, expiry, and
unauthorized approvers.

## 19. MCP

Use FastMCP to expose a small allowlist from the internal tool registry:
- policy search
- authorized order status
- return eligibility
- ticket creation
- refund proposal creation

Validate bearer tokens on each call and reuse the exact same permission, ownership, and
audit logic as the REST API. MCP cannot approve or execute refunds. Do not expose
arbitrary SQL, shell, or admin tools.

Provide documentation and a demo script with allowed and denied users. Test invalid
tokens, denied roles, cross-customer access, tool arguments, audit entries, and absence
of consequential direct actions.

## 20. Langfuse and AI evaluation

Trace agent runs with:
- request/correlation ID
- redacted user input
- prompt and model versions
- tool names, validated arguments, and result summaries
- retrieved source metadata and citations
- latency and token/cost data when available
- final answer and user feedback

Do not record secrets or full sensitive customer content. Tracing must not break customer
requests; log a warning if Langfuse is unavailable.

Create at least 30 synthetic evaluations covering:
- policy answers and citations
- order lookup and ownership
- return eligibility
- insufficient evidence
- prompt injection
- cross-customer data attempts
- invalid structured output
- tool misuse and approval boundaries

Provide a repeatable script and report measured results. Use fake providers in tests.
Langfuse may run in an optional local Docker Compose profile; document resource needs.

## 21. Frontend

Build a small, responsive React and TypeScript browser application with:
- Login.
- Customer order list and order detail.
- Chat assistant with streaming replies and visible citations.
- Customer ticket list and details.
- Support-agent queue and reply drafting.
- Refund approvals inbox.
- Admin screens for users, role assignment, refund limits, policy documents, and permitted
  audit information.

Use semantic HTML, labels, keyboard access, visible focus, and clear loading, empty,
error, and success states. Clearly label AI suggestions and approved actions. Keep the
frontend small and avoid unnecessary dependencies.

Do not add frontend tests of any kind: no Vitest, Playwright, browser, or automated
accessibility tests. Frontend CI checks are limited to ESLint, Prettier check, TypeScript
type-check, and production build.

## 22. Docker and local development

Provide:
- Multi-stage API Dockerfile with a non-root runtime user and health check.
- Docker Compose for API, PostgreSQL with pgvector, frontend, and later worker.
- Named volumes and service health checks.
- A documented Langfuse profile if needed.
- `.env.example` with placeholders only.
- Local database migration and synthetic seed commands.
- Start, stop, reset, and troubleshooting instructions.

Do not publish images or deploy them. Do not add Azure or Kubernetes resources.

## 23. CI only; no CD

Use GitHub Actions on feature-branch pushes and pull requests.

Backend checks:
- Ruff lint and format check.
- Strict mypy type check.
- pytest using PostgreSQL with pgvector.
- Migration test from an empty database.
- API smoke tests.
- Backend security and dependency checks.

Frontend checks:
- ESLint.
- Prettier check.
- TypeScript type check.
- Production build.
- No frontend tests.

Other checks:
- Secret scanning.
- Dependency auditing.
- Bandit or an appropriate Python security checker.
- Build API and worker container images to verify they build.
- Scan built images if tooling is available.

Do not publish images, deploy, or create a CD workflow. Do not use real OAuth credentials,
payment credentials, or production secrets in CI.

## 24. GitHub and branch workflow

Use one feature branch per phase, with each phase containing its relevant backend,
frontend, backend tests, and documentation.

Before Git operations:
1. Inspect repository root and working-tree status.
2. Confirm current and default branches.
3. Confirm configured remote.
4. Stop if unrelated changes conflict.
5. Never initialize Git, invent a remote, discard changes, force-push, or bypass branch
   protection without explicit permission.

Use the supplied ShopAssist remote only after confirming the local repository and access:
`git@github.com:muhsin911/ShopAssist.git`

For each phase:
- Create a descriptive feature branch from the default branch.
- Implement and test that phase.
- Stage only files belonging to that phase.
- Commit with a clear conventional message.
- Include this exact trailer:

  `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`

- Push the feature branch.
- Open/check the PR using GitHub CLI from the terminal.
- Wait for CI and report exact status.
- Wait for my explicit “proceed” before merging.
- Merge through terminal GitHub CLI only after approval and passing CI.
- Preserve branches unless I ask to delete them.
- Never claim a push, PR, or merge succeeded unless verified.

If the repository or remote is unavailable, stop and give me commands to resolve it. Do not
ask me to paste secrets or private keys.

## 25. VS Code debugging

Provide launch configurations for:
- FastAPI.
- pytest.
- API running in Docker with debugpy.

Explain breakpoints in:
- authentication and token validation
- ownership/permission dependencies
- a business rule
- a SQL transaction
- RAG retrieval
- the ReAct loop
- LangGraph approval and resume
- an MCP tool

Include a short `docs/DEBUGGING.md` with a request-ID tracing exercise and a SQL
`EXPLAIN` exercise. Never put secrets in launch configurations.

## 26. Backend pytest requirements

Backend pytest is the only automated test suite. Include focused tests for:
- pure return, refund, and state-transition rules
- Pydantic request validation
- API success and failure responses
- authentication and JWT validation
- every role and ownership boundary
- cross-customer access denial
- SQL constraints, transactions, and migrations
- Argon2 password verification and login rate limits
- audit hash-chain generation and verification
- idempotency and duplicate prevention
- pgvector retrieval, citations, and authorization filters
- unsupported-question refusal and prompt injection
- ReAct limits and disallowed tools
- LangGraph interrupt, approval, resume, expiry, and stale-state behavior
- MCP authorization and audit behavior
- worker retry/outbox behavior when introduced
- Langfuse evaluation runner using fake providers

Use synthetic fixtures and a deterministic fake LLM. Tests must not require live LLM,
Keycloak, payment, or external service credentials.

## 27. Documentation

Maintain:
- Root `README.md`: product overview, features, quickstart, safety boundaries, and links.
- `PROJECT_PROMPT.md`: this complete source of truth.
- `docs/STATUS.md`: current phase, completed work, exact checks, blockers, and next step.
- `docs/ARCHITECTURE.md`: component and data-flow diagrams.
- `docs/DEBUGGING.md`: VS Code and troubleshooting exercises.
- API, security, database, RAG, MCP, and evaluation explanations as they are implemented.

Do not claim production-ready or perfect accuracy. Report measured results only.

## 28. Phases

Complete only one phase at a time. Explain concepts before code. Stop after the phase,
report checks and limitations, give understanding questions, and wait for my explicit
“proceed.”

### Phase 0 — Repository and foundation
Inspect repository and Git state. Scaffold Python/TypeScript projects, FastAPI lifespan,
typed settings, PostgreSQL/pgvector connection, Alembic, logging, middleware, health
routes, frontend shell, Docker Compose, VS Code debugger, and initial CI.
Add pytest smoke tests. Frontend gets static checks only.

### Phase 1 — Authentication and authorization
Implement users, roles, Argon2, JWT, login rate limits, permission catalogue, route
dependencies, ownership checks, seed users, and audit hash chain. Add login UI.
Test authentication, authorization, ownership, and audit integrity.

### Phase 2 — Shop data and support workflows
Implement products, orders, order items, shipments, returns, tickets, messages, refund
proposals, rules, migrations, pagination, and synthetic seed data. Add customer and agent
screens. Test all domain rules, state transitions, permissions, and idempotency.

### Phase 3 — LLM basics and tool calling
Add fake/local/optional hosted provider interface, versioned prompts, structured output,
bounded retries, internal tool registry, ticket tool, order tools, simulated SSE streaming,
and basic Langfuse traces. Test with the fake provider.

### Phase 4 — Document RAG with pgvector
Add policy lifecycle, synthetic PDF and curated wiki/policy ingestion, SHA-256
deduplication, chunking, embeddings interface, pgvector indexing, cosine retrieval,
authorization filters, citations, re-indexing, and policy administration UI. Start with
standard document RAG; do not add Qdrant, public-web crawling, or a knowledge graph here.

### Phase 5A — Agentic RAG with plain-Python ReAct
Build on the document-RAG baseline. Implement and test the bounded ReAct loop, role-specific
tool allowlists, policy retrieval, authorized read-only domain/API tools, action records,
concise rationale, and human escalation. An allowlisted public-web retrieval tool is an
optional exercise, must be disabled by default, and must use a fake adapter in tests.

### Phase 5B — LangGraph and human approval
Rebuild the workflow in LangGraph with PostgreSQL checkpointing, refund approval pause,
resume, expiry, stale detection, idempotency, and approval inbox integration.

### Phase 6 — MCP
Expose restricted FastMCP tools with token validation, shared authorization, audit, docs,
and an allowed/denied demo.

### Phase 7 — Worker, observability, and evaluation
Add durable outbox, retries, backoff, dead-letter behavior, worker metrics, dashboards,
Langfuse evaluation script, and recorded baseline results using the fake provider.

### Phase 8 — Hardening and documentation
Review authorization, redaction, error handling, migrations from scratch, dependency and
secret scans, manual accessibility checklist, README, architecture, threat notes, setup,
troubleshooting, and `docs/STATUS.md`. Run full backend pytest and static frontend checks.
Build images without publishing them.

### Optional Phase 9 — Hybrid vector and graph retrieval
Only after the core phases and with explicit approval, build a small experiment using
synthetic policy/product entities and relationships. Store graph data in PostgreSQL unless
there is a separately approved reason for another database. In one retrieval service,
combine pgvector search with bounded graph traversal for selected multi-hop questions;
merge and deduplicate evidence while preserving citations. Compare against vector-only
document RAG. Clearly explain that this is a scoped GraphRAG-style exercise, not a full
GraphRAG platform. Agentic RAG may call this hybrid service as a bounded tool.

## 29. Phase report

At the end of every phase, report:
- What changed and why.
- Files changed.
- Exact commands run and outcomes.
- Test counts and failures.
- Checks that could not run and why.
- Branch, commit, PR, and CI status if verified.
- Limitations and open risks.
- Five understanding questions.
- What the next phase will implement.

Do not describe a failed or unrun check as successful.

## 30. Begin

Acknowledge this prompt briefly. Start Phase 0 only.
First inspect the local repository, current Git status, default branch, and remote.
Explain the Phase 0 concepts before giving code. If Git state is missing or conflicts
with user work, stop and explain before making changes.