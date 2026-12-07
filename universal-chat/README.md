# Universal Chat

The chat frontend for Infochat workspaces: a FastAPI app that serves each workspace's chat page
(`/<slug>`), an embeddable widget (`/embed.js`) and a chat settings page. Answers stream from
llm-backend; this service keeps no local state. For the whole-system picture see [../README.md](../README.md).

## How it works

| Module | Role |
|---|---|
| `main.py` | Routes, CORS (`*`), `RootPathMiddleware` (serves under `ROOT_PATH` with or without the prefix), request logging |
| `anythingllm.py` | Proxies chat to llm-backend and translates its SSE (`event: token/sources/error`) into the frontend's `data: {"textResponse": ..., "sources": [...]}` format |
| `store.py` | Per-workspace chat settings in S3 at `workspaces/<slug>/chat.json`, with conditional writes (If-None-Match / If-Match ETag) so concurrent saves can't clobber each other |
| `file_processor.py` | Turns a chat attachment into Markdown + a one-sentence summary |
| `models.py` / `schemas.py` | Pydantic bodies for chat requests / workspace settings (welcome text, follow-ups, default questions, canned answers) |
| `templates/` | `home.html` (chat page), `settings.html`, `workspace_not_found.html` |
| `static/js/` | `utils.js` (chat page logic), `embed.js` (widget, self-contained), `settings.js` |

Path of a chat message:

1. **Page load.** `GET /<slug>` reads `chat.json`; no file means a 404 page. The browser then
   fetches `GET /api/workspaces/<slug>` for welcome text, follow-up settings and default questions.
2. **Session.** "New chat" calls `POST /api/chat/<slug>/session`, which proxies to the backend's
   `POST /api/workspace/<slug>/chat/session` and returns a `session_id`. The chat page keeps
   sessions and their messages in `localStorage` (`rhodyrag_sessions_<slug>`). The embed widget
   skips this call and uses a client-generated UUID.
3. **Streaming.** Each message goes to `POST /api/chat/<slug>/<session_id>/stream` with the
   history; the server forwards the last 20 messages to the backend's
   `/api/workspace/<slug>/chat/<session_id>/stream` (120 s timeout) and re-emits the stream.
4. **Follow-ups / default questions.** If `followup_enabled`, the browser appends a hidden
   instruction (`followup_suffix`) asking for `followup_count` follow-up questions after a
   delimiter, and renders them as chips. Default questions are category chips on the empty chat;
   a plain string asks the LLM, a `{question, answer}` object shows the canned answer after
   `canned_delay_seconds` without calling the LLM.
5. **Attachments.** The browser uploads to `POST /api/upload/<slug>` first and keeps the result
   (`markdown`, `summary`) client-side; nothing is stored server-side.
   - Images (`.png .jpg .gif .webp .bmp .tiff`): base64 to the LLM gateway vision model
     (`IMAGE_MODEL` in `file_processor.py`).
   - Documents (PDF, DOCX, PPTX, ...): written to the state bucket at
     `workspaces/<slug>/chat/uploads/<id>/<name>`, the docling Lambda is invoked directly with
     `{bucket, key, max_chars: 200000}` (read timeout 900 s, no retries), and the object is deleted
     afterwards. The S3 hop exists because Lambda payloads are capped at 6 MB.
   - Then the gateway (`SUMMARY_MODEL`) writes a one-sentence summary.

   On the next message the file is sent as `file_context`: the summary + question become
   `retrieval_query` (the only thing embedded), the Markdown (cut to 60,000 chars) is prepended
   to the LLM message, and `has_attachment: true` lets the backend answer from the file alone.
6. **Citations.** The backend's `sources` event (`{documents, web}`) is mapped to one list with
   `n`, `cited`, title, section, URL. Only cited sources are listed, numbered as in the answer,
   and each `[n]` in the text becomes a clickable icon (older backends without `cited`: all
   sources listed).

## Endpoints

None of these routes check auth: chat and upload are public by design (the page and widget call
them from browsers), and the workspace API relies on network placement (see Gotchas).

- **Pages.** `GET /<slug>` chat page; `GET /settings?slug=<slug>` settings editor (creates
  `chat.json` if missing); `GET /static/*`; `GET /embed.js` (CORS `*`, cached 5 min).
  To embed the widget on another site:
  ```html
  <script src="https://infochat.its.uri.edu/chat/embed.js" data-workspace="admissions"
          data-position="bottom-right" data-title="Chat" data-theme="light"></script>
  ```
  The widget derives the API base from its own `src`, so it works cross-origin. The chat page's
  sidebar shows this snippet for the current workspace.
- **Chat API.** `POST /api/chat/<slug>/session` and `POST /api/chat/<slug>/<session_id>/stream`
  (body: `message`, `session_id`, `history`, `followup_suffix`, optional `file_context`; returns
  `text/event-stream`). `POST /api/chat/<slug>` is an older sessionless proxy to the backend's
  `/query/stream`, unused by the current frontends. All return 404 for unknown workspaces.
- **Upload API.** `POST /api/upload/<slug>` (multipart `file`). Returns `{markdown, summary}`;
  503 if `LLM_GW_KEY` is unset, 500 on conversion failure.
