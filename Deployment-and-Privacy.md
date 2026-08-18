# Deployment and Privacy

MomBoard stores interview transcripts and derived customer evidence, so deployment choices are data-handling choices. This page summarizes the implemented boundaries; the repository’s [`agent-deployment.md`](https://github.com/tmdavid/Momboard/blob/main/agent-deployment.md) and [`DEPLOY.md`](https://github.com/tmdavid/Momboard/blob/main/DEPLOY.md) are the operational source of truth.

## Supported runtime modes

| Mode | Intended use | Important constraint |
|---|---|---|
| Source | Local development and fastest edit loop | One Uvicorn worker with SQLite |
| Docker Compose | Reproducible self-hosting; optional Ollama profile | Keep `PORT=8000`; verify/correct the SQLite URL to absolute `/data` as described below |
| Fly.io | Single-node internet-accessible deployment | One machine while using SQLite; standard config does not provision Ollama |
| PostgreSQL | Higher concurrency and future horizontal scale | Install the pinned `postgres` extra in the image, migrate, and validate before switching |

Never run source and Compose instances against the same SQLite file. Do not scale SQLite to multiple application processes or machines.

## Where data goes

- **Database:** source mode defaults to the repository-relative `data/momboard.db`. The standalone image correctly uses the absolute `/data/momboard.db` on its persistent mount. The current `docker-compose.yml` still overrides this with `sqlite+aiosqlite:///data/momboard.db` (three slashes), which is relative; correct it to `sqlite+aiosqlite:////data/momboard.db` before relying on Compose persistence.
- **OpenAI backend:** model prompts and transcript evidence needed by each stage are sent to the configured `OPENAI_BASE_URL`. Review the provider’s retention, regional-processing, and contractual settings before sending customer data.
- **Local Ollama backend:** model requests go to the operator-configured `LLM_BASE_URL`. With a host or Compose Ollama deployment, inference can remain on infrastructure you control; secure the Ollama network endpoint and host.
- **No-key fallback:** deterministic normalization and explicit placeholder behavior run without a real model call when OpenAI is selected but no key is configured.
- **Optional integrations:** Google Drive, Vexa, Slack, and other external systems exchange data only when configured. Their credentials and provider policies remain the operator’s responsibility.
- **Simulator:** simulated conversations are excluded from corpus search, synthesis, personas, hypothesis linking, lenses, and other real-evidence workflows.

## Secrets and authentication

- Keep `.env`, service-account files, API keys, database URLs with credentials, and admin passwords out of Git and documentation.
- Use a unique random `SESSION_SECRET` in every non-development deployment.
- The web/API uses signed sessions. All `/api/*` routes require authentication; admin routes also require the admin role.
- The supported MCP entry point is stdio and trusts the local process. An authenticated HTTP helper exists in the codebase but is not mounted by the default application factory.
- Settings surfaces report whether credentials are configured without revealing key characters.

## Migrations and startup

Run migrations before taxonomy seed or user creation. The production/container entrypoint applies Alembic migrations automatically, but it does not seed the taxonomy or create an admin account.

A deployment should not be considered verified until health, OpenAPI, SPA serving, unauthenticated API rejection, migrations, tests, and frontend build checks pass.

## Backups and recovery

The production process creates online SQLite backups under `/data/backups` and retains 14 days. Those backups share the application volume:

- They help with application-level mistakes and some rollback scenarios.
- They do not protect against volume or account loss.
- Production requires a regularly downloaded, integrity-checked copy in approved off-site storage.

Never overwrite a live SQLite file during restore. Stop the only application process, verify the candidate and pre-restore backups, follow the runbook, and obtain explicit approval for production restores, rollbacks, secret changes, scaling, or volume deletion.

## Safe defaults

- Use synthetic fixtures for connectivity and inference smoke tests.
- Review AI suggestions before accepting them as evidence.
- Keep provider logs sanitized and never print secrets.
- Prefer a local backend when policy requires model traffic to stay on controlled infrastructure, but still secure the database, host, backups, and Ollama endpoint.
