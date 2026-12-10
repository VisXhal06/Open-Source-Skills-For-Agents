---
name: token-efficiency
description: Use when a task is long, multi-file, or repetitive, or when the user mentions cost, tokens, or limits, to keep the main session lean and push heavy production work to subagents.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Token Efficiency

The main session is the expensive, long-lived context. Keep it for decisions and coordination. Send bulk reading, building, testing, and reviewing to subagents that return short reports.

## When to suggest this skill proactively

- The task touches more than 3 files or needs a broad codebase search.
- A test suite, build, or lint run will produce long output.
- The user mentions cost, tokens, usage limits, or a slow session.
- The same kind of task repeats many times (batch edits, content variants).

## Workflow

1. Plan in the main session: goal, slices, owner of each file set.
2. Delegate each independent slice to a subagent with a self-contained prompt: paths, conventions, done criteria, and "reply with a 5-line report". Run at most 3 in parallel.
3. Keep verification separate from building (builder writes, verifier runs gates).
4. Read only the reports. Open files yourself only to resolve a conflict.
5. Check spend with `ccusage` when a session runs long.

## Delegation map

| Work | Send to | Keep in main |
| --- | --- | --- |
| Find where X lives across the repo | Explore / scout | The conclusion |
| Implement a bounded slice | builder | Interface decisions |
| Run tests, build, lint | verifier | Pass/fail + failing names |
| Code review | reviewer | Ranked findings |
| Fetch and summarize a web page | web-fetch | The answer |
| Write N similar files | general-purpose, split into batches | The file list |

## Main-session habits

- Read a file once; use offset/limit for big files; grep before reading.
- Filter command output (`| tail -20`, `--quiet`, `--reporter=dot`).
- Answer first. No restating the question, no recap of what the diff already shows.
- No repeated full-file rewrites: edit the changed lines.
- Skip files over 100KB unless required.

## When NOT to delegate

- A one-file fix you already have in context. Spawning re-derives context and costs more.
- Work that needs the user's back-and-forth.

## Output

A short plan naming which subagent owns which slice, then the merged result with evidence from the reports.

## Suggest next

- ccusage: to measure whether the change in habits saved anything.
- skill-router: to give each subagent the right skill.
