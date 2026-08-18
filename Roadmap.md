# Roadmap

## v0.1 — Core archive and review (shipped)

- Transcript ingestion for paste, speaker-prefixed text, and WebVTT
- Normalize → tag → analyze worker pipeline
- Human review of AI suggestions and manual evidence highlights
- Notes, Library, conversation review, Explore, synthesis, and Insights
- Session authentication and admin-managed taxonomy
- SQLite/PostgreSQL-compatible schema and Alembic migrations
- Docker/Fly deployment and rotating SQLite backups

## v0.2 — From archive to advisor (shipped August 2026)

- Staging inbox with source deduplication and retained parse errors
- Google Drive/Meet polling, audio transcription, and Vexa meeting-bot ingestion
- Hypotheses with proposed/confirmed evidence links and freshness bands
- Contact/company memory, statement drift, and pre-call briefs
- Weekly digest with optional Slack delivery
- SQL-first, citation-validated corpus chat
- MCP server with seven tools over local stdio; an authenticated HTTP helper exists but is not mounted by default
- Quote-card PNG/SVG export with anonymization options
- Interview simulator isolated from the evidence corpus
- Decisions with evidence receipts, lifecycle, and integrity warnings
- Segment lenses for evidence-backed comparison of two filtered groups
- Local Ollama backend using structured `qwen3:8b` output
- Navigation, accessibility, retry/failure-state, and data-handling hardening across the SPA

## Candidates beyond v0.2

These are ideas or task specs, not shipped commitments:

- T26 evidence-to-prototype idea generation
- T33 a repeatable live-model evaluation harness over labeled fixtures
- T37 direct Zoom ingestion
- Deeper multi-user collaboration and review ownership
- Additional ingestion and delivery integrations
- A managed hosting option

Operational maturity is also ongoing: production PostgreSQL packaging must be completed before horizontal scaling, and production backup procedures should include verified off-site copies.

See [[Task Plan]] for task-level status. Roadmap entries intentionally have no promised dates until they are scheduled and accepted.