- **Workspace API** (`/api/workspaces`, in the OpenAPI docs at `/docs`): `POST` create (409 if it
  exists), `GET` list, `GET/PUT/DELETE /api/workspaces/<slug>`. llm-backend's `manager.py`
  calls create/rename/delete when admins change workspaces (fire-and-forget, sending
  `X-API-Key: CHAT_SERVER_API_KEY` if set, which this service ignores); the chat page, widget and
  settings page use GET/PUT/POST.

## Talks to

- **llm-backend** at `RAG_API_URL` with `X-API-Key: RAG_API_KEY` (the backend's admin key, which
  it only accepts from `TRUSTED_SERVICE_IPS`, so this server's IP must be listed there) and
  `X-Infochat-Source: chat` (labels calls in the backend's activity log). TLS is verified
  against `RAG_CA_FILE`, a copy of the backend's self-signed cert.
- **S3 state bucket** (shared with llm-backend): `workspaces/<slug>/chat.json` and temporary
  attachment uploads. Needs `s3:GetObject`, `PutObject`, `DeleteObject` on `workspaces/*` (plus
  `ListBucket` for the list endpoint).
- **docling Lambda** (`DOCLING_FUNCTION_NAME`, see [../docling-pipeline](../docling-pipeline)):
  `lambda:InvokeFunction`.
- **LLM gateway** (`LLM_GW_URL`, `LLM_GW_KEY`): attachment vision + summaries only.

## Configuration

Set in `.env` (read by `config.py`; Compose passes it via `env_file`).

| Variable | Default | Prod | Meaning |
|---|---|---|---|
| `RAG_API_URL` | none | required | llm-backend base URL, e.g. `https://10.140.2.160:3001` |
| `RAG_API_KEY` | empty | required | llm-backend `ADMIN_API_KEY` |
| `RAG_CA_FILE` | system CAs | required for self-signed backend | `/app/rag-ca.pem` |
| `LLM_GW_URL` | none | required | e.g. `https://llmgw.its.uri.edu/v1/chat/completions` |
| `LLM_GW_KEY` | none | required for attachments | LLM gateway key; unset disables upload |
| `S3_STATE_BUCKET` | `zl-workspace-storage-727646498592-us-east-1-an` | must match backend | state bucket |
| `AWS_REGION` | `us-east-1` | | |
| `DOCLING_FUNCTION_NAME` | `docling-md-converter` | | docling Lambda name |
| `ROOT_PATH` | empty | set by compose to `/chat` | path prefix behind the load balancer |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_PROFILE` | boto3 chain | if no instance role | AWS credentials |

## Run

Production (10.140.2.31:3000, public at https://infochat.its.uri.edu/chat/):

```bash
docker exec llm-backend-backend-1 cat /certs/cert.pem > rag-ca.pem   # on the backend host; copy here
docker compose -f docker-compose.yml up -d --build
docker compose logs -f chat
```

`rag-ca.pem` is gitignored but not dockerignored, so `COPY . .` builds it into the image; rebuild
after replacing it. The image generates its own self-signed cert and uvicorn serves HTTPS only;
the campus load balancer requires HTTPS to the server but doesn't validate it. The container
restarts on failure and after reboot; after `git pull`, rerun `up -d --build`.

Development: plain `docker compose up -d --build` also merges `docker-compose.override.yml`,
which mounts the source and runs uvicorn with `--reload` (plain HTTP). Without Docker (Python
3.11+): `python3 -m venv venv && venv/bin/pip install -r requirements.txt`, then
`venv/bin/uvicorn main:app --host 0.0.0.0 --port 3000 --reload`.

## Tests

```bash
venv/bin/pip install pytest
venv/bin/python -m pytest
```

`conftest.py` sets dummy env vars and replaces S3 with an in-memory fake (conditional writes
included), so no AWS or backend is needed.

## Migrating from SQLite (one time)

Servers that ran the pre-S3 version have `universal_chat.db`. With the S3 settings above:

```bash
docker compose -f docker-compose.yml run --rm -v "$PWD:/app" chat python migrate_to_s3.py           # dry run
docker compose -f docker-compose.yml run --rm -v "$PWD:/app" chat python migrate_to_s3.py --apply   # copy
```

`-v` makes the `.db` visible (the image excludes it). Only workspaces that exist in the backend
are copied; ones already in S3 are left alone. Delete the `.db` after checking.

## Gotchas

- **No auth on the workspace API or settings page.** Anyone who can reach the server can edit or
  delete a workspace's chat settings. Only the chat settings are at risk (documents live in the
  backend), but keep the server off the public internet except through the load balancer path.
- **Admin key only works from trusted IPs.** If chat moves hosts, add the new IP to the backend's
  `TRUSTED_SERVICE_IPS` or every chat call fails with 401/403 (shown as 502 on session creation).
- **Instance-role credentials** only reach the container if the EC2 metadata hop limit is >= 2
  (`aws ec2 modify-instance-metadata-options --instance-id <id> --http-put-response-hop-limit 2`);
  otherwise put AWS keys in `.env`.
- **A workspace with no `chat.json` 404s** on its chat page. Opening `/settings?slug=<slug>`
  creates one.
- Large scanned PDFs can take minutes in the Lambda; the upload request blocks until done.
- Attachment Markdown beyond 60,000 chars is truncated before reaching the LLM.
