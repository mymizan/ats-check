# Product Requirements Document — Resume Evaluator

## 1. Product summary
A free, public AI-powered resume evaluation service. Visitors upload a PDF resume, select a target job title from an autocomplete catalogue, and receive a detailed evaluation at a unique URL.

The experience is inspired by the publicly visible Toptal Resume Evaluator report. The product must use its own name, branding, copy, and implementation. The reference report does not reveal Toptal's internal prompts, scoring weights, datasets, or proprietary methodology.

## 2. Problem and opportunity
Candidates often cannot tell whether their resume communicates relevant experience for a specific role. Generic grammar checkers do not assess role fit, achievement quality, ATS-readiness, or whether the resume provides evidence for the skills a target role expects.

The product should turn a resume and a target job title into a structured, explainable assessment with practical improvement recommendations.

## 3. Goals
- Make resume evaluation available without registration or login.
- Evaluate the resume against a user-selected target job title.
- Present an overall score and seven category scores.
- Explain findings using evidence extracted from the submitted resume.
- Give concrete, truthful recommendations.
- Keep the product and operational footprint simple.

## 4. Non-goals
- Accounts, profiles, authentication, or user dashboards.
- Subscriptions, payments, premium tiers, or locked results.
- Alternative job recommendations.
- Resume rewriting or cover-letter generation.
- Job search, application tracking, or recruiter workflows.
- An admin portal in the initial release.

## 5. Users and primary journey
1. A visitor opens the homepage.
2. The visitor uploads a PDF resume.
3. The visitor searches for and selects a target job title from autocomplete.
4. The visitor submits the form.
5. The system creates an evaluation and redirects to a unique, unguessable URL.
6. The visitor sees a processing state while background work runs.
7. The same URL displays the completed report, including after refresh or later revisit, until the evaluation expires.

## 6. Homepage requirements
- Minimal header containing a service logo and title.
- Short explanation of the service.
- PDF upload control with drag-and-drop and file-picker support.
- Required target-job autocomplete backed by a central catalogue.
- Submit button disabled until a valid PDF and a catalogue job selection exist.
- Clear validation, upload, and service-error messages.
- Simple footer with logo, service name, and copyright.
- No login, signup, account, pricing, or subscription navigation.

## 7. Target job selection
- A target job title is required; do not infer it as a substitute.
- Suggestions are retrieved from the backend as the user types.
- The user must select a catalogue entry; arbitrary free text is not accepted in v1.
- Persist the selected job ID and a snapshot of its display title with the evaluation.
- The catalogue source, licensing, coverage, and update process are open decisions in `OPEN_DECISIONS.md`.

## 8. Processing experience
- Evaluation runs asynchronously, never inside the upload HTTP request.
- Show the filename, selected job title, processing state, and a clear waiting message.
- Poll a status endpoint at a bounded interval, using backoff where appropriate.
- On completion, render results on the same URL without manual resubmission.
- Refresh and direct URL revisit preserve the correct state.
- Failure, not-found, and expired states are understandable and do not expose internals.
- Do not show a fabricated percentage progress indicator if the backend cannot measure progress reliably.

## 9. Results page
Use the Toptal report's broad information hierarchy as inspiration:
1. Heading such as **Your Resume Score is Here**.
2. Overall score and a prominent score graphic on the right at desktop widths.
3. Target job title and limited evaluation context.
4. Seven evaluation categories with individual scores.
5. Detailed findings and actionable recommendations within each category.
6. Keyword analysis with missing relevant keywords, importance, rationale, and example phrasing.
7. Simple branded footer.

All evaluation content is available to every visitor. There are no premium gates, alternative-role recommendations, or resume-rewriting sections.

## 10. Seven evaluation dimensions

### 10.1 Keyword Analysis
Assess relevant role keywords that are present, absent, or represented by semantic equivalents. Identify missing terms, explain their relevance and importance, and provide example phrasing. Do not encourage keyword stuffing or insertion of skills the candidate does not possess.

### 10.2 Target Job Fit
Assess alignment between demonstrated experience and the selected role: responsibilities, skills, domain, seniority, and relevant accomplishments. Semantic evidence matters more than raw keyword frequency.

### 10.3 Achievements and Impact
Assess specificity, ownership, measurable outcomes, and business impact. Distinguish routine duties from accomplishments. Do not invent metrics or outcomes.

### 10.4 Formatting and ATS Readiness
Assess PDF text extraction, reading order, section structure, tables and columns, headers and footers, contact-information accessibility, and machine readability. Combine programmatic document inspection with AI interpretation.

### 10.5 Language and Communication
Assess grammar, spelling, clarity, concision, professional tone, repetition, action-verb usage, and sentence quality.

### 10.6 Personal and Professional Data
Assess completeness and consistency of relevant contact, education, employment, and professional details. Do not penalize optional or culturally/contextually variable information as universally mandatory.

### 10.7 Background and Expertise
Assess evidence of relevant domain knowledge, tools, technologies, professional specialization, and depth of experience in relation to the target role.

Each dimension requires a versioned rubric and structured output. Scores must be supported by resume evidence and must not reward unsupported keyword stuffing or fabricated claims.

## 11. Scoring requirements
- Each category score uses a documented 0–100 scale.
- The overall score is computed by application code using centrally configured category weights.
- Weights and rubric versions are persisted with each evaluation.
- Category weights must total 100%; final weights are an open decision and must not be guessed by an implementation agent.
- Do not publish incomplete evaluations as completed.
- Explain the result as an AI-assisted assessment, not an objective hiring probability or guarantee of interview success.

## 12. Privacy and retention
Resumes contain personal information. The service must clearly disclose that anyone with the unique result link may view the evaluation. Source files and derived personal data need a documented retention and deletion policy before production launch. Do not log resume text, contact details, or full model prompts containing personal data.

## 13. Success criteria
- A visitor can complete an evaluation without an account.
- A valid PDF and selected job title create one unique evaluation.
- Processing is asynchronous and recoverable after refresh.
- The completed result includes an overall score and all seven categories.
- Findings are tied to extracted resume evidence.
- Invalid, corrupt, oversized, or unsupported files fail safely.
- Public endpoints are rate-limited and resource-bounded.
- No authentication, subscription, or premium-feature code exists.

## 14. Open questions
See `OPEN_DECISIONS.md` for unresolved brand, catalogue, scoring, AI provider, file limits, retention, and operational choices.
