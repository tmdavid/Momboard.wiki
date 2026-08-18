# Local LLM Setup

MomBoard can run all LLM stages through a local [Ollama](https://ollama.com/) service. The supported default is the pinned `qwen3:8b` model. No OpenAI API key is required when `LLM_BACKEND=local`.

The first model pull is several gigabytes and uses substantial disk, memory, network, and compute. Confirm that the machine has enough resources before starting it.

## Docker Compose quick start

Configure `.env` first:

```dotenv
LLM_BACKEND=local
LLM_BASE_URL=http://ollama:11434
LLM_LOCAL_MODEL=qwen3:8b
LLM_LOCAL_TIMEOUT=300
LLM_MAX_CONTEXT=8192
```

Then start the profile:

```bash
if command -v docker-compose >/dev/null 2>&1; then
  COMPOSE='docker-compose'
else
  COMPOSE='docker compose'
fi

$COMPOSE --profile local-llm config -q
$COMPOSE --profile local-llm up -d
$COMPOSE logs -f ollama-bootstrap
$COMPOSE ps -a
curl -fsS http://127.0.0.1:11434/api/tags
```

`ollama-bootstrap` is a one-shot container. Exit code 0 after pulling `qwen3:8b` is success, not a crashed service. Model files remain in the named `ollama_data` volume when the stack is stopped normally.

If the Docker plugin reports `unknown flag: --profile`, use the standalone `docker-compose` command when available.

## Source app with host Ollama

When FastAPI runs directly on the host and Ollama listens on the host, use:

```dotenv
LLM_BACKEND=local
LLM_BASE_URL=http://127.0.0.1:11434
LLM_LOCAL_MODEL=qwen3:8b
LLM_LOCAL_TIMEOUT=300
LLM_MAX_CONTEXT=8192
```

The URL differs intentionally:

- Host process → `http://127.0.0.1:11434`
- Compose app container → `http://ollama:11434`

`127.0.0.1` inside the app container points back to that container, and the Compose DNS name `ollama` is not resolvable from a normal host process.

## Implemented model behavior

The local backend uses one `LLM_LOCAL_MODEL` for normalization fallback, tagging, analysis, synthesis, hypothesis linking, briefs, chat, and other model-backed stages. `LLM_MODEL_NORMALIZER`, `LLM_MODEL_TAGGER`, `LLM_MODEL_ANALYST`, and `LLM_MODEL_SYNTHESIZER` are OpenAI-only settings.

Older wiki instructions described per-agent local models, hybrid backends, and an OpenAI-compatible `/v1` endpoint. Those modes are not implemented. The current client uses Ollama’s native API.

For structured output, the client:

1. Derives JSON Schema from the expected Pydantic model.
2. Sends the schema through Ollama’s native `format` field.
3. Validates the returned object.
4. Makes one repair attempt after a schema-validation failure.
5. Raises an explicit schema error if repair also fails.

## Changing the model

Pull the model explicitly, then set the exact returned tag:

```bash
$COMPOSE exec ollama ollama pull llama3.1:8b
```

```dotenv
LLM_LOCAL_MODEL=llama3.1:8b
```

The Compose bootstrap always pulls `qwen3:8b`; changing `.env` alone does not download another model. Validate alternative models against non-sensitive fixtures before trusting their structured-output quality.

## Verification

```bash
curl -fsS http://127.0.0.1:11434/api/tags | grep -q 'qwen3:8b'
$COMPOSE ps -a
curl -fsS http://127.0.0.1:8000/healthz
curl -fsS http://127.0.0.1:8000/openapi.json >/dev/null
test "$(curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1:8000/api/me)" = 401
```

For an inference smoke test, sign in and ingest a short synthetic fixture. Do not use real customer data merely to test model connectivity.

## Troubleshooting

```bash
$COMPOSE ps -a
$COMPOSE logs --tail=200 ollama ollama-bootstrap app
curl -fsS http://127.0.0.1:11434/api/tags
```

- **Model not found:** `LLM_LOCAL_MODEL` must exactly match an installed tag.
- **Host connection refused:** use the host URL and confirm port 11434 is published.
- **Container connection refused:** use `http://ollama:11434` and start the `local-llm` profile.
- **Very slow or out of memory:** stop the model and choose a smaller approved model or provide more resources.
- **Schema failures:** inspect sanitized logs and test the model’s schema compliance; do not silently accept malformed output.

See the repository’s [`local-llm.md`](https://github.com/tmdavid/Momboard/blob/main/local-llm.md) for the canonical detailed guide.
