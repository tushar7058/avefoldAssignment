# Technical Specification

## Delivery constraint

The final deliverable must be one `index.html` file containing:
- Semantic HTML.
- Embedded CSS in `<style>`.
- Embedded vanilla JavaScript in `<script>`.

No build step or package installation should be required.

## HTML

Use semantic landmarks where appropriate:
- `header`
- `main`
- `section`
- `article`
- `footer`

Use a logical heading hierarchy. Buttons must be actual `<button>` elements. External links, if any, must have valid destinations and appropriate `rel` attributes when opening a new tab.

## CSS

- Use CSS custom properties for theme tokens.
- Use mobile-first responsive styling.
- Use Flexbox and/or Grid.
- Include visible `:focus-visible` styles.
- Avoid fixed heights for content sections.
- Prevent horizontal overflow.
- Include a reduced-motion media query.

## Theme behavior

- Use a button with an accessible name, e.g. “Switch to dark mode” / “Switch to light mode”.
- Store the chosen theme in LocalStorage under a clear key such as `profile-theme`.
- On startup, read the saved value safely.
- If no saved preference exists, optionally respect `prefers-color-scheme`.
- If LocalStorage access throws, the page must still work for the current session.
- Update the button label and `aria-pressed` or equivalent state consistently.
- Do not flash an unreadable theme during initialization.

## Project details behavior

Preferred implementation: native `<dialog>` where supported, with a sensible accessible fallback if needed.

Requirements:
- Each project opens its own correct detail content.
- Dialog has an accessible title.
- Close button works.
- Escape closes the dialog when using native dialog behavior.
- Focus is handled sensibly.
- Do not insert untrusted content through `innerHTML`; use static markup or safe text updates.

## JavaScript quality

- Use small, clearly named functions.
- Avoid inline event-handler attributes.
- Avoid unnecessary global variables.
- Handle missing DOM elements defensively where appropriate.
- Keep project data and UI behavior understandable.
- Do not add libraries for simple interactions.

## Browser compatibility

Target current versions of Chrome, Safari, Firefox, and Edge. Prefer broadly supported platform features and test in the browser available to the candidate.
