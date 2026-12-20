# Design Specification

## Design direction

Create a polished, minimal developer portfolio with a strong professional feel. It should look intentionally designed, not like a generic default HTML card.

## Layout

1. **Top bar**
   - Small wordmark such as `TK`.
   - Compact theme toggle aligned to the right.
   - Avoid a large navigation menu.

2. **Hero/profile**
   - Initials avatar (`TK`) in a circular or softly rounded shape.
   - Candidate name as the strongest heading.
   - Professional role directly below.
   - Two-sentence maximum introduction.
   - Three skill chips: Python, FastAPI, Generative AI & LLMs.

3. **Selected projects**
   - Three balanced project cards.
   - Each card has a project title, concise description, technology tags, and “View details” action.
   - Details open in an accessible dialog or expandable panel.

4. **Contact**
   - Display only valid supplied contact links.
   - Use clear text labels, not icon-only links.

5. **Footer**
   - Minimal copyright line with current candidate name.
   - Do not add a hard-coded year if avoidable; JavaScript may populate it, or omit the year.

## Visual system

Use CSS custom properties for:
- Page background.
- Surface/card background.
- Primary text.
- Muted text.
- Border.
- Accent.
- Focus ring.
- Shadow.

Suggested palette:
- Light background: warm off-white or very light neutral.
- Light surface: white.
- Dark background: deep charcoal/navy.
- Dark surface: slightly lighter charcoal/navy.
- Accent: restrained blue or indigo.

Use system fonts. Keep contrast high in both themes.

## Responsive behavior

- Mobile-first CSS.
- Use a centered content container with a sensible maximum width.
- Project cards should stack on narrow screens and use a two- or three-column layout when space permits.
- Avoid fixed widths that cause overflow.
- Use fluid padding and responsive font sizes where useful.
- Ensure touch targets are comfortably sized.

## Interaction and motion

- Theme toggle should have a clear label and state.
- Buttons should have hover, active, and keyboard focus states.
- Use subtle transitions only.
- Respect `prefers-reduced-motion: reduce`.
- Dialog/expanded details must be easy to close.

## Avoid

- Excessive gradients, neon colors, glassmorphism, or large decorative blobs.
- Overly dense text.
- Fake charts, fake testimonials, fake social proof, or invented metrics.
- Decorative controls that do nothing.
- Emoji as a substitute for interface icons.
