---
name: ai-agent-design
description: Use when designing a tool-using or multi-agent system, including tool schemas, loop and stop control, memory, subagent delegation, human approval steps, failure handling, and cost or step caps.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# AI Agent Design

An agent is a loop: model decides, tools act, results feed back. Good design keeps that loop bounded, observable, and safe, and uses the simplest architecture that solves the task.

## When to suggest this skill proactively

- Code with a `while` loop around model calls that dispatches tool calls, or imports of agent frameworks and MCP servers or clients.
- Files like `agent.*`, `tools/*.ts`, `planner.*`, `orchestrator.*`, `mcp.json`.
- User phrases: "build an agent", "multi-agent", "autonomous", "it loops forever", "agent deleted the wrong thing", "add memory", "subagents".
- Tools with vague names, untyped params, or write access without confirmation.
- No max-steps, timeout, or spend limit on an agent run.

## Workflow

1. Write the job: goal, inputs, done criteria, and what the agent must never do.
2. Pick the lightest pattern from the ladder below; justify any step up.
3. Design tools: minimal set, clear contracts, least privilege, idempotent where possible.
4. Define loop control: max steps, wall-clock timeout, token and cost cap, stop conditions.
5. Decide state and memory: what lives in context, what is stored, what is retrieved.
6. Insert human checkpoints for irreversible, external, or costly actions.
7. Instrument every step: trace id, tool name, args, result size, latency, tokens.
8. Build task-level evals with environment state checks, then red-team the tools.
9. Roll out with tight caps and widen them using observed traces.

## Architecture ladder

| Pattern | Use when | Cost of complexity |
| --- | --- | --- |
| Single call with structured output | Task fits one step | Lowest |
| Fixed pipeline (chain of calls) | Steps are known in advance | Low |
| Router to specialized prompts | Distinct input types | Low |
| Single agent with tools | Steps depend on intermediate results | Medium |
| Orchestrator plus subagents | Parallel independent subtasks, or context would overflow | High |
| Peer multi-agent | Rarely justified; prefer orchestrator | Highest |

Default to a single agent with good tools. Add subagents for context isolation or parallelism, not for role-play.

## Tool design checklist

- [ ] Verb-first name that says what it does (`search_orders`, `create_draft_reply`).
- [ ] Description states purpose, when to use, when not to use, and side effects.
- [ ] Typed params with enums and formats; reject invalid input with an actionable error message.
- [ ] Returns compact, relevant fields; paginate or truncate large results with a hint to narrow.
- [ ] Read and write tools separated; destructive tools require explicit confirmation params.
- [ ] Executes with the end user's permissions, scoped credentials, never a shared admin key.
- [ ] Idempotency key for writes so retries do not duplicate effects.
- [ ] Errors returned as tool results the model can act on, not thrown into the void.

Keep the toolset small (roughly under 20 visible at once); load more on demand by task.

## Loop control

| Control | Default |
| --- | --- |
| Max iterations | 10-30 depending on task, configurable |
| Wall-clock timeout | Per run and per tool call |
| Spend cap | Per run and per user per day |
| Repetition detector | Stop or nudge after the same tool plus args repeats 2-3 times |
| Stop conditions | Explicit `finish` tool or final answer schema |
| Budget awareness | Tell the agent its remaining steps when it gets low |

On hitting a cap, return partial results plus a clear status, never silent failure.

## Memory and context

| Type | Holds | Mechanism |
| --- | --- | --- |
| Working | Current task steps and tool results | Context window, compacted as it grows |
| Session | Decisions and facts for this conversation | Summaries, scratchpad file |
| Long-term | User preferences, learned facts | Store with retrieval, provenance, and expiry |

- Compact old tool outputs to summaries; keep ids so details can be re-fetched.
- Write memory only from verified facts; let users view and delete it.

## Subagent delegation

- Give each subagent a self-contained brief: goal, constraints, inputs, expected output format.
- Return condensed results, not full transcripts, to protect the orchestrator's context.
- Parallelize only truly independent subtasks; serialize anything that writes shared state.
- Cap subagent count and depth; no recursive spawning without a limit.

## Human-in-the-loop

| Action class | Policy |
| --- | --- |
| Read-only, internal | Auto |
| Reversible writes | Auto with audit log and undo |
| External messages, payments, deletes, deploys | Require approval showing exact diff or payload |
| Permission or credential changes | Always human |

## Failure modes

| Failure | Mitigation |
| --- | --- |
| Infinite or repetitive loops | Step caps, repetition detector |
| Hallucinated tool args or ids | Schema validation, lookup tools, informative errors |
| Prompt injection via tool results | Treat results as data; privilege separation; approval gates |
| Context overflow | Compaction, subagents, retrieval |
| Premature "done" | Verification step or checker tool against done criteria |
| Cascading subagent errors | Validate subagent outputs before use |

## Output

Hand back:
- Chosen pattern with the reason simpler options were rejected.
- Tool catalog: name, description, schema, permission level, side effects.
- Loop control config and stop conditions.
- Memory plan and human approval matrix.
- Trace and eval plan with task-success metric and cost per task.

## Suggest next

- `llm-evals` - to measure task success and catch regressions in agent behavior.
- `security-hardening` - for prompt injection, tool permissions, and credential scoping.
- `observability` - for step-level tracing and cost dashboards.
- `api-design` - when the agent's tools wrap your own services.
