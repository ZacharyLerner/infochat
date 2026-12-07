# Infochat uploader

Document uploader and website scraper for Infochat workspaces. For how it fits with
llm-backend, chat, the scheduler and docling-pipeline, see the [root README](../README.md).

## What it does

- Serves a per-workspace page (`/<slug>`) where people upload files, add websites to scrape,
  and edit the workspace's chat settings (`/<slug>/settings`).
- Gets every document into the llm-backend workspace: text files directly, everything else
  converted to DoclingDocument JSON by [`docling-pipeline`](../docling-pipeline) first.
- Re-crawls websites on a schedule (daily, weekly or monthly), re-embedding only pages that changed.
- Keeps each document's converted version in S3 so embeddings can be rebuilt (`reembed`) or
  copied into another workspace (`copy`) without re-uploading.

Production: Docker Compose on `10.140.2.31:3001` (self-signed HTTPS), public at
`https://infochat.its.uri.edu/upload/` (the campus load balancer routes `/upload` here;
`ROOT_PATH=/upload`, and requests work with or without the prefix).

## How it works

| Module | Role |
|---|---|
| `main.py` | FastAPI app: routes, upload flow, scrape-job runs, run-due, reembed/copy, `ROOT_PATH` middleware |
| `scraper.py` | Link discovery: breadth-first by depth, or by URL path prefix, with a Chrome-impersonating client (`curl_cffi`) |
| `decling_conversion.py` | Fetches one page like a browser; names documents `<name>.docling.json` |
| `conversion.py` | Sends conversion jobs to SQS and applies the Lambda's results |
| `store.py` | All state, as JSON in the S3 state bucket with conditional writes; job claim/release |
| `anythingllm.py` | Calls to llm-backend: embed, delete document, get/put workspace settings, delete workspace |
| `schemas.py` | Pydantic models for the workspace API and file/job responses |
| `templates/`, `static/` | `home.html` (files and websites), `settings.html`; JS/CSS for the pages |

**State.** Nothing is kept locally, so any number of uploader servers can share one bucket:

```
workspaces/<slug>/uploader/workspace.json        {id, name, owners, created_at}
workspaces/<slug>/uploader/files.json            file records (one per upload or scraped page)
workspaces/<slug>/uploader/scrape_jobs.json      scrape jobs
workspaces/<slug>/uploader/converted/<key>/...   converted document (kept)
workspaces/<slug>/uploader/originals/<key>/...   upload waiting for conversion (deleted afterwards)
```

Updates are read-modify-write with `If-Match`/`If-None-Match` (the same scheme as llm-backend's
`db.py`), retried on conflict. A file record's `id` is the backend doc id (none while converting,
new after a re-embed); `key` is stable and names its S3 folders.

**Upload path.** Files over 100 MB are rejected. Text files (`.txt .md .csv .json .xml`) are
stored under `converted/` and embedded in the backend right away. Anything else is stored under
`originals/`, its record saved as `converting`, and a job sent to `DOCLING_QUEUE_URL`. The docling
Lambda writes `converted/<key>/<name>.docling.json` and posts a result on
`DOCLING_RESULTS_QUEUE_URL`. Every uploader server long-polls that queue (SQS gives each message to
one of them); `handle_result` marks the record `embedding`, embeds the document, sets it `ready`
(or `failed` with the error), deletes the original, and removes the previous doc id if there was
one. A message is deleted only after it was applied, so a failed embed is retried without
converting again. The page polls and updates rows still converting.

