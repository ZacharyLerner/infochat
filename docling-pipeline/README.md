# docling-pipeline: document converter on AWS Lambda

Infochat's document converter. For the whole-system architecture see [../README.md](../README.md).

## What it does

Converts uploaded documents (PDF, DOCX, PPTX, XLSX, HTML, images, ...) with
[docling](https://github.com/docling-project/docling) into DoclingDocument JSON
(`<name>.docling.json`) that llm-backend's `/embed` chunks by section and cites. It runs as two
Lambda container images:

- **`docling-md-converter-slim`**: on the SQS jobs queue trigger and invoked by universal-chat. Converts
  DOCX, PPTX, XLSX, HTML and Markdown itself and forwards PDFs and images to the full function.
- **`docling-md-converter`**: the full image with torch and model weights, for PDFs and images.

Jobs come from the uploader (via SQS). Results go back to the uploader on a result queue. universal-chat
invokes it directly to turn chat attachments into Markdown.

## How it works

- `app/handler.py` is the whole app. Both images run it. `Dockerfile` builds the full image (CPU torch
  plus all model weights baked in at `/opt/docling-models`, `HF_HUB_OFFLINE=1`, so cold starts download
  nothing). `Dockerfile.slim` builds from `docling-slim` without torch or models (~340 MB, ~1 s import, versus ~1.9 GB
  and ~10 s for the full image, which can hit Lambda's 10 s init limit). Converters are built once per
  container and reused while it stays warm.
- **Slim vs full**: when `FORWARD_FUNCTION` is set, a job whose key ends in `.pdf` or an image extension,
  or a scraped page whose bytes start with `%PDF-`, is passed to that function unchanged. SQS jobs are forwarded as
  `{"Records": [record]}`, so the full function publishes results and handles retries as if SQS had delivered
  the job. Slim output is byte-identical to full output for the formats it handles.
- **OCR_MODE** `auto` (default): OCR only images and PDFs where >10% of pages have no text layer (scans).
  Skipping OCR is ~4x faster on text PDFs but loses text that only exists inside embedded pictures.
- **Scraped pages** (`"scraped": true`, stored without an extension): a PDF is recognised by content
  (`%PDF-` or `content_type`); anything else is cleaned as HTML the same way the uploader's
  `convert_page` does (removes header/footer/nav/script/style/aside, plus forms, loaders and breadcrumbs that don't wrap
  the main content). A page with under 50 characters of text fails.
- **Output**: DoclingDocument JSON (schema 1.10.0) with embedded images removed and sorted keys, so
  the same input always produces the same bytes. A document with no text and no tables fails instead of writing an
  empty file. `origin.uri` (the link the backend cites) comes from `source_url` in the job, then
  the object's `source-url` S3 metadata, then the canonical / og:url / "saved from" URL in saved HTML.
- **Failures**: a failed message goes in `batchItemFailures` and SQS retries it. Only the attempt
  where `ApproximateReceiveCount >= MAX_RECEIVE_COUNT` publishes an error result. After that the queue
  moves the message to the DLQ. Keep `MAX_RECEIVE_COUNT` equal to the queue's redrive `maxReceiveCount` (3).

## Interfaces

**SQS job** (from the uploader; an S3 event notification body, or `{"s3_uri": "s3://b/k"}`, also works):

```jsonc
{"bucket": "<state>", "key": "workspaces/<slug>/uploader/originals/K/report.pdf",
 "output_bucket": "<state>", "output_key": "workspaces/<slug>/uploader/converted/K/report.docling.json",
 "source_url": "https://example.edu/report.pdf",   // becomes origin.uri
 "scraped": false, "content_type": "application/pdf",  // content_type: scraped pages only, optional
 "context": {"workspace_id": "<slug>", "key": "K"}}    // opaque, echoed back
```

**Result queue message** (`RESULT_QUEUE_URL`; the uploader learns about finished and failed jobs only from here):

```jsonc
{"status": "success", "source": "s3://...", "output": "s3://...", "output_bucket": "...", "output_key": "...",
 "ocr": false, "seconds": 12.3, "message_id": "...", "content_hash": "<sha256 of bytes written>", "context": {...}}
{"status": "error", "source": "s3://b/k", "error": "<message>", "context": {...}, "message_id": "..."}  // final attempt only
```

The output object carries `x-amz-meta-source`. Folder markers and keys already under `OUTPUT_PREFIX`
are skipped, which prevents an S3 notification loop. The uploader deletes the original after it applies the result.

**Direct invocation** (from universal-chat; an event with no `Records` returns Markdown and writes nothing to S3):

```jsonc
{"bucket": "<state>", "key": "workspaces/<slug>/chat/uploads/<id>/report.pdf", "max_chars": 200000}
// -> {"status": "success", "markdown": "...", "truncated": false, "ocr": false, "seconds": 21.4}
// -> {"status": "error", "error": "Document converted to empty content"}
```

`max_chars` defaults to 1,000,000 because a synchronous Lambda reply is capped at 6 MB.

**What llm-backend expects**: the `.docling.json` suffix (that is how it recognises the format), and a
schema version no newer than its own `docling-core`. That's why `docling-core` is pinned in both requirements
files. Upgrade it here only after upgrading the backend.

## Talks to

- **S3**: reads originals (`workspaces/*/uploader/originals/*`, `workspaces/*/chat/uploads/*` in the
  state bucket) and writes `workspaces/*/uploader/converted/*`. Also handles S3 notifications from `docling-upload-bucket`.
- **SQS**: consumes `docling-md-queue` (DLQ `docling-md-queue-dlq`) and publishes to `docling-md-results`.
- **Lambda**: slim invokes the full function (`lambda:InvokeFunction`, with a 905 s read timeout and no client retries).
- Callers: the uploader (jobs and results queues), universal-chat (`DOCLING_FUNCTION_NAME`).

## Configuration

Env vars read by `app/handler.py`:

| Var | Default | Meaning |
|---|---|---|
| `OUTPUT_BUCKET` | source bucket | Output bucket when the job gives none |
| `OUTPUT_PREFIX` | `converted/` | Output key prefix (`<prefix><source key>.docling.json`); keys under it are skipped |
| `OUTPUT_FORMAT` | `docling` | `docling` writes DoclingDocument JSON; `markdown` writes the old `.md` output |
| `RESULT_QUEUE_URL` | unset | Where results are published (required for the uploader) |
| `MAX_RECEIVE_COUNT` | `3` | Attempt on which a failure is published; match the queue's `maxReceiveCount` |
| `FORWARD_FUNCTION` | unset | Slim only: the full function that gets PDFs and images |
| `OCR_MODE` | `auto` | `auto`, `always` or `never` |
| `PRELOAD_MODELS` | `false` | Load PDF models during init instead of on the first PDF |
| `DOCLING_ARTIFACTS_PATH` | unset | Model weights directory (set in the full Dockerfile) |
| `AWS_ENDPOINT_URL` | unset | Set for LocalStack, which switches S3 to path-style addressing |
| `LOG_LEVEL` | `INFO` | |

## Current deployment

Region us-east-1, account 727646498592. Created by hand (not by code in this folder).

| Piece | Value |
|---|---|
| Slim Lambda | `docling-md-converter-slim`: arm64, 2048 MB, 900 s, 4 GB /tmp, image `docling-conversion-slim:v1`, `FORWARD_FUNCTION=docling-md-converter`. It has the SQS trigger (batch size 1, ReportBatchItemFailures) |
| Full Lambda | `docling-md-converter`: arm64, 10240 MB, 900 s, 4 GB /tmp, image `docling-conversion-image:v4` (repo also has v1-v3) |
| Shared env | `OUTPUT_BUCKET=docling-md-workspace-bucket`, `OUTPUT_PREFIX=""`, `MAX_RECEIVE_COUNT=3`, `RESULT_QUEUE_URL=.../docling-md-results` |
| Queues | `docling-md-queue` (visibility 5400 s, after 3 failed receives goes to `docling-md-queue-dlq`), `docling-md-results` |
| IAM role | `docling-md-converter-role` (both functions) |
| S3 notification | `docling-upload-bucket`, prefix `it-bot-temp-yrqyppvuby8lv1qq/`, sends to `docling-md-queue` (older direct-to-S3 path) |

```bash
./scripts/status.sh                          # Lambda state, queue + DLQ depth, 24 h errors, newest outputs
FUNCTION_NAME=docling-md-converter-slim ./scripts/status.sh
aws logs tail /aws/lambda/docling-md-converter-slim --follow   # or docling-md-converter

# Poison messages: inspect the DLQ, then send them back for another try
aws sqs receive-message --queue-url https://sqs.us-east-1.amazonaws.com/727646498592/docling-md-queue-dlq --max-number-of-messages 10
aws sqs start-message-move-task --source-arn arn:aws:sqs:us-east-1:727646498592:docling-md-queue-dlq
```

## Deploy

`app/` changes go to **both** images. Run the tests first. Bump the tag; the images are arm64
(`PLATFORM=linux/arm64` is the default). Docker must be running. `FUNCTION_NAME` also updates the function.

```bash
# full (Dockerfile, requirements.txt)
TAG=v5 FUNCTION_NAME=docling-md-converter ./scripts/push_to_ecr.sh
# slim (Dockerfile.slim, requirements-slim.txt)
DOCKERFILE=Dockerfile.slim REPO=docling-conversion-slim TAG=v2 FUNCTION_NAME=docling-md-converter-slim ./scripts/push_to_ecr.sh
```

Check the current tag with `aws lambda get-function --function-name <fn> --query Code.ImageUri`.
Keep `requirements-slim.txt` on the same versions as `requirements.txt`. `rapidocr` is pinned to 3.9.2
because 3.10.0 breaks docling 2.133.0's model download.

## Local testing & tests

Docker only: LocalStack provides S3 and SQS, `sqs-poller` stands in for the event source mapping, and
the Lambda runs under the Runtime Interface Emulator.

```bash
docker compose up -d --build                 # first build ~5-10 min; later app/ edits rebuild one layer
./scripts/local_test.sh samples/sample.pdf   # upload -> S3 notification -> SQS -> Lambda -> S3
./scripts/invoke_direct.sh events/sqs_s3_notification.json
WORKSPACE=<test-slug> ./scripts/check_backend.sh samples/sample.pdf "What is Docling?"  # embed in llm-backend, check citation
docker compose logs -f docling-lambda sqs-poller
```

LocalStack only sends notifications for `uploads/` in `docling-input`. To test an uploader-style job,
send it to `http://localhost:4566/000000000000/docling-jobs` and read `docling-results`.

Tests (`tests/test_handler.py`) run inside the image against fake S3/SQS clients:

```bash
docker compose build docling-lambda
docker compose run --rm --no-deps -v ./tests:/var/task/tests --entrypoint sh docling-lambda \
  -c 'pip install -q --root-user-action=ignore --disable-pip-version-check pytest && python -m pytest tests -q -p no:cacheprovider'
```

## Supported formats & performance

Formats docling handles: PDF, DOCX, PPTX, XLSX, HTML, images (PNG/JPG/TIFF/...), Markdown, AsciiDoc,
CSV, LaTeX, EPUB, email and several XML schemas. Legacy `.doc/.ppt/.rtf` and audio/video need tools that
aren't installed (LibreOffice/Whisper), so those jobs fail.

Performance (measured locally, 8 vCPU arm64): office/HTML formats take milliseconds. PDFs take about 10 s per page with OCR and
table structure. With `OCR_MODE=auto` a born-digital 9-page PDF takes ~20-25 s instead of ~80-95 s. A single invocation
is capped at 15 min, so very long PDFs need splitting or another compute target.
