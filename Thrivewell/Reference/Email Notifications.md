---
title: Email Notifications
type: reference
tags: [referral-intake, reference, email]
---

# Reference: Email Notifications

> [!summary] Plain English
> The workflow sends a lot of emails — each routed to a specific team for a specific reason. This is the master list: every email, who receives it, what triggers it, and what it contains. Most attach the source document.

## All emails

| # | Trigger | To | Subject | Phase |
|---|---------|----|---------|-------|
| 1 | Insurance **not in WeInfuse** (`Insurance Not in Weinfuse? = YES`) | qwells@thrivewellinfusion.com, rcovertino@thrivewell.com, pbrown@thrivewell.com | **Add Insurance to WeInfuse** | [[07 — Insurance Normalization & Change Emails]] |
| 2 | **Primary** insurance changed/added | insurancechange@thrivewellinfusion.com | Update in Patient's Primary Insurance | [[07 — Insurance Normalization & Change Emails]] |
| 3 | **Secondary** insurance changed/added | insurancechange@thrivewellinfusion.com | Update in Patient's Secondary Insurance | [[07 — Insurance Normalization & Change Emails]] |
| 4 | **Tertiary** insurance changed/added | insurancechange@thrivewellinfusion.com | Update in Patient's Tertiary Insurance | [[07 — Insurance Normalization & Change Emails]] |
| 5 | **Referral notification** (Create path) | ppamorada@, jrodriguez@, mandaya@thrivewellinfusion.com | `{state} \| {medication} \| Patient: … IV{ID} \| …` (4 variants) | [[09 — Spreadsheet Logging & Referral Email]] |
| 6 | **Specialty pharmacy** mentioned on referral | tyler@, apasagday@thrivewellinfusion.com | New Patient Specialty Pharmacy | [[08 — Document Date Tagging]] |
| 7 | **Copay/financial** doc (non-Tepezza & Tepezza) | pbrown@, jbrown@, jcarrascal@thrivewellinfusion.com | `{name} \| ID: {ID} \| {tag}` | [[11 — Final Routing Emails & Order Creation]] |
| 8 | Copay/financial doc **& home location = 1424** | aponce@, aoakes@thrivewellinfusion.com | `{name} \| ID: {ID} \| {tag}` | [[11 — Final Routing Emails & Order Creation]] |
| 9 | **TOUCH** Authorization/Denial | neuro@thrivewellinfusion.com | `{name} \| ID: {ID} \| {tag}` | [[11 — Final Routing Emails & Order Creation]] |
| 10 | **McKesson** Documents | ylisker@, mstareshefsky@thrivewellinfusion.com | `{name} \| ID: {ID} \| {tag}` | [[11 — Final Routing Emails & Order Creation]] |

## People & roles (inferred)
- **Qiara Wells, Rachel Covertino, Peta Brown** — own adding missing insurance payors into WeInfuse.
- **insurancechange@** — distribution list for insurance updates/changes.
- **ppamorada / jrodriguez / mandaya** — intake team receiving new referral notifications.
- **tyler / apasagday** — specialty pharmacy handling.
- **pbrown / jbrown / jcarrascal** — copay / financial assistance.
- **aponce / aoakes** — copay docs for location 1424.
- **neuro@** — TOUCH (neurology) authorizations/denials.
- **ylisker / mstareshefsky** — McKesson documents.

> [!note] Sender & attachments
> Emails are sent via the **Outlook integration** (`fromConfig: outlook-integration`) and signed "Sent via Tennr." Most routing emails attach the `document` variable. Bodies use `<br></br>` HTML line breaks.

> [!warning] Mixed domains
> Recipients use both `@thrivewellinfusion.com` and `@thrivewell.com`. The "Add Insurance" email (#1) notably uses `@thrivewell.com` for Rachel and Peta but `@thrivewellinfusion.com` for Qiara — preserved from the source; worth verifying if mail bounces.

Related: [[Missing Info & Missing Insurance Email Variants]], [[Document Category Routing]].
