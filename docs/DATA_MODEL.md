# Data Model Outline

This is a conceptual outline, not a final migration. Confirm field types, indexes, constraints, and retention behavior before implementing schema changes.

## Core entities

### evaluations
- Internal primary key.
- `public_id`: cryptographically random, unique, high-entropy identifier used in the public URL.
- `status`: pending, processing, completed, failed, expired.
- Original filename and safe file metadata (size, page count, detected MIME type).
- Private object-storage key (never exposed to the browser).
- Selected job-title foreign key and snapshot display title.
- Overall score (nullable until completed).
- Structured evaluation result (JSONB or normalized related tables; decision pending).
- Safe error code/message (no stack traces or provider payloads).
- Provider/model metadata, rubric versions, scoring-configuration version.
- Created, updated, started, completed, and expiry timestamps.

### job_titles
- Internal primary key.
- Standardized title and normalized title.
- Alternative titles/synonyms.
- Role profile: skills, keywords, responsibilities, and seniority guidance.
- Source, source version, and licensing/attribution metadata where applicable.
- Active flag and timestamps.

### evaluation_rubrics
- Internal primary key.
- Category key.
- Rubric version.
- Criteria and criterion weights/anchors.
- Prompt/template version.
- Active flag and timestamps.

### scoring_configurations
- Internal primary key.
- Version.
- Seven category weights.
- Effective/created timestamps.
- Active flag.

### evaluation_jobs (if not fully managed by queue)
- Internal primary key.
- Evaluation foreign key.
- Job type/status.
- Attempts, max attempts, next retry time.
- Idempotency key.
- Safe failure details and timestamps.

## Evaluation result structure
Persist a complete, versioned JSON document containing:
- Schema version.
- Overall score and concise score explanation.
- Seven category objects, each with score, summary, criterion breakdown, findings, evidence references, severity, and recommendations.
- Keyword analysis: matched terms, semantic matches, missing relevant terms, importance, rationale, and example phrasing.
- Document diagnostics: extraction quality, page count, and reading-order/structure findings.
- Provider/model identifiers, prompt versions, rubric versions, scoring-configuration version, and evaluation timestamps.

Evidence should reference extracted text spans or section identifiers where practical. Avoid duplicating unnecessary sensitive text in the persisted report.

## Rules
- No users, organizations, memberships, subscriptions, or payment entities.
- Public ID must be generated with a cryptographically secure random generator and must not expose sequential database IDs.
- Add indexes for public ID, status, expiry, and job-title lookup.
- Keep object-storage keys private.
- Use explicit lifecycle states and timestamps.
- Persist rubric/scoring versions so historical reports remain interpretable.
- Apply retention to both source files and result records.
- Deletion must remove the source PDF and derived personal data according to the approved policy.

## Decisions pending
See `OPEN_DECISIONS.md` for catalogue source, retention, result expiry, scoring weights, and whether results are stored as JSONB or normalized tables.
