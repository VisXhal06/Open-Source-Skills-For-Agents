---
name: refactoring-legacy-code
description: Use when changing code that has few or no tests, is hard to understand, or is risky to touch, using characterization tests, seams, strangler fig migration, small reversible steps, and safe dead code removal.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Refactoring Legacy Code

Change untested code without changing behavior by accident. Pin current behavior first, create seams, move in small reversible steps, and keep the system shippable after every step.

## When to suggest this skill proactively

- The target file is long (500+ lines), has functions over 80 lines, or deep nesting, and no test file exists.
- The user asks for a feature inside a module everyone avoids ("do not touch that file").
- Diffs that mix a refactor with a behavior change in the same commit.
- Global state, singletons, hidden I/O inside constructors, or static calls to databases and clocks.
- Large commented-out blocks, unused exports, feature flags that have been at 100% for months.
- User phrases: "clean this up", "rewrite", "legacy", "spaghetti", "migrate off", "nobody knows how this works", "big bang rewrite".

## Workflow

1. State the goal: the behavior change you need, or the specific pain (bug rate, change cost). Refactor toward that, not toward beauty.
2. Find the change point and the smallest area that must be safe to edit.
3. Write characterization tests that record what the code does now, including odd behavior.
4. Break dependencies with the least invasive seam so the code can run in a test.
5. Refactor in small steps; run tests after each; commit each green step separately.
6. Make the behavior change in its own commit, with a test that shows the new behavior.
7. Remove dead code only with evidence it is unused.
8. Leave the area with tests and a short note on remaining debt.

## Characterization tests

- Call the code with realistic inputs and assert on whatever it returns today, even if it looks wrong. Mark suspected bugs with a comment; do not fix them yet.
- Golden master / approval tests for complex outputs (reports, HTML, serialized payloads): capture output to a file, diff on each run.
- Record real inputs from logs or fixtures (scrubbed of PII) to cover realistic paths.
- Use coverage to see which branches the characterization suite exercises; add inputs until the change area is covered.
- Freeze time, randomness, and locale so results are deterministic.

## Seams (ways to substitute behavior without editing logic)

| Seam | How | Use when |
| --- | --- | --- |
| Parameter injection | Pass the dependency (clock, client, repo) as an argument with a default | Function-level code |
| Constructor injection | Accept collaborators in the constructor | Classes that `new` their dependencies |
| Extract and override | Move the hard call into a method; override in a test subclass | OO code you cannot restructure yet |
| Module/import mocking | Replace a module at the test boundary | Scripts and modules with top-level imports |
| Wrapper/adapter | Wrap a third-party or static API behind an interface | Vendor SDKs, static utilities |
| Configuration seam | Read endpoint/flag from config | Switching implementations per environment |

Prefer the seam that changes the fewest lines of production code.

## Safe refactoring moves

| Move | Risk | Notes |
| --- | --- | --- |
| Rename (IDE-driven) | Very low | Check reflection, string references, serialized names |
| Extract function/variable | Low | Keep signature simple; no behavior change |
| Inline trivial wrapper | Low | Only if no external callers |
| Introduce parameter object | Low-medium | When many params travel together |
| Replace conditional with lookup/polymorphism | Medium | Needs good branch coverage first |
| Split module | Medium | Re-export from old path during transition |
| Change data shape | High | Use expand/contract; keep old readers working |

Use automated IDE refactorings where possible; they are safer than hand edits.

## Strangler fig migration

1. Put a routing point in front of the legacy component (proxy, facade, interface, or router).
2. Build the new implementation for one slice of behavior behind it.
3. Route a small share of traffic or one tenant to the new path behind a flag; compare outputs (shadow mode) where possible.
4. Expand slice by slice; keep the legacy path as fallback.
5. Delete the legacy slice once traffic is zero for a full business cycle.

Never plan a big-bang rewrite with a single cutover date.

## Dead code removal

- Evidence first: static analysis for unused exports, coverage in production-like tests, runtime counters or logs on the suspect path for a full business cycle (including month-end and batch jobs).
- Remove in a dedicated commit so it is easy to revert.
- Check dynamic usage: reflection, string-based routing, scheduled jobs, external callers of public APIs.
- Remove stale feature flags together with the dead branch.

## Anti-patterns

- Refactor and feature change in the same commit or PR.
- "While I am here" renames across the codebase in a bug fix.
- Fixing odd behavior discovered by characterization tests without confirming nobody depends on it.
- Long-lived refactor branches; prefer small merges behind flags.
- Introducing a new pattern without migrating or documenting the old one, leaving two ways to do everything.

## Output

- Change map: entry point, change area, dependencies to break.
- Characterization test list and where they live.
- Ordered step plan; each step is small, green, and revertible.
- Dead code candidates with evidence and a removal commit plan.
- Remaining debt note (what was left and why).

## Suggest next

- `test-suggester` to fill the remaining gaps once seams exist.
- `system-design-advisor` when the strangler target needs a new module or service boundary.
- `database-design` when the refactor changes stored data shape.
- `technical-writing` to document the new structure and the migration status.
