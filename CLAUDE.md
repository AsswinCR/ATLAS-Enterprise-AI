# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Atlas Enterprise AI: a teaching/reference enterprise RAG assistant. FastAPI + LangGraph backend, Amazon Bedrock (Titan Text Embeddings V2 for 1024-dim vectors, Nova Lite for chat), Pinecone vector search, Render PostgreSQL, S3 for raw uploads, optional GlassFlow Rius tracing. The UI is a single Jinja template ([app/templates/index.html](app/templates/index.html)) plus vanilla JS/CSS in [app/static/](app/static/). It is intentionally not production-secure (no real auth).

## Commands

All commands run from the repo root (imports are `app.*` / `worker.*`; running from elsewhere gives `No module named app`).

```bash
python -m pip install -r requirements.txt
python scripts/init_db.py                                   # apply infra/schema.sql (idempotent, CREATE ... IF NOT EXISTS)
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000   # UI at /, OpenAPI at /api/docs
python -m compileall -q app worker scripts                  # the only check CI runs
python test/bedrock_test.py                                 # live smoke test of Bedrock embed + chat models
docker build -t atlas-enterprise-ai:local . && docker run --rm --env-file .env -p 8000:8000 atlas-enterprise-ai:local
```

There is no test suite, linter, or formatter configured. `test.py` and `test/bedrock_test.py` are ad-hoc scripts that hit real services, not pytest tests. Nearly everything needs a populated `.env` (see [.env.example](.env.example); [app/config.py](app/config.py) is the source of truth for setting names and defaults).

## Architecture

**Request flow for `/api/chat`** ([app/main.py](app/main.py)):
1. `classify_input` (regex prompt-injection/secret-request check) → 400 + audit row if blocked.
2. HITL short-circuit: if `HITL_ENABLED` and the question contains `delete`/`export`/`send to`/`update policy`, an `approvals` row is inserted and the request returns `status: pending_approval`. Approval decisions are only recorded; nothing is ever executed.
3. Load the last `MEMORY_TURNS*2` messages from `chat_messages` ([app/memory.py](app/memory.py)), run the LangGraph pipeline, save the turn.
4. Output-guardrail blocks are detected in `main.py` by comparing the answer to the exact string returned by `check_output` in [app/guardrails.py](app/guardrails.py). Change both together.

**LangGraph pipeline** ([app/graph.py](app/graph.py)): `guard → retrieve → (generate → validate | no_evidence) → END`. `retrieve` prepends the previous user question to the query so short follow-ups work, then drops hits below `min_relevance`. `app/rag.py` is just a re-export of `graph.chat`. Bedrock calls (`embed`, `answer`, including the system prompt) live in [app/aws.py](app/aws.py).

**Ingestion** ([worker/ingest.py](worker/ingest.py)): despite the `worker/` name there is no background worker. The browser gets a presigned S3 PUT URL from `/api/documents/uploads` (row created with status `pending`), uploads directly to S3, then calls `/api/documents/complete`, which runs `process_s3_key` synchronously in the request. It parses PDF/DOCX/TXT/MD, chunks (1200 chars, 180 overlap), embeds each chunk, and upserts in batches of 50. Status goes `pending → processing → ready|failed`. Vector IDs are `{doc_id}:{version}:{chunk_idx}`.

**Multi-tenancy / ACL model**: identity comes from the hardcoded `Principal` in [app/demo_context.py](app/demo_context.py), injected via `Depends(principal)`. Tenancy is enforced by Pinecone namespace `tenant-{tenant}` plus a metadata filter (`allowed_groups $in groups OR owner_sub == subject`) in [app/vector.py](app/vector.py), and by `tenant_id` in every SQL query. S3 keys follow `tenants/{tenant}/incoming/{doc_id}/v1{suffix}`. Keep these consistent when adding endpoints or data paths.

**Infrastructure helpers**:
- `client(service)` in `aws.py` is `lru_cache`d; it uses explicit keys from `.env` if both are set, otherwise the default AWS credential chain.
- `vector.index()` is cached and auto-creates the Pinecone serverless index on 404, then validates dimension == `EMBED_DIM` and metric == cosine.
- `db.connection()` opens a fresh psycopg connection (dict rows) per call; no pool. `audit(conn, ...)` writes to `audit_events`.
- `observability.initialize()` must run before instrumented modules are imported (it's called at the top of `main.py` and `ingest.py`). `@trace(name)` is a no-op if `rius` isn't installed and never captures inputs/outputs.

## Code style

The Python is written in a dense style: minimal whitespace around `=`/`,`, one-line functions, short names (`p` for principal, `s` for settings/state), raw SQL strings with `%s` params. Match it in existing files.

## CI/CD

[.github/workflows/cicd.yaml](.github/workflows/cicd.yaml) runs on push to `main` (README-only changes ignored): syntax check → build and push the image to ECR tagged with `github.sha` → deploy on a self-hosted EC2 runner (`[self-hosted, linux, x64, atlas-ec2]`) by `docker rm -f` and `docker run` of container `atlas-enterprise-ai` on port 8000. Note that the workflow differs from the README: it uses static `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` secrets (not OIDC), passes every app setting from GitHub environment secrets (`production` environment) instead of `/opt/atlas/.env`, and verifies the deploy with `GET /`, not `/health/ready`. A new required setting must be added to the validation list, the `env:` block, and the `docker run -e` flags in that workflow.

The Dockerfile copies only `app/` and `worker/`. `scripts/` and `infra/` are not in the image.
