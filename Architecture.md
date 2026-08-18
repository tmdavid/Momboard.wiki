# Architecture

MomBoard is a Python 3.11/FastAPI application with a React 18 SPA, SQLAlchemy 2 async persistence, Alembic migrations, and an in-process database-backed worker. The repository’s `app/`, `web/`, migrations, and tests are the source of truth.

## Runtime shape

```text
Browser / MCP client
        │
        ▼
FastAPI ── session auth ── REST/OpenAPI routes
   │  └── serves the built React SPA
   │
   ├── services ── SQLAlchemy ── SQLite or PostgreSQL
   │
   └── jobs table ── one asyncio worker
          ├── ingest: normalize → tag → analyze
          ├── hypothesis linking and contact drift checks
          ├── synthesis, lenses, briefs, and simulator jobs
          └── recurring Drive polling and weekly digest work
```

There is no Redis or Celery. FastAPI, the worker, and the production backup scheduler share one process. SQLite deployments must therefore stay at one Uvicorn worker and one application machine.

## Conversation pipeline

1. **Capture:** direct paste/upload or a staging inbox item. Inbox sources include manual input, Google Drive, MCP, audio transcription, and Vexa imports. `source_ref` deduplicates external items.
2. **Normalize:** deterministic parsers handle WebVTT and speaker-prefixed text. Messy input can use the selected LLM backend as a fallback.
3. **Tag:** the tagger proposes verbatim evidence quotes. Code validates tag keys, evidence IDs, and exact/fuzzy quote matches before persistence.
4. **Analyze:** the analyst creates a summary and an interview-quality critique, then the conversation becomes ready.
5. **Link:** eligible real conversations can propose links to open hypotheses and check known contacts for statement drift. Simulator conversations are excluded from corpus features.
6. **Review:** AI highlights remain `suggested` until a person accepts or rejects them. Reprocessing replaces only AI suggestions and preserves human decisions.

Synthesis, segment lenses, pre-call briefs, quote cards, and corpus chat operate on filtered evidence. Citation IDs and lens-side attribution are validated in application code rather than trusted blindly from model output.

## Main product surfaces

- **Library / Inbox:** conversations, capture, filters, pending imports, and parse errors.
- **Conversation:** transcript, suggested and accepted highlights, notes, critique, and export actions.
- **Explore / Insights:** evidence search, synthesis, corpus chat, segment comparison, and aggregate interview signals.
- **Hypotheses / Decisions:** human-controlled belief status, evidence links, freshness, and evidence receipts.
- **Contacts / Companies:** timelines, drift, and cached pre-call briefs.
- **Practice:** an interview simulator stored separately from real corpus behavior.
- **Settings / Meetings / Digest:** provider status, taxonomy, Drive/Vexa sources, and Slack digest delivery.

## LLM boundary

All model calls live in `app/llm/` behind a common client interface:

- `LLM_BACKEND=openai` uses the OpenAI Responses API with strict structured outputs.
- `LLM_BACKEND=local` uses Ollama’s native `/api/chat` behavior and JSON-schema `format` field.
- With OpenAI selected but no key, a deterministic fake/fallback client keeps development flows explicit and non-networked.

Every structured model response has a Pydantic schema. Tests use fake clients and fixtures; tests never call a live model.

## Data and portability

- Models use portable SQLAlchemy types, integer primary keys, and PostgreSQL JSONB variants.
- Schema changes are Alembic-only; SQLite ALTER operations use batch mode where needed.
- CI exercises SQLite and PostgreSQL behavior.
- The application schema supports PostgreSQL, but the default production image installs SQLite dependencies only. A PostgreSQL deployment must add the pinned `postgres` extra, rebuild, migrate, and validate before changing `DATABASE_URL`.
- The frontend API contract is generated from FastAPI OpenAPI and checked in tests/builds.

## Authentication and integrations

All `/api/*` routes require a signed session; admin routes additionally require the admin role. The supported MCP entry point is local stdio via `python -m app.mcp_server`, which trusts the invoking local process. An authenticated HTTP transport helper exists in `app.mcp_server`, but `create_app` does not mount it by default, so a standard deployment should not advertise `/mcp` without an explicit integration change.

Google Drive, Slack, Vexa, OpenAI, and Ollama are disabled or inert until their related configuration is provided. See [[Deployment and Privacy]] before enabling external services.
