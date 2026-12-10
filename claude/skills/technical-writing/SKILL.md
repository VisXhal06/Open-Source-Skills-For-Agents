---
name: technical-writing
description: Use when writing or improving READMEs, API reference, ADRs, runbooks, changelogs, tutorials, or how-to guides, restructuring confusing docs, or setting up docs-as-code workflows.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Technical Writing

Write documentation that gets the reader to a working result quickly, separated by purpose so each page does one job well.

## When to suggest this skill proactively

- A repo has no README, or the README lacks install and quickstart steps.
- A public API, CLI, or SDK changed without updated reference docs.
- A significant technical decision is being made in chat with no written record.
- An incident revealed missing operational steps.
- A release is being cut with no changelog entry.
- One docs page mixes tutorial, reference, and opinion.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: reader (new user, integrator, operator, contributor), what they must accomplish, where docs live (repo, site, wiki), versioning, and style guide.
2. Classify the doc with Diataxis (below). Split mixed pages.
3. Gather facts from code, tests, configs, and the owner; never invent behavior.
4. Draft with the matching template.
5. Run every command and code sample; record versions.
6. Review with the checklist; ask one target reader to try it.
7. Wire into docs-as-code: location, links, CI checks, owners.

## Diataxis: pick the right doc type

| Type | Reader need | Form | Example title |
| --- | --- | --- | --- |
| Tutorial | Learning by doing | Guided lesson with a guaranteed outcome | "Build your first <thing>" |
| How-to guide | Solve a specific problem | Numbered steps, assumes basics | "How to rotate API keys" |
| Reference | Look up facts | Complete, consistent, dry | "CLI flags", "REST endpoints" |
| Explanation | Understand why | Discussion, context, tradeoffs | "How caching works" |

Rule: do not explain in a tutorial, do not teach in reference.

## Templates

### README
```
# <Project name>
<One sentence: what it does and for whom.>

## Quickstart
<Install command>
<Minimal working example + expected output>

## Usage
<Common tasks with examples; link to full docs>

## Configuration
| Option | Default | Description |

## Contributing / License
<Dev setup, tests, PR process> / <License name>
```

### ADR (Architecture Decision Record)
```
# ADR-<nnn>: <Decision title>
Status: <Proposed | Accepted | Superseded by ADR-<nnn>>
Date: <date>   Deciders: <roles>

## Context
<Forces, constraints, problem.>

## Options considered
1. <Option> - pros / cons
2. <Option> - pros / cons

## Decision
<What we chose and why.>

## Consequences
<What gets easier, harder, and what we must now do.>
```

### Runbook
```
# Runbook: <Alert or task name>
Severity: <level>   Owner: <team>   Last verified: <date>
Symptoms: <what the alert or user sees>
Impact: <who is affected>
Diagnose:
  1. <command or dashboard> - expected vs bad result
Mitigate:
  1. <safe, reversible step first>
Escalate: <when and to whom>
Rollback: <steps>
Follow-up: <ticket, postmortem link>
```

### API reference entry
```
<METHOD> <path>
<One-line purpose.>
Auth: <scheme>   Rate limit: <limit>
Parameters: | Name | In | Type | Required | Description |
Request example: <code>
Response 200: <schema + example>
Errors: | Code | Meaning | Fix |
```

### Changelog (Keep a Changelog style)
```
## [<version>] - <YYYY-MM-DD>
### Added / Changed / Deprecated / Removed / Fixed / Security
- <User-facing change in past tense> (<issue or PR ref>)
```
Write for users, not committers. Call out breaking changes and migration steps first.

## Style rules

- Second person, present tense, active voice; one task per numbered step.
- Show the expected result after each important step.
- Code blocks are copy-pasteable: no prompts in commands, placeholders in `<angle_brackets>`.
- Define terms on first use; keep one name per concept.
- Prefer tables for options, flags, and comparisons.

## Docs-as-code checklist

- [ ] Docs live next to code and change in the same PR.
- [ ] Markdown lint and link checker run in CI.
- [ ] Code samples are tested or extracted from tested files.
- [ ] Each page has an owner and a last-reviewed date.
- [ ] Versioned docs match released versions.
- [ ] Preview builds for doc PRs.

## Output

- The document(s) in Markdown, labeled with Diataxis type.
- List of facts verified and items needing owner confirmation.
- Suggested file paths, navigation placement, and CI checks.

## Suggest next

- api-design: when reference docs expose inconsistent or confusing endpoints.
- system-design-advisor: when an ADR needs deeper architecture tradeoff analysis.
- project-manager: when docs work spans teams and needs a plan and owners.
