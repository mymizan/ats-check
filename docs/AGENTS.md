# Instructions for AI Development Agents

## Source of truth
Read these documents before implementation:
- `docs/PRD.md`
- `docs/PRODUCT_SPEC.md`
- `docs/ARCHITECTURE.md`
- `docs/DATA_MODEL.md`
- `docs/DESIGN_SYSTEM.md`
- `docs/BUILD_PLAN.md`
- `docs/SECURITY.md`
- `docs/OPEN_DECISIONS.md`

## Non-negotiable product constraints
- Public, free service. No login, signup, accounts, profiles, subscriptions, payments, or premium gates.
- Users upload a PDF and must select a target job title from autocomplete.
- Use Node.js and TypeScript for backend and worker services. Do not introduce Python.
- Flow: homepage → submit → unique evaluation URL → processing → results on the same URL.
- Results contain an overall score and seven evaluation dimensions.
- Do not implement alternative job recommendations or resume rewriting.
- Do not copy Toptal branding, logos, exact page assets, or proprietary content.

## Engineering constraints
- Prefer a modular monolith plus separate worker over microservices.
- Keep AI evaluation independent from the HTTP request lifecycle.
- Use strict schemas at API and model boundaries.
- Keep scoring weights and rubrics versioned and configurable.
- Do not publish partial evaluations as completed.
- Keep personal resume data out of normal logs.
- Use unguessable public IDs and document that result URLs are shareable bearer links.
- Implement rate limits, quotas, upload limits, and retention controls.
- Add tests in each phase and run required checks before reporting completion.

## Workflow
1. Read the relevant docs and current code before changing anything.
2. Implement only the requested build-plan phase.
3. Avoid unrelated refactors and speculative features.
4. Run lint, type checks, tests, and production build as applicable.
5. Report changed files, commands run, actual outcomes, unresolved decisions, and known limitations.
6. Stop after the phase for review.
