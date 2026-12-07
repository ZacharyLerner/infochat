# llm-backend: Infochat RAG API

The retrieval-augmented generation (RAG) backend for Infochat. It stores each workspace's documents as vectors, answers questions from them (and optionally from the web), and serves the admin UI. It runs in production on `10.140.2.160:3001` over HTTPS with a self-signed certificate. For how it fits with chat, the uploader and the Docling pipeline, see the [root README](../README.md).

## How it works

FastAPI app plus a SearXNG container, both from Docker Compose. The container keeps no state: settings, document records and logs are in S3, vectors are in S3 Vectors, and activity goes to CloudWatch. The only thing kept in memory is chat session memory, which the browser's history rebuilds after a restart.

| Module | Role |
|---|---|
| `main.py` | Routes, auth (`verify_admin_key`), admin session cookie, `ROOT_PATH` middleware, SPA catch-all for `public/`. On startup, gives older workspaces an access key and an S3 Vectors index if they lack one |
| `query.py` | RAG pipeline: one-shot query, SSE streaming, chat sessions, rerank, citations |
| `rewriter.py` | Optional query rewrite with a cheap model; returns the original query on any failure |
| `embedding.py` | File parsing and chunking, gateway embedding calls (LiteLLM), S3 Vectors index create/delete/put/query |
| `docling_chunks.py` | Section-aware chunking and citation metadata for DoclingDocument JSON |
| `db.py` | Global/workspace settings, document records, owners and query logs as JSON in the state bucket |
| `manager.py` | Tells chat and the uploader when a workspace is created, renamed or deleted |
| `intake.py` | Unauthenticated self-service "request a chatbot" API |
| `activity.py` | Activity events, queued in memory and sent to CloudWatch Logs every 5 s. Also the Logs Insights search behind the Activity page |
| `searxng.py` | SearXNG JSON search (5 s timeout; errors return no results) |
| `prompts.py` | Default RAG, web and rewrite prompts and the citation instructions |
| `public/` | Admin UI (plain JS SPA): workspaces, settings, documents, logs, activity |

**Path of a question** (`query.py`):

1. **Rewrite** (if the workspace has a `rewrite_model`): the question and the last 2 chat turns become a standalone search query. Streams emit a `rewritten_query` event when it changes.
2. **Retrieve and search in parallel.** The query is embedded through the gateway. Qwen3 models get an `Instruct: ... Query:` prefix, and the text is capped at 6000 chars. The S3 Vectors index `ws-<slug>` returns `top_n` chunks, and those below `similarity_threshold` are dropped. If web search is enabled, SearXNG runs at the same time with `searxng_num_results` (1-10) results and `searxng_query_suffix` appended to the query (e.g. `site:uri.edu`).
3. **Rerank (optional):** with a `rerank_model` set, `rerank_candidates` chunks (clamped to 1-100) are fetched instead. They are sent to the gateway's `/rerank` (Cohere format) and the best `top_n` scoring at least `rerank_min_score` are kept. If the reranker fails, the chunks keep their embedding order.
4. **Answer:** document passages are numbered and sent to the workspace's LLM with `Title:`/`Source:` lines. The model cites them as `[1]`, `[2]`. Streaming goes token by token (`token`, `sources`, `done`, `error` events).
5. **Citations:** `sources.documents[]` carries `n`, `cited`, `title`, `uri`, `headings`, and `sources.web[]` the web results. Clients render the list themselves; the model never writes one.

**Embedding a document** (`POST /api/workspace/{slug}/embed`):

- `*.docling.json` (DoclingDocument, sent by the uploader/Docling pipeline): Docling's `HybridChunker` splits at section boundaries, up to 512 tokens, with each chunk prefixed by its heading path. Chunks under 128 tokens are merged. Tokens are counted with `DOCLING_TOKENIZER`, which is baked into the image at build time. The vectors store `title`, `uri`, `source`, `source_type` and `headings` for citations.
- Anything else (PDF, DOCX, text, CSV, ...): parsed by LlamaIndex and split into 1024-token sentence chunks with 104 tokens of overlap.
- Each chunk is embedded as `Title: <title or filename>\n\n<text>`, so questions that name a document find it. Reranking uses the same text. The stored chunk text stays bare.
- Vector keys are `<doc_id>#<n>`. S3 Vectors can't delete by filter, so deleting a document rebuilds its keys from `chunks_embedded` in `docs.json`. If the record can't be written, the vectors are removed again.

