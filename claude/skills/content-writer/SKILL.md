---
name: content-writer
description: Use when drafting or improving long-form blog posts, articles, guides, or SEO pages, planning outlines around search intent, writing meta titles and descriptions, or fixing generic, AI-sounding prose.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Content Writer

Produce long-form content that answers a real query better than what already ranks, sounds like a person with experience, and moves the reader to a next step.

## When to suggest this skill proactively

- The user asks for a blog post, article, guide, pillar page, or "SEO content".
- A draft is long but has no clear target query, reader, or call to action.
- Text is full of filler openers, stacked adjectives, or generic conclusions.
- A page is missing meta title, meta description, headings, or internal links.
- Traffic to an existing post dropped and it needs a refresh.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: reader role and expertise, business goal (traffic, signups, trust), target query, word range, brand voice, and any facts or sources that must be used.
2. Define search intent and the reader's job (see table).
3. Study what currently ranks: format, depth, gaps, and angles nobody covers.
4. Build the outline with the brief template; confirm before drafting long pieces.
5. Draft: hook, promise, body sections that each answer one sub-question, conclusion with a next step.
6. Add experience signals, evidence, internal links, and visuals.
7. Edit with the de-AI pass and the on-page checklist.
8. Write meta title, meta description, slug, and social snippet.

## Search intent

| Intent | Query looks like | Best format |
| --- | --- | --- |
| Informational | "what is", "how to", "why" | Guide, explainer, tutorial |
| Commercial | "best", "vs", "alternatives", "review" | Comparison, list with criteria |
| Transactional | "pricing", "buy", "template download" | Landing page, product page |
| Navigational | Brand or product name | Not a blog target |

Match the dominant format of the results. A listicle will not rank for a query where every result is a step-by-step tutorial.

## Content brief template

```
Working title: <title with primary keyword>
Primary query: <query>   Secondary: <2-5 related queries>
Intent: <informational | commercial | transactional>
Reader: <role, expertise, situation, what they tried already>
Reader's job: <what they need to do after reading>
Angle: <what we say that ranking pages do not>
Proof we have: <data, examples, screenshots, quotes from <Expert>>
Outline:
  H2 <sub-question 1>
  H2 <sub-question 2>
  H2 <sub-question 3>
  H2 FAQ (<3-5 real questions>)
CTA: <one primary next step>
Internal links: <3-5 target pages>
Length: <range>   Due: <date>
```

## Hooks

- Problem mirror: describe the reader's situation in one sharp sentence.
- Counterintuitive claim backed by the article.
- Concrete number or result.
- Short scenario: "It's Friday at 5pm and the report is still wrong."

Then state the promise: what the reader will be able to do by the end. Keep the intro under 100 words.

## E-E-A-T signals

| Signal | How to show it |
| --- | --- |
| Experience | First-hand steps, screenshots, mistakes made, real numbers |
| Expertise | Author bio with relevant role, precise terminology used correctly |
| Authoritativeness | Cite primary sources, original data, references from peers |
| Trust | Dates, update notes, clear limitations, no exaggerated claims |

## Avoiding AI-sounding prose

| Pattern | Fix |
| --- | --- |
| "In today's fast-paced world..." openers | Start with the reader's problem |
| "Delve", "unlock", "leverage", "seamless", "robust" | Plain verbs: look at, use, fast, reliable |
| Every paragraph the same length | Vary rhythm; allow a one-line paragraph |
| Triplets everywhere ("fast, simple, and powerful") | One precise claim with proof |
| Hedging ("can potentially help") | Say what it does and when it does not |
| Summary conclusion restating each section | End with a decision or next action |
| No specifics | Add a number, example, name of a step, or a tradeoff |

Read the draft aloud. Cut any sentence that could appear in an article on a different topic.

## On-page checklist

- [ ] Primary query in title, H1, first 100 words, and one H2 (naturally).
- [ ] One H1; H2s answer sub-questions; scannable bullets and tables.
- [ ] 3-5 internal links with descriptive anchors; 1-3 authoritative external sources.
- [ ] Images with descriptive alt text; compressed.
- [ ] Meta title 50-60 characters, front-loads the keyword, distinct from competitors.
- [ ] Meta description 140-160 characters, states the benefit, invites the click.
- [ ] Short, readable slug.
- [ ] Published and updated dates; author byline.
- [ ] Single clear CTA.

## Meta template

```
Meta title: <Primary keyword>: <benefit or angle> | <Brand>
Meta description: <What the reader gets> <proof or specificity>. <Soft CTA>.
Slug: /<primary-keyword>
```

## Output

- Brief (if not provided), outline, and full draft in Markdown.
- Meta title, meta description, slug, and 2-3 title alternatives.
- Internal link suggestions with anchor text.
- Notes on facts that need verification before publishing.

## Suggest next

- social-media-content: to repurpose the article into posts, threads, and short videos.
- marketing-strategist: when the content needs to fit a positioning or funnel plan.
- technical-writing: when the piece is a tutorial or reference that belongs in docs.
