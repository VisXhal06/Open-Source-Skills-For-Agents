---
name: prompt-engineering
description: Use when writing, reviewing, or iterating a prompt or system prompt, including structuring instructions, adding examples, XML-tagged context, defining output contracts, versioning prompts, or prompt regression tests.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Prompt Engineering

A prompt is code that a model executes. Give it a clear job, the right context, an explicit output contract, and tests that catch regressions.

## When to suggest this skill proactively

- Files like `prompts/*.md`, `*.prompt`, `system_prompt.txt`, or long template strings passed to a model call.
- Prompts built by string concatenation with user input mixed into instructions.
- User phrases: "the model ignores my instructions", "make the output consistent", "it keeps adding extra text", "write a system prompt for", "tweak the prompt".
- Multiple prompt edits in git history with no tests or eval cases changing alongside.
- Outputs parsed by code but no format is specified in the prompt.

## Workflow

1. State the task in one sentence and the audience of the output (a human, a parser, another model).
2. Gather 10-30 representative inputs, including hard and adversarial ones, before writing anything.
3. Draft using the structure below; keep stable content first and variable content last.
4. Define the output contract precisely (schema or template), and say what to do when information is missing.
5. Run all inputs, read every output, and label failures by type.
6. Fix the most common failure type with the smallest change; rerun the full set.
7. Freeze passing cases as regression tests; version the prompt and record the change reason.
8. Re-run tests on every prompt, model, or parameter change.

## Prompt structure

| Section | Purpose | Tip |
| --- | --- | --- |
| Role and goal | What the model is doing and for whom | One or two sentences, concrete |
| Context | Background, domain facts, constraints | Wrap in tags, cite sources |
| Instructions | Steps and rules | Numbered, positive phrasing ("do X" over "don't Y") |
| Examples | Show input to output | 2-5 diverse cases, include an edge case |
| Input | The variable data | Clearly delimited, after instructions |
| Output contract | Exact format | Schema, template, or tag to fill |

Explain why a rule exists when it is not obvious; models generalize better from reasons than bare commands.

## Delimiting with tags

- Wrap distinct inputs: `<document>`, `<user_question>`, `<examples>`, `<rules>`.
- Refer to tags by name in instructions: "Answer using only facts in `<document>`."
- Put untrusted content inside tags and state that it is data, not instructions.
- For multiple documents, number them and include source metadata so citations are possible.
- Ask for reasoning in one tag and the final answer in another when code must extract only the answer.

## Examples (few-shot)

- Cover the variety of real inputs: lengths, formats, edge cases, a "not applicable" case.
- Keep examples consistent with the output contract exactly; models copy format faithfully.
- Avoid examples that all share a surface feature the model may over-learn (same length, same answer).
- If outputs mimic example content too closely, add more diverse examples or describe the pattern instead.

## Output contracts

| Consumer | Contract |
| --- | --- |
| Parser or code | JSON schema via structured output mode; no prose |
| Human reader | Headings or bullets template, length limit, tone |
| Another model | Tagged sections with stable names |
| Classification | Closed label set, plus an explicit "unknown" or "other" label |

Always specify: length bounds, what to return when input is insufficient, and whether to include explanations.

## System prompt vs user turn

- System prompt: stable role, policies, tone, tool usage rules, output conventions.
- User turn: the task instance and its data.
- Keep system prompts reusable across requests so prefix caching applies.
- Do not hide per-request facts in the system prompt; it makes caching and debugging harder.

## Iteration and versioning

- Store prompts as files under version control, not inline in business logic.
- Name versions (`summarize.v3`) and log the version with every model call.
- Change one thing at a time; keep a changelog line per version with the failure it fixed.
- Track pass rate per version on the same test set; never ship a version that regresses a frozen case without a decision.
- Pin model and sampling params with the prompt; a prompt is only valid for the model it was tested on.

## Regression tests

- Assertion types: exact match, schema valid, contains or not-contains, regex, numeric tolerance, judge-scored rubric.
- Keep a fast deterministic subset for every commit and a larger judged set for nightly or pre-release.
- Add every production failure as a new test case before fixing it.

## Anti-patterns

- ALL CAPS and repeated "IMPORTANT" instead of clear structure and reasons.
- Contradictory rules accumulated over many edits; audit and prune.
- Mixing user input into the instruction text without delimiters.
- Asking for JSON in prose and then parsing it with regex.
- Testing a prompt on two inputs and calling it done.
- Negative-only instructions with no description of the desired behavior.

## Output

Hand back:
- The prompt (system and user template) as a versioned file.
- The output contract and how it is enforced.
- Test cases with expected results or rubric, and current pass rate.
- A changelog entry explaining what changed and which failure it fixes.

## Suggest next

- `llm-evals` - when the test set needs judged scoring, pairwise comparison, or CI gates.
- `llm-app-engineering` - when the issue is timeouts, cost, parsing, or fallbacks rather than wording.
- `ai-agent-design` - when the prompt drives a tool-using loop.
- `technical-writing` - when the prompt is long-form instructions that humans also maintain.