## Endpoints

All routes are under `/api` (exact paths and bodies are in `main.py` and `intake.py`). Everything except auth login/logout and intake goes through the `verify_admin_key` dependency, which accepts any one of these:

1. a valid **admin UI session cookie** (`infochat_admin`, HttpOnly, 12 h, HMAC-signed with the admin key, so changing the key ends all sessions);
2. the **admin key** in `X-API-Key`, *only* from an address in `TRUSTED_SERVICE_IPS` (chat/uploader host and localhost). From anywhere else it gets a 403;
3. a **workspace access key** in `X-API-Key`, only on routes whose path contains that workspace's `{slug}`, and never on `PUT`/`DELETE /api/workspace/{slug}`.

If `ADMIN_API_KEY` is empty, everything is open. Callers can set `X-Infochat-Source` (`chat`, `uploader`, `admin-ui`) for the activity log.

| Area | Routes | What / how | Auth |
|---|---|---|---|
| Auth | `POST /auth/login`, `/auth/logout`, `GET /auth/verify` | Login checks the admin key and sets the session cookie. Verify is a 200 if the caller is authorized | login/logout: none; verify: any |
| Admin settings & models | `GET/PUT /settings`, `GET /defaults`, `POST /models` | Global defaults (models, gateway keys, SearXNG, rewrite, rerank), built-in prompts, and the gateway's model list for a key, grouped as chat/embedding/rerank. Gateway keys are never returned, only a `…a1b2` hint | admin |
| Workspaces | `GET /workspaces`, `POST /workspace`, `GET/PUT/DELETE /workspace/{slug}` | Create makes the S3 Vectors index (and rolls back if that fails), then notifies downstream. Delete removes the index first, then everything under `workspaces/<slug>/` in S3, then notifies downstream. Rename notifies downstream | list/create/PUT/DELETE: admin; GET: admin or ws key |
| Embed & docs | `POST /workspace/{slug}/embed`, `DELETE /workspace/{slug}/embed/{doc_id}`, `/docs/{slug}[/{doc_id}]` | Upload (multipart `file`) → chunk → embed → put vectors → record in `docs.json`. `/docs` lists and edits the records only | admin or ws key |
| Query & chat | `POST /workspace/{slug}/query[/stream]`, `POST .../chat/session`, `POST .../chat/{session_id}/stream`, `DELETE .../chat/{session_id}` | One-shot or SSE answer. Chat sessions keep per-session memory in process. A `history` in the body replaces it (last 20 turns). `retrieval_query` overrides the text used for retrieval, and `has_attachment` answers even with no hits | admin or ws key |
| Logs | `GET/DELETE /workspace/{slug}/logs` | Query/chat logs from S3, newest first, paged (`limit` ≤ 100, `before` cursor, `start`/`end`) | admin or ws key |
| Activity | `GET /activity` | Logs Insights query over `ACTIVITY_LOG_GROUP` (≤ 90 days), filterable by key prefix, workspace and event | admin |
| Owners | `GET /owners` | Requester records (`owner.json`) of bots made through intake | admin |
| Intake | `POST /intake/chatbot`, `GET /intake/chatbot/{slug}`, `POST /intake/chatbot/{slug}/test` | Self-service bot creation for the opencode "request a chatbot" skill. Creates the workspace, index and owner record, then registers with chat and the uploader **synchronously** (and rolls back if either fails). Returns the public chat, embed and upload links | **none** |

Intake has no authentication and no IP check in code. It relies on the server only being reachable from the campus network. It is narrowed instead: the caller can't pick models or keys (they come from `INTAKE_*` or the global settings), and GET/test work only for workspaces that have an owner record.

FastAPI's `/docs`, `/redoc` and `/openapi.json` are off unless `ENABLE_API_DOCS=true`. They bypass auth, so keep them off in production. Every other path serves `public/` (the admin UI), with `index.html` as the fallback.

## Talks to

