# Resume Evaluator — Documentation Pack

This documentation defines the initial product and engineering requirements for a free, public AI-powered resume evaluation service.

## Read first
1. `docs/PRD.md` — product goals, scope, users, and success criteria.
2. `docs/PRODUCT_SPEC.md` — user journeys and functional behavior.
3. `docs/OPEN_DECISIONS.md` — decisions that must not be silently guessed.
4. `docs/AGENTS.md` — instructions for AI coding agents.
5. `docs/BUILD_PLAN.md` — phased implementation plan.

## Supporting documents
- `docs/ARCHITECTURE.md` — application and background processing architecture.
- `docs/DATA_MODEL.md` — conceptual data entities and persistence rules.
- `docs/DESIGN_SYSTEM.md` — UI structure and visual direction.
- `docs/AI_PROMPTS.md` — sequential prompts for Muse/AI coding agents.
- `docs/SECURITY.md` — upload, privacy, public-link, and AI security requirements.

## Product constraints
- No login, signup, accounts, subscriptions, payments, or premium features.
- Users upload a PDF and select a required target job title from autocomplete.
- Evaluation runs asynchronously and is displayed at the same unique URL.
- Results include an overall score and seven evaluation categories.
- No alternative job recommendations or resume rewriting in the initial release.
- Backend and worker services use Node.js and TypeScript. No Python services.

The Toptal Resume Evaluator is a reference for information hierarchy and report experience only. This project must use original branding and must not claim to reproduce Toptal's internal evaluation methodology.
