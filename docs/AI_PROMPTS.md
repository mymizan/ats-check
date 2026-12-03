# AI Coding Agent Prompts

Use one prompt at a time. Read `AGENTS.md` and the relevant docs before making changes. Review the diff and test output before moving to the next phase.

## Prompt A — Initialize the project
Read `docs/AGENTS.md`, `docs/ARCHITECTURE.md`, and Phase 1 of `docs/BUILD_PLAN.md`. Implement Phase 1 only. Set up Next.js App Router, strict TypeScript, Tailwind, shadcn/ui, Drizzle, PostgreSQL, environment validation, tests, and Docker Compose. Use Node.js for all services. Do not add authentication. Add a working database health check, migrations, and documented local setup. Run lint, type checks, tests, and production build. Report exact results and stop.

## Prompt B — Build the homepage and job-title autocomplete
Implement Phase 2 only. Read `docs/PRODUCT_SPEC.md` and `docs/DESIGN_SYSTEM.md`. Build the public homepage with original branding placeholders, header, footer, PDF upload, required target-job autocomplete, and responsive behavior. Use a backend catalogue endpoint and seeded development data; do not hardcode options in the component. Do not add login, account, payment, or premium UI. Ensure validation and keyboard interactions work. Run checks and stop.

## Prompt C — Implement evaluation lifecycle and PDF processing
Implement Phase 3 only. Read `docs/ARCHITECTURE.md`, `docs/DATA_MODEL.md`, and `docs/SECURITY.md`. Add PDF validation, private storage, secure public evaluation IDs, database persistence, background queue/worker, processing states, and status API. Do not run AI evaluations yet beyond a deterministic test worker. Add stale-job recovery and idempotency. Test corrupt/oversized/unsupported PDFs, refresh behavior, and direct URL access. Run checks and stop.

## Prompt D — Implement one evaluator end to end
Before implementing all seven dimensions, implement one complete evaluator (Keyword Analysis) end to end using a versioned rubric, typed input/output, provider adapter, structured output validation, evidence references, and safe error handling. Read `docs/AI_PROMPTS.md`, `docs/DATA_MODEL.md`, and `docs/OPEN_DECISIONS.md`. Do not invent scoring weights or catalogue sources. Use an explicit adapter/configuration placeholder for unresolved decisions and report them. Run benchmark tests and stop for review.

## Prompt E — Implement the remaining evaluation dimensions and scoring
Implement Phase 4 only after the first evaluator is reviewed. Add the remaining six independent evaluators, deterministic weighted aggregation, versioned rubrics, complete-result validation, cost tracking, bounded retries, and regression tests. Do not publish incomplete results. Do not invent resume evidence, metrics, or qualifications.

## Prompt F — Build the results page
Implement Phase 5 only. Read `docs/PRODUCT_SPEC.md` and `docs/DESIGN_SYSTEM.md`. Build the overall score section with right-side graphic on desktop, seven evaluation sections, detailed evidence/recommendations, and keyword analysis. Render persisted evaluation data only. Include loading, failed, expired, and not-found states. Do not add alternative roles or resume rewriting.

## Prompt G — Review the current phase
Review the current phase against acceptance criteria in `docs/BUILD_PLAN.md`. Inspect the diff for security, PDF handling, privacy, accessibility, error handling, dependency health, and unnecessary complexity. Run lint, type checks, tests, and production build. Fix current-phase issues only, report actual command results, and do not start the next phase.