- **LLM gateway** (`OPENAI_API_BASE`, LiteLLM/OpenAI-compatible): chat, embeddings, `/rerank`, model list. It uses the workspace's `api_key` (or `embed_api_key` for embeddings). `direct-openai/<model>` embedding models go to api.openai.com instead.
- **S3 Vectors** (`S3_VECTOR_BUCKET`): one index `ws-<slug>` per workspace. Its dimension is probed from the embedding model at creation, so the embed model can't change afterwards.
- **S3 state bucket** (`S3_STATE_BUCKET`): `settings.json`, plus these keys under `workspaces/<slug>/`: `settings.json`, `docs.json`, `owner.json`, `logs/<YYYY-MM-DD>/...` (one file per query, one per chat conversation) and `logs/sessions/<id>.json`. Chat (`chat.json`) and the uploader (`uploader/`) keep state under the same prefix, so deleting a workspace removes theirs too. Writes use conditional `If-Match`/`If-None-Match` with retry, so concurrent writers don't overwrite each other.
- **CloudWatch Logs** (`ACTIVITY_LOG_GROUP`): one JSON event per chat, query, upload, delete or settings change. It records the gateway key *prefix*, caller type and source, and never keys, questions or answers.
- **SearXNG** (`SEARXNG_URL`, the `searxng` compose service; `./searxng/settings.yml` enables JSON output).
- **Chat and uploader** (`manager.py`): on workspace create/rename/delete it calls the uploader at `FILE_SERVER_URL` (`/api/v1/workspaces/db`, `/api/v1/workspaces/{slug}`) and chat at `CHAT_SERVER_URL` (`/api/workspaces[/{slug}]`), sending `X-API-Key` if `*_API_KEY` is set. Admin-UI changes are fire-and-forget background threads (10 s timeout, only logged on failure). Intake waits for the calls and rolls back on failure. In the other direction, chat and the uploader call this API with the admin key from `10.140.2.31`.

AWS permissions the backend's credentials need: `s3vectors:CreateIndex/GetIndex/DeleteIndex/PutVectors/QueryVectors/GetVectors/DeleteVectors` on `.../bucket/<vector-bucket>/index/ws-*`; `s3:GetObject/PutObject/DeleteObject` on `<state-bucket>/settings.json` and `/workspaces/*` plus `s3:ListBucket`; `logs:CreateLogStream/PutLogEvents/StartQuery` on `log-group:infochat-activity*` plus `logs:GetQueryResults` on `*`. The log group was created by hand with 400-day retention.

## Configuration

