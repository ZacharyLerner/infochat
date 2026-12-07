# Infochat scheduler

Starts the uploader's scheduled scrape jobs. Every 60 s it calls `POST /api/v1/scrape/run-due` on
an uploader server, which claims every job whose `next_scrape_at` has passed and runs it in the
background. Uploader servers never schedule anything themselves, so without a scheduler schedules
never fire (manual runs still work). `scheduler.py` is a stdlib-only script. System overview:
[root README](../README.md).

## Exactly one

Run **one** scheduler for the whole deployment. A second one by mistake is harmless but useless:
the uploader claims each job with an S3 conditional write (`store.claim_job`), so overlapping ticks,
or a tick during a manual run, can't start a job twice; the loser just skips it. It only doubles
the requests.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `UPLOADER_URL` | `http://localhost:3000` | Uploader base URL (compose sets `https://uploader:3000`) |
| `APP_API_KEY` | empty (no header) | Sent as `X-API-Key`; must match the uploader's `APP_API_KEY` |

## Run

The uploader's [`docker-compose.yml`](../uploader/docker-compose.yml) builds it from this folder and
starts it next to the uploader: it reads `APP_API_KEY` from the uploader's `.env`, calls
`https://uploader:3000`, and trusts the uploader's self-signed cert through
`SSL_CERT_FILE=/certs/cert.pem` (shared `certs` volume). Logs, from `uploader/`:
`docker compose logs -f scheduler`; they show only started jobs and failures. One
`Connection refused` right after a restart is normal (the uploader is still starting). The
development override doesn't start it, so local stacks never run the shared scrape jobs.

One tick by hand (the container runs `scheduler.py --loop`):

```bash
cd uploader && docker compose -f docker-compose.yml run --rm scheduler python scheduler.py
# without Docker (SSL_CERT_FILE only for the self-signed HTTPS uploader):
UPLOADER_URL=https://... APP_API_KEY=... SSL_CERT_FILE=cert.pem python3 scheduler.py
```
