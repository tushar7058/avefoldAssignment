# Implementation Plan

Implement in phases. Do not generate the entire project in one pass. After each phase, summarize changes and wait for approval.

## Phase 0 — Inspect and plan

- Read all project documentation.
- Inspect the current folder.
- Confirm the final single-file constraint.
- Identify any missing real contact URLs and leave those links out until supplied.

**Done when:** Codex explains the requirements and confirms the implementation approach without creating unnecessary files.

## Phase 1 — Semantic page structure

- Create `index.html`.
- Add semantic header, main, profile, projects, contact, and footer sections.
- Add approved profile content from `PROFILE_CONTENT.md`.
- Add the three skill chips.
- Add three project cards and their detail content.
- Use an initials avatar.

**Done when:** All required content exists and the page is structurally sound.

## Phase 2 — Visual design and responsive layout

- Implement design tokens and both theme palettes.
- Style profile, skills, projects, contact, and footer.
- Add mobile-first breakpoints.
- Check narrow viewport layout and avoid horizontal scrolling.
- Add focus-visible and reduced-motion styles.

**Done when:** The page looks polished at mobile and desktop widths.

## Phase 3 — Theme toggle

- Implement accessible light/dark toggle.
- Persist selection using LocalStorage.
- Respect system theme when no saved preference exists.
- Ensure all page elements use theme tokens.
- Handle storage errors safely.

**Done when:** Theme switches without reload and persists after refresh.

## Phase 4 — Additional feature: project details

- Implement accessible project detail dialogs or expandable panels.
- Ensure each card opens the correct content.
- Implement close button and Escape behavior.
- Verify keyboard access and focus behavior.

**Done when:** All three project details interactions work.

## Phase 5 — Content and polish review

- Verify all candidate content against `PROFILE_CONTENT.md`.
- Remove visible placeholder contact links.
- Refine spacing, typography, card alignment, and button states.
- Remove dead styles and unused JavaScript.
- Check both themes.

**Done when:** The page is concise, accurate, consistent, and professional.

## Phase 6 — Test and troubleshoot

- Follow `TEST_PLAN.md`.
- Run any feasible static checks.
- Open the page in a browser and manually test all interactions.
- Fix issues found.
- Report exactly which tests were run and which remain manual.

**Done when:** All critical checks pass and remaining limitations are disclosed.

## Phase 7 — Final handoff

- Confirm only `index.html` is required as the webpage deliverable.
- Provide instructions to open it.
- Provide a concise feature and test summary.
- Remind the candidate to capture their own genuine Codex screenshot with device date/time visible.
- Do not fabricate submission evidence.
