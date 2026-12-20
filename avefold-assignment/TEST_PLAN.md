# Test Plan

## Test environment

Test in a current desktop browser. Use browser developer tools to inspect at least one narrow mobile viewport and one desktop viewport. Record the actual browser and viewport used.

## Functional tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Open `index.html` | Page loads without a blank screen. |
| T02 | Inspect profile | Name, role, and three skills are visible. |
| T03 | Toggle light to dark | Theme changes without page reload. |
| T04 | Toggle dark to light | Theme changes back correctly. |
| T05 | Reload after selecting dark | Dark theme is restored. |
| T06 | Clear saved preference and reload | System/default theme is applied. |
| T07 | Open first project details | Correct first project details appear. |
| T08 | Open second project details | Correct second project details appear. |
| T09 | Open third project details | Correct third project details appear. |
| T10 | Close project details | Dialog/panel closes. |
| T11 | Press Escape in dialog | Dialog closes when supported by implementation. |
| T12 | Navigate with keyboard | All interactive controls can be reached and used. |

## Responsive tests

| ID | Viewport class | Expected result |
|---|---|---|
| R01 | Small mobile, approximately 320–375px wide | Content fits; no horizontal scrolling. |
| R02 | Large mobile, approximately 390–430px wide | Cards and text remain readable. |
| R03 | Tablet, approximately 768px wide | Layout adapts without awkward gaps. |
| R04 | Desktop, approximately 1280px wide | Content is centered and balanced. |

## Accessibility and quality checks

- All buttons have accessible names.
- Focus indicator is visible.
- Text contrast is readable in both themes.
- Heading order is logical.
- Project details have an accessible title.
- Reduced-motion preference is respected.
- No dead buttons or fake links.
- No console errors during normal use.
- No visible placeholder contact URLs.
- No horizontal overflow.

## Test reporting format

Codex must report:
- Test ID.
- Pass / Fail / Not run.
- How it was tested.
- Any issue found.
- Fix applied, if any.

Do not mark manual browser tests as passed based only on code inspection.
