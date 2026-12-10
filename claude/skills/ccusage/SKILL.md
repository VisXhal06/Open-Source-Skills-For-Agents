---
name: ccusage
description: Use when the user asks about token usage, cost, spend, burn rate, the 5-hour billing window, or which sessions or days were most expensive; runs the ccusage CLI on local agent logs.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
  upstream: https://github.com/ccusage/ccusage
---

# ccusage: Token and Cost Reports

ccusage reads local agent CLI logs (Claude Code, Codex, OpenCode, Gemini CLI and more) and reports tokens and cost. It reads local files only.

## When to suggest this skill proactively

- The user mentions cost, budget, tokens, limits, or "why is this so expensive".
- A session has run long, or many subagents were launched.
- Before and after changing habits (CLAUDE.md rules, delegation) to measure the effect.

## Install

```bash
npm i -g ccusage        # or run ad hoc: npx ccusage@latest
```

Windows note: ccusage 20.x ships an unsigned native binary that Windows Smart App Control blocks ("An Application Control policy has blocked this file"). Use the last pure-JavaScript release instead: `npm i -g ccusage@19.0.3`.

## Commands

| Question | Command |
| --- | --- |
| Spend per day | `ccusage daily` |
| Since a date | `ccusage daily --since 20260101` |
| Per week / month | `ccusage weekly`, `ccusage monthly` |
| Most expensive sessions | `ccusage session` |
| Current 5-hour window and burn rate | `ccusage blocks --active` |
| Only Claude Code | `ccusage claude daily` |
| Machine-readable | add `--json` |

## Status line (Claude Code)

In `~/.claude/settings.json`:

```json
"statusLine": { "type": "command", "command": "ccusage statusline --no-offline --visual-burn-rate emoji", "padding": 0 }
```

`--no-offline` fetches current model pricing; the bundled offline table can lag behind new models and show $0.00.

## Workflow

1. Run the narrowest command that answers the question; add `--json` and summarize if output is wide.
2. Report: total, top 3 days or sessions, and the main driver (model, cache reads, long sessions).
3. Give one concrete saving: move bulk work to subagents, trim CLAUDE.md, compact earlier, or use a smaller model for routine subagents.

## Output

A 3-5 line summary with numbers, then one recommendation.

## Suggest next

- token-efficiency: when spend is driven by long main-session context.
