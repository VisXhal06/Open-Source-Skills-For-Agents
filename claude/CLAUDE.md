# Global rules (keep short: this file loads every turn)

## Output
- Answer first. No openers, no closing fluff, no restating the question.
- Thorough reasoning, concise output. Code first, explanation only if non-obvious.
- Plain ASCII punctuation in code and docs. No emojis unless asked.

## Work
- Read before editing. Don't re-read unchanged files. Grep before opening; skip files over 100KB unless needed.
- Simplest working solution. No speculative abstractions.
- Never guess APIs, flags, versions, or paths: verify in code or docs.

## Delegation (keep main context lean)
- Multi-file builds, broad searches, test/build runs, and reviews go to subagents (builder, scout/Explore, verifier, reviewer) with self-contained prompts and short reports. Max 3 in parallel.
- Do one-file fixes already in context directly.

## Skills
- Pick skills via `skill-router`. After writing code, apply `test-suggester`. When a change touches more than one layer, apply `system-design-advisor`.
- End substantive answers with at most 2 one-line suggestions: a relevant skill, a missing test, or a design improvement, each naming where it goes (file, endpoint, table, screen).