Set these in `.env` (never commit it). Credentials come from the standard boto3 chain (`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, `AWS_PROFILE`, or an instance role).

| Variable | Default | Prod | Meaning |
|---|---|---|---|
| `ADMIN_API_KEY` | `""` | **required** | Admin key. Empty = no auth at all |
| `TRUSTED_SERVICE_IPS` | `127.0.0.1,::1` | set in compose: `10.140.2.31,127.0.0.1,::1` | IPs/CIDRs (`*` = any) allowed to send the admin key in `X-API-Key` |
| `OPENAI_API_BASE` | `https://llmgw.its.uri.edu/v1` | | LLM gateway |
| `S3_VECTOR_BUCKET` | `infochat-vectors` | | S3 Vectors bucket |
| `S3_STATE_BUCKET` | `zl-workspace-storage-…-us-east-1-an` | | Settings/docs/logs bucket |
| `AWS_REGION` | `us-east-1` | | |
| `ACTIVITY_LOG_GROUP` | `infochat-activity` | | CloudWatch group. Blank turns the activity log off |
| `DOCLING_TOKENIZER` | `Qwen/Qwen3-Embedding-8B` | | HF tokenizer for Docling chunk sizes. Must match the embed model. It is also a Dockerfile build arg, so change both |
| `SEARXNG_URL` | `http://localhost:8888` | set in compose: `http://searxng:8080` | SearXNG endpoint |
| `ROOT_PATH` | `""` | set in compose: `/admin` | Prefix behind the load balancer (`https://infochat.its.uri.edu/admin/`). Unprefixed paths still work |
| `ENABLE_API_DOCS` | `false` | keep off | Unauthenticated Swagger/ReDoc/OpenAPI |
| `HOST` / `PORT` | `0.0.0.0` / `3001` | | Only for `python main.py` (the Docker CMD hardcodes 3001) |
| `FILE_SERVER_URL` / `FILE_SERVER_API_KEY` | `http://10.140.2.31:3001` / `""` | | Uploader address for workspace propagation |
| `CHAT_SERVER_URL` / `CHAT_SERVER_API_KEY` | `http://10.140.2.30:3000` / `""` | | Chat address for workspace propagation |
| `INTAKE_LLM_MODEL` / `INTAKE_EMBED_MODEL` / `INTAKE_API_KEY` | `""` | needed for intake unless the global settings have them | Models and gateway key for intake bots |
| `PUBLIC_CHAT_URL` / `PUBLIC_UPLOAD_URL` | `https://infochat.its.uri.edu/chat` / `.../upload` | | Only used to build the links intake returns |
| `CERT_SAN` | (compose) `IP:10.140.2.160,DNS:localhost,IP:127.0.0.1` | set in compose | Names in the self-signed cert, read by the Dockerfile CMD rather than `config.py` |
| `SEARXNG_SECRET_KEY` | `change-me-in-production` | set it | SearXNG container secret (compose) |

## Run

From `llm-backend/`:

```bash
# Production: -f skips docker-compose.override.yml (which would serve plain HTTP with --reload)
docker compose -f docker-compose.yml up -d --build

# Dev: plain `up` merges the override (source mount + reload, HTTP)
docker compose up -d
# or dev.yml, which also mounts ~/.aws and passes AWS_PROFILE
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

On first start the container generates `/certs/cert.pem` and `key.pem` (valid 10 years, SANs from `CERT_SAN`) in the `llm-backend_certs` volume, which survives rebuilds. Chat and the uploader trust it through a copy at `rag-ca.pem` (`RAG_CA_FILE`): `docker exec llm-backend-backend-1 cat /certs/cert.pem`. SearXNG is also exposed on host port 8888 for debugging.

Quick check from the production host (localhost is trusted, so the admin key works):

```bash
H="X-API-Key: $ADMIN_API_KEY"
curl -k https://localhost:3001/api/auth/verify -H "$H"
curl -k -X POST https://localhost:3001/api/workspace/<slug>/embed -H "$H" -F "file=@doc.pdf"
curl -k -X POST https://localhost:3001/api/workspace/<slug>/query -H "$H" -H "Content-Type: application/json" \
  -d '{"question": "What are the library hours?"}'
```

## Tests

```bash
pip install -r requirements.txt
python -m pytest            # pytest.ini: testpaths=tests, asyncio_mode=auto, -v --tb=short
```

`tests/conftest.py` patches in a fake in-memory S3 bucket and mocks the LLM, embedding and S3 Vectors calls, so the suite runs offline with no AWS credentials.

## Gotchas

- **Similarity scores:** qwen3-embed-8b scores rarely exceed 0.5, even for the exact answer. New workspaces therefore default to threshold `0` and `top_n` `8`. A high threshold silently returns nothing.
- **Regenerating the cert** (e.g. to add a SAN): delete the `llm-backend_certs` volume, restart, then copy the new `cert.pem` to `rag-ca.pem` in **both** universal-chat and the uploader and restart them. Until then their calls fail TLS verification.
- **Never run plain `docker compose up` in production**: the override file is merged automatically, and it drops HTTPS.
- **Chat sessions are in process**: a restart or a second worker/replica loses them, and only the browser's `history` restores context. Run a single uvicorn worker.
- **The admin key from a new host** (a new chat/uploader server, or a proxy that changes the peer IP) gets a 403 until it is added to `TRUSTED_SERVICE_IPS`. Programmatic users should get a workspace key from the workspace's Settings tab instead.
- **The embed model is fixed** once a workspace exists, because the index dimension is set at creation.
- **Old indexes:** indexes created before the citation fields only mark `text` and `filename` as non-filterable, so titles and links count toward S3 Vectors' 2 KB filterable-metadata limit and are capped there. Recreate the workspace to get the new layout.
- **Downstream propagation is best-effort** for admin-UI changes: if chat or the uploader was down, its workspace list is out of sync until fixed by hand.