**Scrape path.** A job has a mode: `depth` (follow links up to `max_depth`), `prefix` (links under
the base URL's folder), `single`, or `list` (up to 1000 pasted URLs); `max_pages` caps discovery,
`allow_offsite` allows other hosts. A run (the Run button, or the scheduler):

1. Claims the job: sets `is_running` + `run_started_at` with a conditional write, so only one
   server or request wins (others get 409 / are skipped).
2. Re-discovers URLs and removes pages no longer found (from the backend and the records).
3. Fetches every page, saves all records in one write, and queues each page for conversion.
   A page that fails to fetch is kept as a `failed` record with its error, listed first on the
   website's page list. An already-embedded page keeps its current version on failure.
4. Releases the job and sets `next_scrape_at` (monthly means 30 days; `hourly` exists only on old jobs).

When results come back, a page whose converted content hash is unchanged is not embedded again.
A claim older than 6 hours (`store.RUN_LEASE`) counts as stale, so a crashed run unblocks itself then.

**Re-embed and copy.** `reembed` embeds every stored converted document into the workspace again
and updates the doc ids (old embeddings aren't removed), e.g. after a backend wipe. `copy` copies
another workspace's converted documents into this one, embeds them, and gives them their own
records (scrape pages become plain documents; jobs aren't copied). Originals aren't kept, so
neither can re-convert documents (e.g. after a docling upgrade); re-upload for that.

## Endpoints

Interactive docs at `/docs` (only the `/api/v1` routes; page routes are hidden).

`APP_API_KEY` is checked (`X-API-Key` header, 401 otherwise) **only** on run-due, reembed and copy,
and only when it is set. Every other route is unauthenticated: access control is the network
(campus load balancer, security groups) and knowing the workspace slug.

| Area | Routes | What it does | Auth |
|---|---|---|---|
| Pages | `GET /<slug>`, `GET /<slug>/settings` | Upload/websites page and chat-settings page; 404 if the workspace isn't registered | none |
| File upload/delete | `POST /<slug>/uploadfiles/` (SSE progress), `POST /api/v1/workspaces/<slug>/upload` (JSON, 413 on oversize), `DELETE /<slug>/delete/<id>`, `POST /<slug>/delete-bulk` `{file_ids}` | Upload path above; deletes remove the document from the backend, then the record and its S3 objects. Ids are doc ids, or keys for documents still converting | none |
| Settings | `GET`/`POST /api/v1/workspaces/<slug>/settings` | Proxy to the backend workspace: `prompt`, `similarity_threshold`, `top_n`, `temperature` | none |
| Scrape jobs | `POST /<slug>/scrape/discover`, `GET`/`POST /<slug>/scrape/jobs`, `PATCH`/`DELETE /<slug>/scrape/jobs/<id>`, `GET .../<id>/pages`, `POST .../<id>/run` (SSE) | Preview discovered URLs, create/edit/delete jobs (delete removes all their pages), list pages with status and errors, run now | none |
| Run-due | `POST /api/v1/scrape/run-due` | Claims and starts every job whose `next_scrape_at` has passed, across all workspaces, in the background on this server; returns `{"started": [...]}` | `APP_API_KEY` |
| Workspace API (used by llm-backend) | `POST /api/v1/workspaces/new` and `/db` `{id, name, owners}`, `GET`/`PATCH`/`DELETE /api/v1/workspaces/<slug>` | Register (both identical; 409 if it exists), read with files, rename, delete (deletes in the backend, then all S3 state). llm-backend calls `/db`, `PATCH` and `DELETE` | none |
| Rebuild | `POST /api/v1/workspaces/<slug>/reembed`, `POST .../<slug>/copy` `{source_workspace}` | See above; return counts and per-file failures | `APP_API_KEY` |

## Talks to

- **llm-backend** at `RAG_API_URL` (`/api/workspace/<slug>/embed`, settings, delete), sending
  `X-API-Key: RAG_API_KEY` and `X-Infochat-Source: uploader` (labels calls in the backend's activity
  log). `RAG_API_KEY` is the backend's admin key, which the backend accepts only from
  `TRUSTED_SERVICE_IPS` (this host). `RAG_CA_FILE` trusts its self-signed cert
  (`docker exec llm-backend-backend-1 cat /certs/cert.pem > rag-ca.pem`, then `RAG_CA_FILE=/app/rag-ca.pem`).
  llm-backend calls back into the workspace API when workspaces are created, renamed or deleted.
- **S3 state bucket** (shared with llm-backend), prefix `workspaces/<slug>/uploader/`. The AWS
  identity needs `s3:GetObject`/`PutObject`/`DeleteObject` on `workspaces/*` and `s3:ListBucket`.
- **SQS**: `sqs:SendMessage` on `DOCLING_QUEUE_URL`, `sqs:ReceiveMessage`/`DeleteMessage` on
  `DOCLING_RESULTS_QUEUE_URL`.
- **chat**: only the "Open chat" link, `CHAT_URL/<slug>`.
- **scheduler** calls run-due (see [`../scheduler`](../scheduler)).

## Configuration

`.env` in this folder (read by compose and `python-dotenv`):

| Variable | Default | Required in prod | Meaning |
|---|---|---|---|
| `RAG_API_URL` | empty | yes | llm-backend base URL, e.g. `https://<backend-host>:3001` |
| `RAG_API_KEY` | empty | yes | Sent as `X-API-Key` to llm-backend (its admin key) |
| `RAG_CA_FILE` | system CAs | yes (self-signed backend) | CA/cert file for llm-backend's HTTPS |
| `APP_API_KEY` | empty (no check) | yes | Required on run-due, reembed, copy; the scheduler sends it |
| `S3_STATE_BUCKET` | `zl-workspace-storage-727646498592-us-east-1-an` | no | State bucket shared with llm-backend |
| `AWS_REGION` | `us-east-1` | no | Region for S3 and SQS |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | boto3 chain | if no instance role | AWS credentials |
| `DOCLING_QUEUE_URL` | empty | yes | Conversion jobs queue; without it non-text uploads and scrapes fail |
| `DOCLING_RESULTS_QUEUE_URL` | empty | yes | Results queue; without it nothing is consumed and documents stay `converting` |
| `ROOT_PATH` | empty | set by compose: `/upload` | Path prefix behind the load balancer |
| `CHAT_URL` | `/chat` | no | Base of the "Open chat" link |

The scheduler service also gets `UPLOADER_URL` and `SSL_CERT_FILE` from `docker-compose.yml`.
`UPLOADER_TEST_SLUG` is only for `tests.py`.

## Run

Production (starts the uploader and the scheduler; check out both folders:
`git sparse-checkout set uploader scheduler`):

```bash
docker compose -f docker-compose.yml up -d --build   # same command after git pull
docker compose logs -f uploader                      # or: scheduler
```

The image generates a self-signed cert (CN `infochat.its.uri.edu`, SANs `uploader`, `localhost`)
into a `certs` volume shared read-only with the scheduler. Containers restart unless stopped.

Development: plain `docker compose up -d --build` also merges `docker-compose.override.yml`:
source mounted, uvicorn `--reload`, plain HTTP on `http://localhost:3001`, and **no scheduler**
(it would run the real jobs in the shared bucket). Note that the local `.env` still points at the
real bucket and queues. Without Docker (Python 3.11+):
`python3 -m venv venv && venv/bin/pip install -r requirements.txt && venv/bin/fastapi dev main.py --port 3000`.

AWS credentials from an EC2 instance role only reach a container if the instance's metadata hop
limit is at least 2 (`aws ec2 modify-instance-metadata-options --instance-id <id> --http-put-response-hop-limit 2`);
otherwise put access keys in `.env`.

## Tests

```bash
venv/bin/pip install pytest     # not in requirements.txt
venv/bin/python -m pytest test_s3_storage.py tests.py -q
```

`conftest.py` swaps S3 for an in-memory fake and blanks the SQS URLs, so real state and queues are
never touched. `test_s3_storage.py` is fully offline (store, claims, run-due, job runs, reembed,
copy). `tests.py` covers workspace and scrape-job routes and URL parsing offline, plus a
`TestLiveBackend` set that embeds into a real backend workspace (`UPLOADER_TEST_SLUG`, cleaned up
afterwards) and is skipped when `RAG_API_URL` is unreachable.

## Migrating from SQLite (one time)

Servers that ran the pre-S3 uploader have `uploader_files.db` and `debug_uploads/`. From this
folder, with the S3 settings above (the image excludes those files, hence the mount):

```bash
docker compose run --rm -v "$PWD:/app" uploader python migrate_to_s3.py           # dry run
docker compose run --rm -v "$PWD:/app" uploader python migrate_to_s3.py --apply   # copy
```

Only workspaces that exist in the backend are copied, and ones already in S3 are skipped. Whatever
`debug_uploads/` kept per file becomes its converted document; files without one are reported by
`reembed` until re-uploaded. Afterwards the `.db` and `debug_uploads/` can be deleted.

## Gotchas

- **Restarting kills running scrapes.** Runs are in-process tasks. The claim stays in S3, so the job
  shows as running and can't be run (409) or scheduled until the 6-hour lease expires. Avoid
  deploying during a run, or clear `is_running` in `scrape_jobs.json` by hand.
- Documents mid-conversion survive restarts: results wait in SQS for any uploader server.
- After a restart the scheduler usually logs one `run-due failed: ... Connection refused`
  (`depends_on` doesn't wait for uvicorn); the next tick works.
- Run exactly one scheduler per deployment. Run-due starts jobs on the server that received the call.
- Max upload is 100 MB per file (`MAX_UPLOAD_BYTES` in `config.py`). The web upload reads all files
  into memory first.
- Workspace pages 404 until llm-backend has registered the slug here (`/api/v1/workspaces/db`).
- `files.json` is one object per workspace; heavy concurrent writes (big scrapes plus many results)
  retry on conflict up to 30 times, then fail with "Too many concurrent updates".
