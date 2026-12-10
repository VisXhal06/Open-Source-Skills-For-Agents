---
name: ux-writing
description: Use when writing or reviewing UI text such as buttons, labels, empty states, error messages, onboarding, tooltips, or confirmation dialogs, or when product copy feels inconsistent, vague, or off-tone.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# UX Writing

Write interface text that helps people act: clear, short, consistent, and honest about what will happen.

## When to suggest this skill proactively

- New screens, components, or flows are being built and strings are placeholders ("Lorem", "Submit", "Error").
- Error messages expose codes or blame the user ("Invalid input", "Error 500").
- The same action has different names across screens (Delete / Remove / Archive).
- Destructive actions use generic "Are you sure?" dialogs.
- Empty states show nothing but a blank area.
- Localization is planned and strings contain concatenation or idioms.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: who the users are, the action the screen supports, platform (web, mobile, email, notification), character limits, voice guide, and locales.
2. Inventory the strings in scope (screenshot, component, or string file).
3. Identify the user's goal and the system state for each string.
4. Draft using the patterns below; keep the most important word first.
5. Check against the glossary for consistent terms.
6. Run the review checklist; read aloud; test truncation at the smallest width.
7. Hand back a string table with old, new, and rationale.

## Principles

| Principle | Do | Avoid |
| --- | --- | --- |
| Clear | "Save changes" | "Proceed" |
| Concise | "Couldn't upload. File is over 10 MB." | "Unfortunately we were unable to complete your upload request" |
| Specific | "Delete 3 files" | "Delete items" |
| Human | "You're all set" | "Operation completed successfully" |
| Consistent | One term per concept | Synonyms for variety |
| Honest | "This can't be undone" | Hiding consequences |

## Patterns

### Buttons and links
- Start with a verb that names the outcome: "Create project", "Send invite".
- Match the button to the dialog title verb.
- Pair primary and secondary clearly: "Delete project" / "Keep project", not "OK" / "Cancel" when ambiguous.
- Link text describes the destination; never "click here".

### Error messages
Formula: what happened + why (if useful) + how to fix.

```
<What happened>. <Why, in plain words>. <What to do next>.
Example: Couldn't save your changes. You're offline. Reconnect and try again.
```
- Place errors next to the field; keep the user's input.
- No blame ("You entered an invalid..."), no jargon, no raw codes unless support needs them (put codes in small text).

### Empty states
```
Title: <What will live here>
Body: <Why it's empty + value of filling it, 1 sentence>
Action: <Primary verb + object>
Example: No reports yet / Reports show team activity by week. / Create report
```
Distinguish first-use, no-results (suggest broadening search), and cleared (celebrate or confirm).

### Confirmation dialogs
```
Title: <Verb> <object>?            e.g. Delete "<Project name>"?
Body: <Consequence>. <Reversibility>. e.g. All 12 files will be removed. This can't be undone.
Primary: <Verb> <object>            e.g. Delete project
Secondary: <Keep / Cancel>
```
Only confirm destructive or costly actions; prefer undo for everything else.

### Onboarding
- One idea per step; show value before asking for effort.
- Let users skip; tell them how to return.
- Progress indicator for multi-step flows ("Step 2 of 4").

### Tooltips and helper text
- Helper text explains format or constraints before the error happens.
- Tooltips add info; they never hold required instructions.

## Tone by context

| Context | Tone | Example |
| --- | --- | --- |
| Success | Warm, brief | "Invite sent" |
| Error | Calm, helpful | "Couldn't connect. Try again in a minute." |
| Destructive | Direct, serious | "This permanently deletes the workspace." |
| Billing or security | Precise, neutral | "Your card ending in <last4> will be charged <amount>." |
| Celebration | Light, short | "First project created. Nice." |

## Consistency glossary template

```
| Term (use) | Avoid | Definition | Notes |
| --- | --- | --- | --- |
| <Workspace> | <Team, Org> | <Container for projects and members> | <Capitalize? Plural?> |
| <Remove> | <Delete> | <Takes item out of a list; item still exists> | <Use Delete for permanent> |
| <Sign in> | <Log in, Login> | <Authenticate> | <"Sign-in" as noun> |
```

## Review checklist

- [ ] Most important word first; scannable in under 3 seconds.
- [ ] Sentence case unless the style guide says otherwise.
- [ ] Terms match the glossary.
- [ ] Errors say how to fix; no blame.
- [ ] Fits the smallest layout; allows 30-40% expansion for translation.
- [ ] No string concatenation; variables use named placeholders.
- [ ] Screen reader text for icon-only buttons.
- [ ] No ambiguous "OK", "Yes", "Submit" where a specific verb fits.

## Output

- String table: location, current text, proposed text, rationale, character count.
- Updated or new glossary entries.
- Notes for localization and accessibility.

## Suggest next

- accessibility-audit: when labels, errors, or focus behavior also need a conformance check.
- product-manager: when copy problems reveal unclear requirements or flows.
- technical-writing: when in-product help needs to link to docs or tutorials.
