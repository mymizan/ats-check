# Resume Evaluator Build Plan

## Guiding principles
- Build in small, reviewable phases.
- Use one repository and a modular application; do not introduce microservices prematurely.
- Use Node.js and TypeScript for all application and worker services.
- No authentication, user accounts, billing, or premium functionality.
- Use deterministic/mock AI output only for isolated UI development; production evaluation must use the configured provider.
- Stop after each phase for review.
- Do not claim tests passed unless they were run.

## Phase 1 — Project foundation
Set up Next.js App Router, strict TypeScript, Tailwind, shadcn/ui, Drizzle, PostgreSQL, environment validation, linting, tests, and Docker Compose. Add README local setup and health checks.

Acceptance criteria:
- Fresh checkout can be started from documented instructions.
- Database migrations run reproducibly.
- Environment variables are validated at startup.
- Lint, type checks, tests, and production build run.

## Phase 2 — Public homepage and job-title selection
Implement branded header/footer, upload form, PDF selection/drop zone, required job-title autocomplete, validation, and responsive layout. Populate a small, clearly identified development catalogue only until the real catalogue source is selected.

Acceptance criteria:
- No login/signup routes or UI.
- PDF is required and target job must be selected from suggestions.
- Autocomplete supports keyboard and screen-reader interaction.
- Form handles invalid file, empty search, loading, no-results, and API errors.
- Arbitrary free-text job titles are not accepted.

## Phase 3 — Evaluation lifecycle and document processing
Implement evaluation schema, secure public ID generation, upload endpoint, private file storage, PDF validation/extraction, job creation, queue, worker skeleton, status endpoint, and processing page.

Acceptance criteria:
- Upload returns a unique evaluation URL.
- Worker runs independently from the HTTP request.
- Refresh/direct navigation preserves state.
- Duplicate requests/retries do not create duplicate jobs for one evaluation.
- Corrupt, empty, encrypted/unsupported, and oversized PDFs fail safely.
- Public IDs are not sequential or guessable.

## Phase 4 — Evaluation methodology and engine
Define typed resume representation, seven versioned rubrics, structured model outputs, schema validation, provider adapter, deterministic scoring, timeout/retry handling, and result persistence. Begin with one complete evaluator (Keyword Analysis) end-to-end before implementing all seven.

Acceptance criteria:
- All seven evaluators eventually return valid structured outputs.
- Each score has findings and supporting resume evidence.
- Overall score is calculated in code from configured weights.
- Missing/invalid categories prevent publication of a completed result.
- Model/provider and rubric versions are stored.
- Benchmark tests detect fabricated evidence and unsupported claims.

## Phase 5 — Results experience
Implement the results route, overall score graphic, category score list, detailed feedback, keyword analysis, and responsive layouts.

Acceptance criteria:
- Completed report renders from persisted data only; page load never reruns AI.
- All seven dimensions display scores, summaries, findings, and recommendations.
- Keyword analysis shows missing terms, importance, rationale, and examples.
- Results are accessible via the same URL after refresh.
- Failed, expired, and not-found states are clear.

## Phase 6 — Quality, security, and production readiness
Build a benchmark resume set, evaluation regression tests, abuse controls, rate limiting, retention/deletion jobs, observability, concurrency limits, and deployment/rollback instructions.

Acceptance criteria:
- Representative job families and PDF formats are tested.
- Score consistency and evidence grounding are reviewed by humans.
- Upload and evaluation endpoints have size, rate, and concurrency limits.
- Expiry/deletion behavior is tested.
- Sensitive resume text is absent from normal application logs.
- Worker restart and stale-job recovery are tested.
- Production deployment and rollback are documented.

## First milestone
Complete Phases 1–3, then implement one complete Keyword Analysis evaluation. This validates upload, parsing, queue, persistence, and public status flow before scaling to all seven dimensions.
