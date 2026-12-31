# India: what legal pages must cover

Checked on 31 December 2026. Law changes: confirm each point against the Gazette or India Code before relying on it. The last column says how it was checked.

- **Text**: rule text read directly
- **Copy**: rule text reproduced by a law firm or private website
- **Summary**: commentary only

## Platforms that host user content (IT Rules 2021)

| Point | Requirement | Checked |
|---|---|---|
| r.3(1)(a) | Publish the rules, privacy policy and user agreement prominently | Text (2021) |
| r.3(1)(b) | Tell users not to host listed content. List it, do not only say "unlawful content": other people's content, obscene or privacy-invading material, gender harassment, racially or ethnically objectionable content, money laundering or gambling, harm to children, IP infringement, impersonation, misleading origin or knowingly false information, threats to national security or public order, malware, anything illegal | Text (2021; amended since, so compare with the current list) |
| r.3(1)(c) | Remind users at least every 3 months, in English or an Eighth Schedule language: access may be ended or content removed, unlawful content may bring penalties, and some offences must be reported | Copy (2026) |
| r.3(1)(d) | Act on a valid court or government order within 3 hours (was 36) | Copy (2026) |
| r.3(1)(g) | Keep removed content and its records for 180 days | Text (2021) |
| r.3(1)(h) | Keep registration information for 180 days after an account is cancelled. Compare this with "we erase immediately" | Text (2021) |
| r.3(2)(a) | Publish the Grievance Officer's name, contact and complaint method. Acknowledge in 24 hours, resolve in 7 days from receipt. Most requests to remove r.3(1)(b) content: 36 hours | Copy (2026) |
| r.3(2)(b) | Intimate images or impersonation: act within 2 hours of the complaint | Copy (2026) |

Large social media platforms have extra duties that are not covered here.

## Personal data (DPDP Act 2023 and DPDP Rules 2025)

The main duties start 18 months after the November 2025 notification, about **13 May 2027**. Until then the SPDI Rules 2011 matter. Do not write as if all DPDP rights are already in force.

| Point | Requirement | Checked |
|---|---|---|
| Rules r.3 | A notice that stands alone: itemised data, purpose, the service it enables, and links to withdraw consent, use rights and complain to the Board | Copy |
| Act s.5(3), s.6(3) | Offer the notice and consent request in English or any Eighth Schedule language | Copy |
| Act s.8(2) | Use processors only under a valid contract | Copy |
| Rules r.7 | Tell affected people and the Board of a breach without delay; full details to the Board within 72 hours | Copy |
| Rules r.8(3) | Keep personal data and processing logs for at least one year for the purposes in the Rules | Copy |
| Rules r.9 | Publish the contact of the person who answers data questions | Copy |
| Rules r.14 | Respond to grievances within the period you publish, at most 90 days | Copy |

## Company, tax and security

| Point | Requirement | Checked |
|---|---|---|
| Companies Act s.12(3) | Name, registered office, CIN, phone and email on official publications. Publish them on the site | Not checked in this pass |
| Companies Act s.128(5) | Books of account: 8 financial years | Summary |
| CGST Act s.36 | GST records: 72 months from the due date of the annual return | Summary |
| CERT-In Directions, 28 April 2022 | Report listed cyber incidents within 6 hours of noticing; keep system logs for 180 days. Set partner and customer reporting times to leave room for this | Text |

## Often missed

- Do not collect Aadhaar unless there is a legal reason. Tell users not to email it.
- For recruitment: no fees from candidates, non-discrimination, client disclosure by agencies, and licensing for overseas jobs.
- For online sales: check the Consumer Protection (E-Commerce) Rules 2020 and publish refund terms before the first payment.
- Phone numbers as `+91`, prices in INR with GST stated, and the GSTIN check digit validated.

## GSTIN check digit

Characters are 0-9 then A-Z, valued 0 to 35. For the first 14, multiply by 1 and 2 alternately, starting with 1. Add the quotient and remainder of each product divided by 36. The check digit is `(36 - total % 36) % 36`. A valid digit shows the number is well formed, not that it belongs to the company.
