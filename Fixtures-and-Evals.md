# Fixtures and Evals

The repository contains eight synthetic, anonymized interview transcripts under `fixtures/`. They are safe starting points for demos, parser checks, prompt iteration, and manual comparison of model output without using customer data.

## The two interview threads

**Marta — enforcement specialist (four files).** A heavy platform user dealing with seller networks, alias tracking, test-buy dossiers, and agency spend. The thread spans several calls and includes both WebVTT and a messy paste intended to exercise normalization fallback.

- `enforcement_heavy_user.vtt`
- `enforcement_f1_queue_sitin.vtt`
- `enforcement_f2_september_checkin.txt`
- `enforcement_f3_phone_debrief_paste.txt`

**Priya — brand-protection leader (four files).** A reporting-focused buyer whose budget depends on executive updates assembled from CSV exports. The thread follows reporting workarounds, a memo, KPI adoption, and a renewal outcome.

- `reporting_options.txt`
- `reporting_f1_onepager_sitin.txt`
- `reporting_f2_memo_debrief.txt`
- `reporting_f3_renewal_outcome.vtt`

## What the fixtures exercise

The transcripts deliberately include:

- pains and workarounds grounded in past behavior;
- budget and buying-process statements;
- commitments and follow-ups that evolve across calls;
- compliments and hypothetical feature requests that should not be mistaken for strong evidence;
- interviewer pitching or leading-question mistakes for the critique;
- recurring beliefs and changed statements for synthesis, hypotheses, and drift;
- multiple transcript formats and imperfect speaker attribution.

## Use in the application

Import one fixture for a first-run smoke test, then import several from the same thread to exercise Explore, contact timelines, drift, hypotheses, and pre-call briefs. Review suggestions before treating them as evidence; fixture content does not make every model output correct.

## Automated validation

The test suite uses deterministic fake LLM responses and JSON fixtures under `tests/fixtures/llm/`. Tests must never call a live LLM.

```bash
.venv/bin/python -m pytest -q
.venv/bin/ruff check app tests alembic scripts
.venv/bin/mypy app
npm run openapi:check --prefix web
npm test --prefix web -- --run
npm run typecheck --prefix web
npm run build --prefix web
```

There is currently no supported `python -m app.eval --live` command. T33 remains a planned model-evaluation harness; do not rely on the command shown in older wiki revisions. Until that harness exists, compare alternative live models manually on synthetic fixtures and keep those runs separate from the deterministic test suite.
