# Architecture

## Initial deployment
Start with one VPS or container host and a modular TypeScript application:
- Caddy (or equivalent) for TLS termination and reverse proxy.
- Next.js application for the homepage, upload flow, processing/result pages, and short API requests.
- PostgreSQL for evaluation records, job catalogue, scoring configuration, and structured results.
- A separate Node.js worker process for PDF processing and AI evaluation.
- Redis only if required by the selected queue library; document the choice and compatibility before implementation.
- S3-compatible object storage for uploaded PDFs, unless an explicitly secured persistent volume is chosen for the first deployment.

Use Docker Compose for local development and initial deployment. Keep database, queue, and storage credentials private and bind internal services to an internal network.

## Proposed stack
- Next.js App Router + TypeScript strict mode
- Tailwind CSS + shadcn/ui
- Node.js worker (TypeScript)
- PostgreSQL
- Drizzle ORM and migrations
- Zod for request and response validation
- A maintained Node-compatible PDF extraction library (evaluate PDF.js and alternatives)
- BullMQ + Redis for background jobs, subject to compatibility review
- OpenAI or Anthropic API behind a provider adapter
- S3-compatible object storage
- Docker Compose and Caddy

No Python services.

## Main modules
- `uploads`: multipart upload, file validation, temporary/private storage.
- `documents`: PDF parsing, extraction diagnostics, normalized resume representation.
- `job-catalogue`: title search, synonyms, role profiles.
- `evaluations`: lifecycle, public IDs, status/result retrieval.
- `jobs`: background queue, retries, timeouts, idempotency, stale-job recovery.
- `ai`: provider adapter, prompt templates, structured output validation.
- `rubrics`: versioned criteria for the seven dimensions.
- `scoring`: deterministic category validation and weighted overall score.
- `retention`: expiry, source-document deletion, result lifecycle.
- `observability`: safe logs, metrics, health checks, AI cost telemetry.

## Request and processing flow
1. Browser posts PDF + selected job ID to the evaluation endpoint.
2. API validates file content/signature, size, page count, readability, and job ID.
3. API creates an evaluation with `pending` status, a cryptographically random public ID, and expiry metadata.
4. API stores the PDF in private object storage and records an opaque storage key.
5. API enqueues an idempotent evaluation job and returns the public URL.
6. Worker claims the job and changes status to `processing`.
7. Worker extracts PDF text and document diagnostics, then normalizes resume sections into a typed structure.
8. Worker loads the selected job profile and active rubric versions.
9. Worker runs the seven evaluators, validates outputs, and retries only bounded transient/model-format failures.
10. Scoring code validates all category scores and computes the overall score using configured weights.
11. Worker stores the structured result and model/rubric metadata, marks the evaluation `completed`, and deletes the source PDF according to the approved policy.
12. Browser polls status; on completion it fetches and renders the result at the same URL.

## Application boundaries
- Web process handles short requests only; no long-running AI calls in upload handlers.
- Worker owns document extraction and AI orchestration.
- AI providers are accessed server-side through a small adapter.
- Browser receives only data needed to render the report, never storage keys, secrets, raw prompts, or internal errors.
- Public IDs are bearer capabilities: anyone possessing one may view the result until expiry. IDs must have high entropy and endpoints must be rate-limited.

## Content and presentation
Keep user-facing copy in content modules (for example `src/content/site.ts`, `src/content/evaluation.ts`, and `src/content/errors.ts`). Components own layout, styles, and interaction, not marketing claims or long user-facing messages.

## Background work
Use explicit job states, bounded retries, timeouts, idempotency, and safe error codes. Do not enqueue duplicate work for the same evaluation. A worker restart must not leave evaluations permanently processing; implement stale-job recovery.

## Operational requirements
- Health endpoints for web, database, and worker/queue.
- Structured logs with internal evaluation ID or a non-sensitive correlation ID only; do not log resume text or personal details.
- Track provider/model, token usage, duration, retry count, and cost without recording sensitive prompt content.
- Configurable worker concurrency and global rate limits.
- Graceful shutdown and job recovery.
