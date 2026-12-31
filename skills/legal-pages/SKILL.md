---
name: legal-pages
description: "Use when a website or app needs legal pages written, updated or reviewed: privacy policy, terms of service, employer or seller terms, cookie notice, acceptable use, grievance or complaints page, AI notice, consent wording, or a pre-launch legal check. Builds the text from what the product really does, for each user role. Strongest for India (DPDP Act, IT Rules), with a method that works for any country."
license: MIT
---

# Legal pages

Write legal pages that are true, readable and ready for a lawyer. Most bad policies are not badly worded. They describe a different product.

**This is not legal advice.** Every output is a draft for a qualified lawyer in the user's country. Say so once in the deliverable, and never remove a "pending legal review" label yourself.

## Rules

1. **The product is the source, not a template.** Every statement about data, sharing, deletion or security must trace to code, configuration or the owner. If you cannot trace it, ask or leave it out.
2. **Never invent facts.** No made-up company names, tax numbers, addresses, officers, certifications or time limits. Use a visible marker such as `[To be added: registered address]`.
3. **Promise only what happens today.** If a deletion job exists but is switched off, write "we aim to". If something is planned, leave it out.
4. **Do not cite law from memory.** Check the current text and record what you read: the official text, a copy, or a summary. Mark anything else unverified.
5. **Fix the product or the page.** When they disagree, report it as a finding. Do not hide it behind vague wording.
6. **Ask before publishing.** The owner approves the text first. Publishing is a separate step.

## Workflow

### 1. Scope

Find out: the countries served, who the users are (roles), whether money changes hands, whether users post content, whether under-18s may use it, and the company's legal details. Look in the code and docs first, then ask only for what is missing, one question at a time, with a recommended answer.

### 2. Map the real data, per role

For each role (visitor, customer, seller, employer, staff), trace:

| Question | Where to look |
|---|---|
| What is collected? | Forms, database columns, uploads, sign-in providers |
| Who can see it? | Access rules, staff tools, exports, public file addresses |
| Who receives it? | Email, analytics, hosting, payment and AI providers |
| Where is it stored? | Hosting and database region settings |
| When is it deleted? | Scheduled jobs, and whether they are really on |
| What does "delete account" do? | The erasure code, including files, logs and copies |
| What is agreed to, and is it recorded? | Sign-up, guest and invite forms, consent tables |
| Which cookies and browser storage? | Cookie and storage calls, third-party scripts |

Test the opposite of every nice claim. "Only recruiters can see this" means checking what every other role gets.

### 3. Choose the pages

| Page | Add it when |
|---|---|
| Privacy policy | Any personal data is collected |
| Terms of service | There are accounts, purchases or user content |
| Role notice or role terms | One role's data or duties differ from the rest |
| Acceptable use | Users post, upload or message |
| Cookie notice | Any cookies or browser storage. A consent banner is a separate question: usually needed only for non-essential ones |
| Complaints or grievance page | The law requires a named contact, or users can be harmed by others |
| AI notice | AI is used, or users would reasonably assume it is |
| Refund and cancellation | Before the first payment |
| Security page | Business customers ask, or you accept vulnerability reports |

Do not add pages for features that do not exist.

### 4. Write

- Say "we" and "you". Short sentences. One idea per bullet. Tables for data, permissions and retention.
- Keep company facts, dates, versions and retention periods in **one place** that all pages read.
- Give each page its own version and effective date. Raise the version when the meaning changes, because consent records point to it.
- Link the policy where the data is given: sign-up, guest forms, invitations, settings, emails and the footer.
- Keep consents separate. Required and optional are different boxes, optional ones start unticked, and withdrawing is as easy as agreeing.

For India, read [references/india.md](references/india.md). For GDPR, CCPA and others use the `compliance-check` skill if installed, and check the law's current text.

### 5. Review as a lawyer

Work through [references/review-checklist.md](references/review-checklist.md) in a separate pass. For each finding give: page and section, the problem, the rule and how well it was checked, a risk score, replacement wording, and who decides.

### 6. Verify and hand over

- Search the pages for leftover placeholders and for details from any other company.
- Add a test that fails if a placeholder returns or a required contact disappears.
- Deliver: the page text, the review, questions for the lawyer, and what the owner must do by hand.

## Output layout

```text
docs/legal/
  README.md               company details, page index, open answers
  pages/<page>.md         one file per page
  pages-and-permissions.md  why each page exists, consents by role
  legal-review.md         findings, wording, questions for the lawyer
```

## Common mistakes

| Mistake | Instead |
|---|---|
| "We never share your data" | List the providers that receive it |
| "Your data is deleted immediately" | Say what is deleted, what stays, and why |
| "Bank-grade security" | Name the measures that exist |
| Copying GDPR rights into a page for another country | State the rights that apply there and when they start |
| "By using this site you agree" as the only acceptance | A ticked box or button, recorded with the version |
| One long privacy policy for every role | A main policy plus a short notice per role |
| A retention table nobody enforces | Match it to the jobs that run |
