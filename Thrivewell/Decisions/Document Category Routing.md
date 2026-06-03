---
title: Document Category Routing
type: decision
tags: [referral-intake, decision, documents, email]
---

# Decision: Document Category Routing

> [!summary] Plain English
> The same referral packet can contain many document types. Two different points in the workflow group those documents: once to decide **which spreadsheet/JSON** to log (Phase 8/9), and once at the very end to **email the right specialist team** for certain document types (Phase 11). This note maps every category to its destination.

## Grouping #1 — spreadsheet buckets (Phase 8)
Each page is appended to one of three lists, which become separate spreadsheet uploads:

```mermaid
flowchart TD
    P["Each tagged page"] --> C{"category?"}
    C -->|prescriptions, LOMN, notes, labs, scans, screenings, consults...| CL["Clinical document<br/>(sets clinical doc flag)"]
    C -->|Demographics, Insurance Card, Driver's License| DEMO["patient demo"]
    C -->|PAD programs, PATH VMC, ABN, EOB, rebate, denied claim...| COPAY["copay assist"]
```

→ drives the 3 spreadsheet `SPAWN_WORKFLOW` variants (`Doc_type` = ``''`` / `demo` / `copay`). See [[09 — Spreadsheet Logging & Referral Email]].

## Grouping #2 — final routing emails (Phase 11)
`Detour based on category` (runs all matches) routes specific tags to teams:

| Tag(s) | Email to | Notes |
|--------|----------|-------|
| **Prescription** | *(no email)* — builds a **Tennr Order** instead | J-code lookup → Order entity |
| **Copay / financial** (PAD, PATH VMC, ABN, EOB, Summary of Benefits, rebate, denied claim, free drug, etc.) | `pbrown`, `jbrown`, `jcarrascal@thrivewellinfusion.com` | Branches on medication = **Tepezza** vs not (same recipients here); **and** if `home_location == 1424` → also `aponce`, `aoakes` |
| **TOUCH Authorization / TOUCH Denial** | `neuro@thrivewellinfusion.com` | |
| **McKesson Documents** | `ylisker`, `mstareshefsky@thrivewellinfusion.com` | |

Plus, from Phase 8, **specialty pharmacy** mentions → `tyler`, `apasagday@thrivewellinfusion.com`.

Routing email subject: `{{first_name}} {{last_name}} || ID: {{Patient ID}} || {{tag_file.tag}}`, document attached.

> [!note] "tag names" date detour ≠ routing detour
> Don't confuse the Phase 8 **`tag names`** detour (which extracts a *date* per category into `tag_list_raw`) with the Phase 11 **`Detour based on category`** (which sends *emails*). They both switch on document category but do different jobs. The full tag list and which bucket each falls in: [[Tag Taxonomy]].

Related: [[11 — Final Routing Emails & Order Creation]], [[Email Notifications]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- Phase 8 classify `DETOUR` (`shouldExecuteAll=true`): `Clinical Document` / `Patient demo` / `Copay` → append to `Clinical document` / `patient demo` / `copay assist`.
- Phase 11 `DETOUR` "Detour based on category" (`shouldExecuteAll=true`): `Condition #5` Prescription → Order build; `Condition #1` copay set → `Detour based on medication` + `Detour for home location` (`home_location=='1424'`); `TOUCH`; `McKesson Documents`. Each non-Rx → `SEND_EMAIL` with `document` attached.

</details>
