# Attribution

This repository collects agent skills from several sources. Most were written
or adapted for this collection. The skills below originate elsewhere or carry a
license that is not MIT. Originals are unmodified except where noted.

| Skill | License | Origin |
| --- | --- | --- |
| `ask-questions-if-underspecified` | see upstream | https://github.com/trailofbits/skills |
| `code-change-verification` | see upstream | https://github.com/openai/openai-agents-python |
| `implementation-strategy` | see upstream | https://github.com/openai/openai-agents-python |
| `vault-daydream` | see upstream | https://github.com/glebis/claude-skills |
| `stop-slop` | see upstream | Hardik Pandya, https://hvpandya.com |
| `web-design-guidelines` | MIT | Vercel |
| `vercel-composition-patterns` | MIT | Vercel |
| `vercel-react-best-practices` | MIT | Vercel |
| `insforge` | Apache-2.0 | InsForge |
| `insforge-cli` | Apache-2.0 | InsForge |
| `insforge-debug` | Apache-2.0 | InsForge |
| `insforge-integrations` | Apache-2.0 | InsForge |
| `frontend-design` | see `skills/frontend-design/LICENSE.txt` | Anthropic |
| `mcp-builder` | see `skills/mcp-builder/LICENSE.txt` | Anthropic |
| `webapp-testing` | see `skills/webapp-testing/LICENSE.txt` | Anthropic |
| `handoff` | see `skills/handoff/LICENSE` | see bundled file |
| `compliance-check` | Apache-2.0 (see `skills/compliance-check/LICENSE`) | https://github.com/anthropics/knowledge-work-plugins (modified: one missing link removed) |
| `legal-risk-assessment` | Apache-2.0 (see `skills/legal-risk-assessment/LICENSE`) | https://github.com/anthropics/knowledge-work-plugins |
| `privacy-policy` | MIT (see `skills/privacy-policy/LICENSE`) | https://github.com/phuryn/pm-skills |
| `terms-of-service` | MIT (see `skills/terms-of-service/LICENSE`) | https://github.com/shawnpang/startup-founder-skills |
| `rea` | see skill metadata | `morluto/rea` reverse-engineer-anything skill |

The Apache-2.0 text for the InsForge skills is in `licenses/Apache-2.0.txt`.

Skills marked `license: MIT` in their frontmatter without a listed upstream
were written or adapted for this collection. Some derive from MIT-licensed
projects such as Superpowers; the original terms continue to apply to those
portions.

If a file here is attributed incorrectly, open an issue and it will be
corrected or removed.

## Claude Pack (`claude/`)

The 31 skills in `claude/skills/` were written for this collection (MIT).
`claude/CLAUDE.md` adapts rules from
[drona23/claude-token-efficient](https://github.com/drona23/claude-token-efficient) (MIT).
The `ccusage` skill documents the [ccusage](https://github.com/ccusage/ccusage) CLI (MIT)
and includes no code from it.
