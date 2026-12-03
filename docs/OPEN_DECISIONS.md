# Open Product and Technical Decisions

This file records decisions that have not yet been confirmed. AI coding agents must not silently invent answers.

## Product and brand
- Product/service name: pending.
- Logo and final brand colors: pending.
- Exact homepage copy: pending.
- Privacy policy and public-facing retention wording: pending.

## Job-title catalogue
- Initial catalogue source: pending.
- Whether to use a public occupational taxonomy, curated dataset, or a combination: pending.
- Initial job-family coverage and update process: pending.
- Catalogue licensing and attribution requirements must be checked before importing external data.

## Evaluation methodology
- Exact rubric criteria for each of the seven categories: requires detailed design.
- Criterion-level scoring scales and anchors: pending.
- Category weights for the overall score: pending; must total 100%.
- Handling of resumes with insufficient evidence: pending.
- Treatment of career changers, gaps, and nontraditional backgrounds: pending.
- Keyword importance methodology and reference source: pending.
- Confidence/quality indicators for low-quality PDF extraction: pending.
- Human benchmark set and review process: pending.

## AI provider and model
- Provider: OpenAI or Anthropic; pending.
- Exact model(s): pending.
- Structured-output mechanism: pending.
- Per-evaluation cost ceiling: pending.
- Model fallback policy: pending.
- Data-processing/privacy settings with the chosen provider must be reviewed.

## Upload, storage, and retention
- Maximum PDF size: pending.
- Maximum page count: pending.
- Whether encrypted PDFs are rejected or supported: pending.
- Object-storage provider: pending.
- Source PDF retention period: pending.
- Result record/public URL expiry: pending.
- Manual result deletion is not in current scope; reconsider only if requested.

## Operations
- Hosting provider and deployment target: pending.
- Queue library and Redis deployment: confirm current compatibility before selection.
- Rate limits and quotas: pending.
- Status polling interval/backoff: pending.
- Monitoring and alerting provider: pending.

## Rules for implementation agents
- Do not fabricate a decision.
- Prefer a clearly isolated configuration value or adapter when a decision blocks implementation.
- If an unresolved choice materially affects data schema, security, privacy, or cost, stop and report the decision rather than hardcoding an assumption.
