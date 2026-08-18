# Getting Started

## Requirements

- Python 3.11+
- Node.js 20+ and npm
- SQLite for local/single-process use
- Optional: Docker Compose, PostgreSQL, OpenAI credentials, or Ollama

## Install from source

```bash
git clone https://github.com/tmdavid/Momboard.git
cd Momboard

python3.11 -m venv .venv
.venv/bin/python -m pip install -e '.[dev]'

# Preserve an existing configuration if there is one.
test -f .env || cp .env.example .env
mkdir -p data

.venv/bin/alembic upgrade head
.venv/bin/python -m app.seed
.venv/bin/python -m app.users create \
  --email admin@example.com \
  --name 'Admin' \
  --role admin

npm ci --prefix web
npm run build --prefix web

.venv/bin/uvicorn app.main:create_app --factory \
  --host 127.0.0.1 --port 8000 --workers 1
```

The user command prompts for a password without echoing it. Avoid putting passwords directly on a shared shell command line.

Open:

- Application: http://127.0.0.1:8000
- API documentation: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/healthz

For frontend hot reload, run `npm run dev --prefix web` in a second terminal. The production build is served by FastAPI from `web/dist`.

## Choose an LLM mode

The default `.env.example` selects the OpenAI backend but leaves `OPENAI_API_KEY` empty. That no-key mode is useful for UI and integration checks: deterministic normalization still works, AI tagging returns no suggestions, and analysis/synthesis use explicit placeholder results.

For real OpenAI processing:

```dotenv
LLM_BACKEND=openai
OPENAI_API_KEY=...
```

For local Ollama, follow [[Local LLM Setup]]. Do not place secrets in the wiki, source control, screenshots, or logs.

## First workflow

1. Sign in and open **Library**.
2. Add a conversation directly or submit it through the **Inbox** tab.
3. Try `fixtures/enforcement_heavy_user.vtt` or another synthetic fixture from [[Fixtures and Evals]].
4. Watch normalization, tagging, and analysis complete.
5. Review suggested evidence: `j`/`k` moves, `a` accepts, and `x` rejects.
6. Add notes, inspect the critique, then use **Explore** after importing several conversations.
7. Create hypotheses and decisions only from evidence you have reviewed.

## Docker Compose alternative

The repository mounts `./data` at `/data`, but the current `docker-compose.yml` still sets the three-slash URL `sqlite+aiosqlite:///data/momboard.db`, which SQLAlchemy treats as relative. Before relying on Compose persistence, correct that environment value to the absolute four-slash form `sqlite+aiosqlite:////data/momboard.db` and verify the rendered configuration. The standalone Docker image already uses the absolute form.

```bash
test -f .env || cp .env.example .env
mkdir -p data
# After correcting the Compose DATABASE_URL to four slashes:
docker compose config -q
docker compose config | grep -F 'sqlite+aiosqlite:////data/momboard.db'
docker compose up -d --build

docker compose exec app python -m app.seed
docker compose exec app python -m app.users create \
  --email admin@example.com \
  --name 'Admin' \
  --role admin
```

Keep `PORT=8000` for Compose. Migrations run in the container entrypoint; taxonomy seed and admin creation do not. Do not run source and Compose processes against the same SQLite file simultaneously.

## Configuration and production

Important settings include `DATABASE_URL`, `SESSION_SECRET`, `LLM_BACKEND`, provider/model settings, and worker retry settings. See `.env.example` for the full list, [[Deployment and Privacy]] for operational constraints, and the repository’s [`agent-deployment.md`](https://github.com/tmdavid/Momboard/blob/main/agent-deployment.md) for the canonical deployment sequence.
