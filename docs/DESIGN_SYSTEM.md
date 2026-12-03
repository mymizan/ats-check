# Resume Evaluator — UI Design System

## Brand direction
Create a clean, trustworthy, professional resume-assessment experience. The interface should feel focused and editorial rather than like a complex SaaS dashboard. Use original product branding; do not copy Toptal's logo, exact artwork, or proprietary assets.

Use a light theme initially. Prioritize readability, clear hierarchy, and confidence in the report.

## Color tokens
Brand identity is not finalized. Use semantic tokens and keep the palette easy to replace when the product name and visual identity are selected.

### Suggested neutral foundation
- Background: `#F8FAFC`
- Surface/card: `#FFFFFF`
- Main text: `#0F172A`
- Secondary text: `#475569`
- Muted text: `#64748B`
- Border: `#E2E8F0`
- Muted surface: `#F1F5F9`

### Semantic colors
- Primary: configurable brand color; do not hardcode throughout components.
- Success: `#16A34A`
- Warning: `#D97706`
- Error: `#DC2626`
- Informational: `#2563EB`

Score colors must not imply a validated hiring probability. Always show numeric labels; never rely on color alone.

## Page structure

### Homepage
- Compact header with logo and service name.
- Clear hero heading and short explanation.
- Upload area as the primary visual action.
- Required target-job autocomplete adjacent to or directly below upload, depending on responsive layout.
- One clear primary CTA.
- Brief privacy note explaining link-based result access and retention once finalized.
- Simple footer with logo, service name, and copyright.

### Processing page
- Calm, focused waiting state.
- Filename and selected target title.
- Accessible processing indicator.
- No fabricated percentage progress if the backend cannot measure it.
- Clear failure and expiry guidance.

### Results page
- Overall score section with headline and prominent gauge.
- On desktop, score graphic positioned to the right of the heading/summary area, following the reference report's hierarchy.
- Seven evaluation categories in a readable list/card layout.
- Each category displays score, explanation, evidence, and recommendations.
- Keyword findings show missing terms, importance, and example phrasing.
- Responsive stacked layout on mobile.

## Component styling
- Use Tailwind CSS and shadcn/ui.
- Define semantic CSS variables centrally.
- Buttons: clear primary action and visible disabled/loading states.
- Cards: white surface, restrained border, subtle shadow only where useful.
- Inputs: strong focus ring and readable validation.
- Autocomplete: keyboard-accessible combobox with loading, no-results, and error states.
- Upload control: drag/drop state, selected filename, and validation state.
- Score gauge: accessible text equivalent and reduced-motion support.
- Expandable category detail: keyboard-accessible disclosure pattern.

## Visual guidelines
- Prefer whitespace and typography over decorative gradients.
- Avoid unnecessary dashboard navigation, heavy charts, glassmorphism, and excessive shadows.
- Keep headings and report data visually distinct.
- Ensure keyboard focus, hover, disabled, loading, empty, and error states are styled.
- Meet WCAG AA contrast requirements where practical.
- Check mobile, tablet, and desktop layouts.
- Do not invent product capabilities or show unimplemented controls.
