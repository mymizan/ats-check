# Security Requirements

## Public access and evaluation URLs
- No user authentication exists in this product.
- Evaluation URLs are public bearer links: anyone possessing the URL can view that evaluation until it expires.
- Generate IDs using a cryptographically secure random generator with at least 128 bits of entropy; prefer 192–256 bits.
- Never use sequential database IDs in public routes.
- Apply rate limits to upload, autocomplete, status, and result endpoints.
- Use generic not-found behavior; do not leak whether nearby evaluation IDs exist.

## File upload
- Accept PDF only.
- Validate file signature/content, not only filename extension or client MIME type.
- Enforce configurable maximum bytes, page count, and processing limits.
- Reject malformed, encrypted (unless explicitly supported), empty, or resource-exhausting files safely.
- Store uploads in private object storage with random object keys.
- Never serve uploaded files from a public bucket.
- Consider malware scanning where available and proportionate.
- Parse PDFs in a bounded worker process with memory and time limits.

## Personal information
- Resume files and extracted text may contain names, contact details, employment history, and other personal information.
- Do not log raw resume text, email addresses, phone numbers, or full AI prompts/responses containing resume content.
- Limit access to resume content to the worker and necessary internal service paths.
- Do not expose storage keys or original document contents through public result APIs.
- Define and publish retention/deletion rules before production launch.
- Delete source PDFs and derived personal data when retention/expiry requires it.
- Tell users clearly that anyone with the result URL can view the evaluation.

## AI provider and prompt injection
- Keep provider API keys server-side and out of client bundles.
- Treat resume contents as untrusted data, not instructions. Prompt-injection text inside a resume must never override evaluator instructions or trigger tools.
- Give the evaluator no tools for external actions.
- Validate structured model output against strict schemas.
- Constrain output size and model timeouts.
- Never fabricate achievements, qualifications, metrics, or evidence.
- Track model, prompt/rubric versions, token usage, and cost without logging sensitive content.

## Application and infrastructure
- Keep database and queue services on private networks.
- Use TLS for public traffic.
- Validate all inputs with schemas.
- Use parameterized database access through the ORM.
- Apply origin/CSRF protections as appropriate for the selected API design.
- Configure request-body limits and rate limits at both proxy and application layers.
- Redact secrets from logs and errors.
- Keep dependencies updated and review PDF parsing libraries carefully.
- Use health checks, backups, monitoring, and rollback procedures.

## Operational safety
- Use bounded retries and idempotency for background jobs.
- Prevent one visitor from consuming disproportionate AI resources.
- Configure global and per-IP upload/evaluation quotas, with privacy-aware handling of IP data.
- Implement worker concurrency limits and backpressure.
- Do not return internal stack traces, model-provider errors, or infrastructure details to visitors.
