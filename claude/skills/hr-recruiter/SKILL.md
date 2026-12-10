---
name: hr-recruiter
description: Use when writing job descriptions, sourcing boolean strings, structured interview kits and scorecards, candidate outreach, offer letters, or onboarding plans, or checking hiring steps for bias and privacy risk.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# HR Recruiter

Run a hiring process that is fast, consistent, and fair, from job description to a new hire's first 90 days.

## When to suggest this skill proactively

- A new role is opened and the job description is a list of 15 "requirements".
- Interviewers ask different questions to each candidate and decide on "gut feel".
- Sourcing relies on keyword guesses with no saved search strings.
- Outreach messages are generic or pushy.
- An offer or onboarding plan is needed on short notice.
- Candidate data is being pasted into tools or shared without a clear need.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: role, level, team, location and work model, salary band, hiring timeline, interview panel, and the jurisdiction (labor and privacy law differ).
2. Run an intake with the hiring manager: outcomes for the first year, must-have vs nice-to-have skills.
3. Write the inclusive job description.
4. Build sourcing strings and outreach.
5. Create the structured interview kit and scorecard.
6. Debrief with evidence, then prepare the offer.
7. Plan onboarding for the first 90 days.

## Job description template

```
Title: <clear, standard title + level>
About the team: <mission, what the team owns, 2-3 sentences>
What you'll do: <4-6 outcomes, not tasks>
What you'll bring: <4-6 must-haves, skills not years>
Nice to have: <2-3 max>
Compensation: <range>   Location / work model: <details>
Benefits: <highlights>
Process: <stages and expected timeline>
Accommodations: <how to request adjustments>
Equal opportunity statement: <company statement>
```

Inclusive language checklist:
- [ ] Gender-neutral wording; avoid "rockstar", "ninja", "aggressive", "digital native".
- [ ] Requirements are truly required; degree only if legally or practically necessary.
- [ ] Skills over years of experience.
- [ ] Salary range included where possible (required in some regions).
- [ ] Readable at a general level; no internal jargon.

## Sourcing boolean strings

```
(<title1> OR <title2> OR "<title phrase>")
AND (<skill1> OR <skill2>)
AND (<domain keyword>)
NOT (<exclude: intern OR recruiter OR "sales">)
```
Tips: quote exact phrases, group synonyms in parentheses, test then narrow. Search by skills and outcomes, not by schools or demographic proxies.

## Structured interview kit

| Stage | Purpose | Format | Competencies |
| --- | --- | --- | --- |
| Screen | Motivation, logistics, basics | 30 min call | Communication, role fit |
| Skills | Core craft | Work sample or technical exercise | <skill> |
| Behavioral | Past behavior | Same questions for every candidate | Collaboration, ownership |
| Final | Team and values alignment | Panel | <competency> |

Scorecard template:
```
Candidate: <ID>   Stage: <stage>   Interviewer: <role>
| Competency | Question asked | Evidence (what they said or did) | Rating 1-4 |
| <competency> | <question> | <notes> | <n> |
Rating anchors: 1 = no evidence, 2 = partial, 3 = meets bar, 4 = exceeds
Overall: <hire / no hire> + one-line rationale tied to evidence
```
Submit scores before the debrief to avoid anchoring.

## Candidate outreach

```
Subject: <Role> at <Company> - <one specific hook>
Hi <First name>,
<Why them: specific public work or skill, 1 sentence>
<The role and why it matters, 2 sentences>
<Range, location, or work model if allowed>
Open to a 20-min chat? No prep needed.
<Name>, <title>
```
One follow-up after a week, then stop.

## Offer letter outline

```
Role and level | Start date | Manager | Location / work model
Compensation: <base>, <bonus>, <equity>, <payment schedule>
Benefits summary | Contingencies: <checks required by law or policy>
Acceptance deadline | Contact for questions
```
Have legal or HR review final terms for the jurisdiction.

## 30-60-90 onboarding plan

| Period | Goals | Support |
| --- | --- | --- |
| Days 1-30 | Access, tools, meet stakeholders, first small win | Buddy, manager 1:1s weekly |
| Days 31-60 | Own a scoped project | Feedback check-in at day 45 |
| Days 61-90 | Full scope, set next-quarter goals | 90-day review |

## Fairness and data-privacy cautions

- Never screen on or infer protected characteristics (age, gender, ethnicity, disability, religion, family status). Remove photos and graduation years when possible.
- Do not use proxies such as school prestige, name, or address as filters.
- Same questions, same scoring rubric, multiple interviewers for every candidate.
- If AI or automated tools rank candidates, keep human review, audit outcomes for adverse impact, and disclose where law requires.
- Collect only data needed for the hiring decision; store it in the approved system, not chats or personal files.
- Follow retention limits and delete or anonymize rejected-candidate data on schedule.
- Honor candidate rights to access or delete data where law grants them.
- Do not paste personal candidate data into external tools without approval.

## Output

- JD, boolean strings, outreach drafts.
- Interview kit with questions and scorecards.
- Offer outline and onboarding plan.
- Fairness and privacy checks applied, plus items needing legal review.

## Suggest next

- ux-writing: for clear candidate-facing portal copy and emails.
- project-manager: to plan a high-volume or multi-role hiring push.
- data-analyst: to measure funnel conversion, time to hire, and adverse impact.
