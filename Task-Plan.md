# Task Plan

Development is organized as red/green TDD tasks under [`tasks/`](https://github.com/tmdavid/Momboard/tree/main/tasks). Task files record design intent and acceptance criteria; the current code, migrations, tests, and user documentation determine what is actually shipped.

## Implemented

| Area | Tasks | Shipped behavior |
|---|---|---|
| Core foundation | T01–T04 | app factory, async database, Alembic, dual-dialect CI, schema, taxonomy, session auth, user CLI |
| Ingestion and jobs | T05–T08 | conversation CRUD, deterministic normalization, database worker, retries, SSE progress |
| LLM and review | T09–T13 | structured clients/prompts, tagger, quote validation, chunking, analyst, review/reprocess |
| Web application | T14–T18 | generated API types, Library, conversation review, notes, keyboard workflows |
| Explore and operations | T19–T23 | evidence filters, synthesis, Insights, Docker/Fly deployment, rotating backups |
| External ingestion/interfaces | T24–T25, T34–T36 | Drive/Meet polling, seven-tool MCP server, staging inbox, Whisper audio upload, Vexa bot integration |
| Advisor workflows | T27–T32 | hypotheses, contact memory and drift, weekly digest, Ollama local backend |
| v0.2 product features | T38–T44 | pre-call briefs, simulator, evidence-backed decisions, staleness, corpus chat, segment lenses, quote cards |

The completed v0.2 work also includes the integrated navigation, accessibility, failure-state, citation-validation, and security hardening needed to connect those task-sized features into one application.

## Planned or not implemented

| Task | State | Notes |
|---|---|---|
| T26 prototype-idea generator | Planned | No current API or UI implementation. |
| T33 live model evaluation harness | Planned | Synthetic fixtures exist, but there is no supported `app.eval` CLI. |
| T37 Zoom integration | Reserved/not implemented | Vexa and Drive ingestion are available instead. |

Future ideas such as broader collaboration or a managed hosted service are roadmap candidates, not committed deliverables.

## Contribution rules

- Start with a failing test and keep live LLM calls out of tests.
- Add schema changes through a new Alembic migration; never edit a merged migration.
- Keep SQLAlchemy models portable between SQLite and PostgreSQL.
- Validate model output and evidence identifiers in code.
- Regenerate/check frontend OpenAPI types after API schema changes.
- Preserve `.env`, databases, volumes, and backups during development and deployment.

See [`AGENTS.md`](https://github.com/tmdavid/Momboard/blob/main/AGENTS.md) and [`tasks/README.md`](https://github.com/tmdavid/Momboard/blob/main/tasks/README.md) for repository conventions.
