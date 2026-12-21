# Infochat

Infochat is URI ITS's campus RAG chatbot platform. Each **workspace** is one chatbot: its own documents
and scraped websites, models and prompt, an embeddable chat page, and an uploader page for managing
its content. Answers are grounded in the workspace's documents (and optionally the web) with citations.

```
 browser
    |
    v
 campus load balancer  https://infochat.its.uri.edu   (/chat/, /upload/, /admin/)
    |                           |                                  |
    v                           v                                  v
 universal-chat           uploader + scheduler              llm-backend + SearXNG
 10.140.2.31:3000         10.140.2.31:3001                  10.140.2.160:3001 (admin UI), :8888
    |  \                    |   |  ^                         |   |   |   |
    |   \ attachments       |   |  | results queue           |   |   |   +--> CloudWatch activity log
    |    +--> docling       |   v  |                         |   |   +------> S3 state bucket
    |         Lambda        |  SQS jobs --> docling Lambdas  |   +----------> S3 Vectors
    |         (invoke)      |              (slim -> full)    +--------------> LLM gateway (llmgw.its.uri.edu)
    |                       |
    +---- chat ------------>+---- embed / workspaces ------> llm-backend (HTTPS, X-API-Key)

 all three services keep their state in the S3 state bucket
```

## Services

Each folder deploys on its own and has its own README and `.env`.

