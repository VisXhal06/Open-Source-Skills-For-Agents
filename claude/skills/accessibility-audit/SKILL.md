---
name: accessibility-audit
description: Use when reviewing UI, components, or front-end code for WCAG 2.2 AA conformance, before a launch or redesign, after accessibility complaints, or when keyboard, focus, contrast, or screen reader issues appear.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Accessibility Audit

Find and prioritize barriers that stop people from using the product, mapped to WCAG 2.2 AA. Automated tools catch roughly a third of issues; the rest needs manual checks.

## When to suggest this skill proactively

- A PR adds custom widgets: menus, modals, tabs, comboboxes, date pickers, carousels.
- Code uses `div` or `span` with `onClick`, `tabindex` greater than 0, or `outline: none`.
- ARIA attributes appear on many elements, especially `role="button"` on non-buttons.
- Forms with placeholder-only labels, or error messages shown only in red.
- Animations, autoplay video, parallax, or drag-and-drop interactions.
- A launch, procurement review, or legal request mentions accessibility or conformance.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: which pages or flows, target standard (default WCAG 2.2 AA), platform (web, mobile web, native), deadline, and whether a conformance report is needed.
2. Pick the 3-5 critical user journeys (sign up, sign in, search, checkout, core task). Audit those first.
3. Run automated scans on each page state (default, error, open modal, logged in).
4. Run manual checks: keyboard-only pass, zoom and reflow, screen reader pass, contrast spot checks.
5. Review code for semantics and ARIA misuse.
6. Log each issue with criterion, severity, location, and fix.
7. Prioritize: blockers in critical journeys first, then systemic fixes in shared components.
8. Hand back the report and a retest checklist.

## Severity scale

| Severity | Meaning | Example |
| --- | --- | --- |
| Blocker | A user cannot complete the task | Modal traps keyboard focus with no exit |
| High | Task possible but very hard or error-prone | Form errors not announced or linked to fields |
| Medium | Friction or confusion | Link text "click here" repeated 6 times |
| Low | Polish, best practice | Redundant `title` attributes |

## Manual checklist

### Semantics and structure
- [ ] One `h1`; headings nest without skipping levels.
- [ ] Landmarks present: `header`, `nav`, `main`, `footer`.
- [ ] Lists, tables, and buttons use native elements.
- [ ] Page `title` and `lang` attribute set and meaningful.
- [ ] Images have useful `alt`; decorative images use `alt=""`.

### Keyboard and focus
- [ ] Every interactive element reachable with Tab and operable with Enter or Space.
- [ ] Focus order matches visual order; no positive `tabindex`.
- [ ] Focus indicator visible with at least 3:1 contrast against adjacent colors.
- [ ] Modals move focus in, trap it, close on Escape, and return focus to the trigger.
- [ ] Skip link to main content works.
- [ ] Focus not obscured: sticky headers, cookie banners, and chat widgets do not hide the focused element (2.4.11, new in 2.2).

### Color and contrast
- [ ] Body text 4.5:1; large text (24px, or 18.66px bold) 3:1.
- [ ] UI components and meaningful graphics 3:1.
- [ ] Color is never the only signal (errors, status, links in body text).

### Forms
- [ ] Every input has a programmatic label; placeholders are not labels.
- [ ] Required fields marked in text, not only with color or an asterisk.
- [ ] Errors identified in text, linked via `aria-describedby`, and announced.
- [ ] Autocomplete attributes on personal data fields.
- [ ] Redundant entry: do not ask for the same info twice in one process (3.3.7, new in 2.2).
- [ ] Accessible authentication: no cognitive tests (puzzles, transcription) without an alternative; allow paste and password managers (3.3.8, new in 2.2).

### Pointer, motion, and layout
- [ ] Target size minimum 24x24 CSS px or enough spacing (2.5.8, new in 2.2).
- [ ] Dragging movements have a single-pointer alternative (2.5.7, new in 2.2).
- [ ] Content reflows at 320px width and 400% zoom without horizontal scroll.
- [ ] Respects `prefers-reduced-motion`; no flashing more than 3 times per second.
- [ ] Autoplaying content can be paused, stopped, or hidden.
- [ ] Consistent help: help links or contact options appear in the same place across pages (3.2.6, new in 2.2).

## ARIA misuse patterns

| Smell | Problem | Fix |
| --- | --- | --- |
| `<div role="button">` without key handlers | Not keyboard operable | Use `<button>` |
| `aria-label` on a `div` with no role | Ignored by most assistive tech | Add a role or use visible text |
| `aria-hidden="true"` on focusable element | Focus lands on invisible content | Remove from tab order or unhide |
| `role="menu"` for site navigation | Wrong interaction model announced | Use `nav` with a list of links |
| Live region added after content changes | Announcement never fires | Render the region first, then update text |

First rule: if a native element does the job, use it. No ARIA is better than bad ARIA.

## Tooling

| Type | Use for |
| --- | --- |
| Rule-based scanner (browser extension or CI library) | Missing labels, contrast, invalid ARIA |
| Linter plugin for your framework | Catch issues at write time |
| Contrast checker | Verify brand colors and states |
| Screen readers (one desktop, one mobile) | Announcements, reading order, form flow |
| Browser zoom and responsive mode | Reflow and text resize |

## Issue template

```
ID: A11Y-<nn>
Title: <short description>
Criterion: <WCAG number and name>
Severity: <Blocker | High | Medium | Low>
Location: <page / component / file:line>
Steps: <how to reproduce with keyboard or screen reader>
Expected: <what should happen>
Actual: <what happens>
Fix: <code-level recommendation>
Shared component: <yes/no - name>
```

## Output

- Scope summary: journeys, pages, tools, assistive tech used.
- Issue log using the template, sorted by severity.
- Top 5 systemic fixes (shared components that resolve many issues).
- Retest checklist and a note on what was not tested.

## Suggest next

- ux-writing: when error messages, labels, or link text need rewriting.
- test-suggester: to add automated accessibility checks to unit and E2E tests.
- product-manager: to turn findings into prioritized backlog items with acceptance criteria.
