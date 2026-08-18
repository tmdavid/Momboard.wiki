# MomBoard Wiki

MomBoard is a self-hosted, Mom Test–based customer conversation repository. It turns transcripts into evidence-backed signals, keeps human review in the loop, and helps teams revisit hypotheses and decisions as new customer evidence arrives.

**Website:** https://callcompass.xyz · **Repository:** https://github.com/tmdavid/Momboard

## Where to start

| You want to… | Read |
|---|---|
| Install and try MomBoard | [[Getting Started]] |
| Understand the runtime and data flow | [[Architecture]] |
| Learn the evidence tags | [[Mom Test Taxonomy]] |
| Run inference through local Ollama | [[Local LLM Setup]] |
| Understand data handling and production constraints | [[Deployment and Privacy]] |
| Use the sample interview corpus | [[Fixtures and Evals]] |
| See shipped and remaining tasks | [[Task Plan]] and [[Roadmap]] |

## Current status — v0.2 “From archive to advisor”

As of August 2026, v0.2 is implemented. The application includes:

- **Capture:** pasted transcripts, `Name: text`, WebVTT, audio upload with Whisper transcription, a staging inbox, Google Drive/Meet polling, and configurable Vexa meeting bots.
- **Evidence workflow:** normalize → tag → analyze processing, 12 Mom Test signal types, verbatim-quote validation, keyboard-first accept/reject review, manual highlights, notes, and reprocessing that preserves human decisions.
- **Memory and guidance:** contacts and companies, statement drift, pre-call briefs, hypotheses with evidence links and freshness bands, cross-conversation exploration and synthesis, segment lenses, evidence-cited corpus chat, decisions with evidence receipts, weekly digests, and quote-card export.
- **Interfaces:** authenticated React application, REST/OpenAPI API, and an MCP server with seven tools. The interview simulator is isolated from the real evidence corpus.
- **Operations:** SQLite or PostgreSQL-compatible schema, Alembic migrations, Docker/Fly configuration, rotating SQLite backups, OpenAI Responses API support, and local Ollama inference.

MomBoard deliberately separates AI suggestions from accepted evidence: generated highlights begin as suggestions, citations are validated in code, and decisions or hypothesis outcomes remain human-controlled.

## Important operating constraints

- Keep one application process or machine when using SQLite.
- Do not commit `.env`, API keys, session secrets, transcripts, databases, or backups.
- The local backend uses Ollama’s native API and one `LLM_LOCAL_MODEL` for all LLM stages; it is not the older per-agent hybrid configuration.
- Backups stored beside SQLite on `/data` do not protect against loss of that volume. Production needs a verified off-site copy.

## Credits

Inspired by the note-taking system in *The Mom Test* by Rob Fitzpatrick. MomBoard is not affiliated with the book or its author.