| Folder | What it does | Runs on | Port | Docs |
|---|---|---|---|---|
| `llm-backend/` | RAG API (FastAPI): workspaces, embedding, retrieval, chat streaming, admin UI, activity log; plus SearXNG for web search | 10.140.2.160 | 3001 (HTTPS), SearXNG 8888 | [README](llm-backend/README.md) |
| `universal-chat/` | Chat page and embeddable widget; proxies questions to the backend, handles file attachments | 10.140.2.31 | 3000 (HTTPS) | [README](universal-chat/README.md) |
| `uploader/` | Upload page and website scraper; sends files to docling, embeds results in the backend | 10.140.2.31 | 3001 (HTTPS; 3000 in the container) | [README](uploader/README.md) |
| `scheduler/` | Ticks the uploader once a minute to start due scrape jobs; run exactly one (in the uploader's compose file) | 10.140.2.31 | none | [README](scheduler/README.md) |
| `docling-pipeline/` | docling converter Lambdas (DoclingDocument JSON): `docling-md-converter-slim` (queue trigger) forwards PDFs/images to `docling-md-converter` (full) | AWS Lambda, us-east-1 | none | [README](docling-pipeline/README.md) |

## How it works

**Chat question.** The chat page creates a session (`POST /api/workspace/<slug>/chat/session`) and streams
each answer from `/api/workspace/<slug>/chat/<session>/stream` over SSE. Per message the backend
optionally rewrites the query using recent turns (`rewrite_model`), embeds it and retrieves the top chunks
from the workspace's S3 Vectors index (`top_n`, `similarity_threshold`), optionally reranks them through the
gateway (`rerank_model`, `rerank_candidates`, `rerank_min_score`; falls back to embedding order on error),
and, if `searxng_enabled`, runs a SearXNG web search in parallel. The merged context goes to the
workspace's LLM through the gateway; the answer streams back with numbered citations. Sessions live in
backend memory and are rebuilt from the browser's history after a restart.

**Upload.** Plain-text files (and ready-made `.docling.json`) are embedded right away. Anything else is
saved as an original in S3 and sent as a job to the docling SQS queue; the Lambda writes DoclingDocument
JSON back to S3 and posts to the results queue, which every uploader polls. The uploader then calls the
backend's `/embed` and marks the file ready (or failed). Originals are deleted once converted.

**Scrape and re-crawls.** A scrape job fetches pages and queues each one for docling (`scraped: true`).
Jobs can repeat hourly through monthly. The scheduler calls `POST /api/v1/scrape/run-due` every minute;
the uploader claims each due job with an S3 conditional write (a 6-hour lease), so overlapping ticks or
manual runs never start a job twice. Failed pages stay listed with their errors.

**Chat attachments.** Files a user attaches in chat are converted by invoking the docling Lambda directly
(`DOCLING_FUNCTION_NAME`, should be the slim function); images go to a vision model on the gateway.
Nothing is embedded; the text rides along with the question.

**Workspace lifecycle.** Workspaces are created, renamed and deleted in the backend (admin UI or API).
`manager.py` then notifies the uploader (`FILE_SERVER_URL`) and chat (`CHAT_SERVER_URL`), fire-and-forget:
a failure is logged as `manager ... failed` and never rolls back the backend change. In production these
URLs are the public `https://infochat.its.uri.edu/upload` and `/chat`, so they depend on the load balancer.

**Intake.** `POST /api/intake/chatbot` lets anyone on the campus network request a new chatbot (name,
prompt, welcome text, starter questions, web search) with no key, for the opencode "request a chatbot"
skill. Models and gateway key come from server config (`INTAKE_*`); `GET` and `/test` work only on bots
made this way. Requester details are stored in `owner.json` and shown only via `GET /api/owners` (admin).

## State

None of the services keep local state. Everything lives in the backend's S3 state bucket
(`S3_STATE_BUCKET`), under one prefix per workspace, so each service can run on several servers.
Vectors live separately in S3 Vectors (`S3_VECTOR_BUCKET`, one index per workspace).

| Key | Owner |
|---|---|
| `settings.json` (global settings) | llm-backend |
| `workspaces/<slug>/settings.json`, `docs.json`, `owner.json`, `logs/` | llm-backend |
| `workspaces/<slug>/uploader/` (records, scrape jobs, converted documents; originals only while converting) | uploader |
| `workspaces/<slug>/chat.json` (welcome text, follow-ups, default questions) | universal-chat |

The activity log (chats, queries, uploads, changes across all workspaces) goes to the CloudWatch log
group `ACTIVITY_LOG_GROUP` (default `infochat-activity`) and is read on the admin Activity page.

Each service (except the scheduler) needs `S3_STATE_BUCKET`, `AWS_REGION` and AWS credentials (an
instance role or `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`) that the bucket policy allows. The services
run in containers, so an EC2 instance role only reaches them if the instance metadata hop limit is at
least 2 (`aws ec2 modify-instance-metadata-options --instance-id <id> --http-put-response-hop-limit 2`);
otherwise put the keys in `.env`. Servers that ran the older SQLite versions of universal-chat or the
uploader migrate once with `migrate_to_s3.py --apply` in that folder (dry run without `--apply` first).

## Auth

- **Admin key** (`ADMIN_API_KEY` on the backend). Sent as `X-API-Key`, it is accepted only from
  `TRUSTED_SERVICE_IPS` (production: `10.140.2.31` plus localhost), i.e. chat and the uploader, which hold it
  as `RAG_API_KEY`. The admin UI logs in with it once and then uses a 12-hour HttpOnly session cookie.
- **Workspace keys.** Each workspace has its own API key (admin Settings tab), valid only on that
  workspace's routes. Outside callers use these, never the admin key.
- **Uploader key** (`APP_API_KEY` in the uploader's `.env`) guards its API; the scheduler sends it.
- **Intake** routes need no key and the code does no IP check: "campus only" relies on network placement, so anything that can reach `/admin/` through the load balancer can call them.
- `X-Infochat-Source` (`chat`, `uploader`, `admin-ui`, `intake`, else `api`) labels callers in the activity log.
- The backend serves HTTPS with a self-signed cert; chat and the uploader trust it through `RAG_CA_FILE`.

Never commit `.env` files or print key values; compare `.env` files by key name.

## Deploying

Each server has a sparse checkout at `/opt/its/infochat` with only its own folder(s):

```bash
sudo install -d -o "$USER" -g docker -m 2775 /opt/its/infochat   # /opt/its is root's; the docker group shares the checkout
git clone --filter=blob:none --sparse https://github.com/ZacharyLerner/infochat.git /opt/its/infochat
cd /opt/its/infochat
git sparse-checkout set llm-backend   # or: universal-chat uploader scheduler (10.140.2.31)
cd llm-backend
# create .env (see the folder's README)
docker compose -f docker-compose.yml up -d --build
```

`-f docker-compose.yml` skips `docker-compose.override.yml` (the dev setup). To update: `git pull` from
the repo root, then the same `up -d --build` in each changed folder. The uploader's compose file also runs
the scheduler, so that server needs both folders. To roll back: `git checkout <commit>` in `/opt/its/infochat`,
rebuild, and return to `main` once the fix is pushed.

- **HTTPS.** Chat and the uploader serve a self-signed cert built into the image; the backend makes its
  cert on first start in the `certs` volume for the names in `CERT_SAN`. Chat and the uploader trust a
  copy at `rag-ca.pem` in their folders (untracked). If the backend cert changes, recopy it and rebuild both.
- **ROOT_PATH.** The load balancer routes `/chat/`, `/upload/` and `/admin/` by path; `ROOT_PATH` in each
  compose file sets the prefix. The backend also answers unprefixed paths, so services call `/api/...`.
- **Restarting the uploader** kills a running scrape (its claim then blocks the job for up to 6 hours) and
  briefly interrupts uploads. Check no job is running first. The scheduler logs one "connection refused"
  right after; that is expected.
- **docling-pipeline** is not on the servers: it is deployed as arm64 Lambda images pushed to ECR (slim and
  full). See its README; `app/` changes go to both.
- A 503 "No server is available" on the public URLs comes from the load balancer, not the apps.

## Local development and tests

Inside a service folder, a plain `docker compose up` merges `docker-compose.override.yml`: source mounted
into the container and uvicorn reloading on changes. Use a `.env` pointing at test resources; chat and the
uploader need a reachable backend (`RAG_API_URL`). Tests: `pytest` in `llm-backend/` and
`universal-chat/`, `pytest tests.py test_s3_storage.py` in `uploader/` (live-backend tests skip when it is unreachable),
and the docling-pipeline tests run in its image (see its README).
