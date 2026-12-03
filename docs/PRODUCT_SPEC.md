# Product Specification

## Product summary
A no-account, free resume evaluation application. A visitor submits a PDF resume and a required target job title, then receives a detailed evaluation through a unique public URL.

## Primary user journeys
1. Visitor opens the homepage.
2. Visitor uploads a PDF resume.
3. Visitor searches for and selects a target job title from autocomplete.
4. Visitor submits the form and receives a unique evaluation URL.
5. Visitor waits on the processing page while evaluation runs asynchronously.
6. The same route updates to show the completed report.
7. Visitor can refresh or revisit the unique URL to see the persisted status/result until expiry.

## Initial release scope
- Minimal branded homepage with header, resume upload, target-job autocomplete, CTA, and footer.
- PDF-only upload and server-side validation.
- Central job-title catalogue and search endpoint.
- Unique, cryptographically random evaluation IDs.
- Background evaluation worker and status tracking.
- Seven independent evaluation dimensions.
- Configurable scoring and overall-score aggregation.
- Results page with overall score graphic and detailed categories.
- Public URL access with unguessable identifiers and documented expiry.
- Privacy-conscious storage, deletion, rate limits, and operational logging.
- Responsive desktop, tablet, and mobile experience.

## Explicitly out of scope
- Signup, login, authentication, user accounts, or profiles.
- Billing, pricing plans, subscriptions, or premium content.
- Alternative job recommendations.
- Resume rewriting or document generation.
- Cover letters, job search, or application tracking.
- User dashboard, saved resume history, or admin portal.
- Copying Toptal branding, copy, or assets.

## Functional behavior

### Homepage
- Accept PDF only.
- Provide drag-and-drop and browse controls.
- Display selected filename and file validation status.
- Require a job-title selection from catalogue results.
- Support keyboard-accessible autocomplete, loading, no-results, and error states.
- Disable submission until both required inputs are valid.

### Evaluation creation
- Validate the PDF signature/content, size, page count, and readability server-side.
- Validate that the selected job ID exists and is active.
- Create one evaluation record and enqueue one idempotent job.
- Return the public evaluation URL only after durable creation/queue acceptance.

### Processing
- Use explicit states: pending, processing, completed, failed, expired.
- Do not perform long-running AI work in the upload request.
- Recover stale jobs after worker restart.
- Do not expose internal error details.

### Results
- Render persisted results; page load must never rerun the AI evaluation.
- Show overall score, score graphic, target role, and all seven categories.
- Each category includes score, summary, evidence-backed findings, and recommendations.
- Keyword Analysis includes matched terms, semantic matches, missing terms, importance, rationale, and examples.
- Show failed, expired, and not-found states.

## Product principles
- Simple visitor experience; complexity belongs behind the scenes.
- Node.js and TypeScript throughout; no Python service.
- One modular application plus a separate worker, not premature microservices.
- Evidence-based AI feedback and deterministic score aggregation.
- Never fabricate experience, metrics, skills, or resume evidence.
- Fail safely when PDF extraction or model evaluation is unreliable.
- No UI control should pretend to work when the underlying behavior is not implemented.
