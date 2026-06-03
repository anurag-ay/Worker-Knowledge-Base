---
title: 08 — Document Date Tagging
type: phase
phase: 8
tags: [referral-intake, phase, documents]
---

# Phase 8 — Document Date Tagging

> [!summary] Plain English
> Before uploading documents to WeInfuse, the workflow builds a clean **list of documents with their dates and categories** (`tag_list_raw`). It also groups every document into three buckets — **Clinical, Patient Demographics, and Copay/Financial** — which later decides which tracking spreadsheet and which routing emails apply. The recurring pattern here: for each page, read its document type, pull the date out of the document, and if no valid date was found, blank it.

## Flow

```mermaid
flowchart TD
    PRE["Pre-checks:<br/>• medication-for-prescription<br/>• sex_lookup → .Sex<br/>• allergies → final_allergies (AL: ...)"] --> CLS["🔁 Loop: classify each page →<br/>Clinical document / Patient demo / Copay assist"]
    CLS --> DATES["🏷️ 'tag names' detour:<br/>per page, extract its Date,<br/>append {tag, desc, date} to tag_list_raw"]
    DATES --> N["➡️ Phase 9"]
```

## Pre-checks
- **Medication for prescription:** if `medication` resolved, `medication-for-prescription = medication.MEDICATION`.
- **Sex:** `Sex Detour` → if `sex_lookup` present, reduce it to `sex_lookup.Sex`.
- **Allergies:** an `Allergies` detour formats `final_allergies = "AL: {{allergies}}"` when allergies exist (else blank). Card name is set to reflect Create/Update/Upload.

## Clinical / Demo / Copay classification
A `LOOP` over `tagged_pages` runs a `Detour` (runs **all** matches) that appends each page to one of three lists:
- **Clinical document** — prescriptions, LOMN, clearance/ok-to-infuse letters, progress notes, labs, scans, vaccine/medication lists, screening, consults, pharmacy notes, referral & supporting docs… (also sets `clinical doc flag = TRUE`).
- **Patient demo** — Demographics, Insurance Card, Driver's License.
- **Copay assist** — PAD program docs, PATH VMC, ABN, EOB, summary of benefits, rebate, denied claim, etc.

These lists feed the **three spreadsheet variants** in [[09 — Spreadsheet Logging & Referral Email]]. Full tag-to-bucket mapping: [[Tag Taxonomy]].

## Date extraction ("tag names" detour)
The big `tag names` detour matches each page's `{{tag_file.tag}}` to a category (Financial, Others, Diagnostic/Imaging, Labs, Medication List, Insurance card, Demographics, Consults, Pharmacy Notes, Referral Copy, Supporting Medical Documentation, McKesson, Leqembi Screening, scan types, etc.). For each match it:
1. `FORMAT_TEXT` reads `{{tag_file.documentInfo}}` then its `.Date`.
2. A `Detour` checks if the date is empty/unresolved (`contains '{{'`).
   - Valid → **append** `{tag, desc, date}` to **`tag_list_raw`**.
   - Invalid → blank the date variable.

The result is `tag_list_raw`, a structured list used for the document upload loops in [[10 — WeInfuse Write-Back (Create-Update-Upload)]].

> [!note] Why dates matter
> WeInfuse's `add_document` call records a `received_date` and a description; capturing the **document's own date** (e.g. the date on a lab report) keeps the chart accurate rather than stamping everything with today's date.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- Pre: `DETOUR` "Detour" `medication for json` → `medication-for-prescription`; `LOOP` "Loop over tagged pages" with `CREATE_VARIABLES` "Tag List" (`tag_list = [{{tag_list_raw}}]`, `clinical doc flag`); `SAVE_STATE`; `DETOUR` "Sex Detour"; allergy detours set `final_allergies`.
- Classification `LOOP` "Loop" over `tagged_pages` → `DETOUR` (`shouldExecuteAll=true`) `Clinical Document` / `Patient demo` / `Copay` append to `Clinical document` / `patient demo` / `copay assist`.
- `DETOUR` "tag names" (first-match, ~19 conditions) → per-tag `FORMAT_TEXT` `*_doc_info = {{tag_file.documentInfo}}` + `*_date = {{*_doc_info.Date}}` + `DETOUR` empty-check → `UPDATE_VARIABLES` append to `tag_list_raw` or blank the date.
- `FORMAT_TEXT` "Format state to abb_state" earlier converts `patient_address_state → abbreviated_state` (State Abbreviated); `Emergency contact` builds `ec_name`.

**Next:** [[09 — Spreadsheet Logging & Referral Email]].

</details>

**← Previous:** [[07 — Insurance Normalization & Change Emails]] | **Next →** [[09 — Spreadsheet Logging & Referral Email]]
**See also:** [[Tag Taxonomy]]
