---
title: 00 — Triggers & Intake
type: phase
phase: 0
tags: [referral-intake, phase, trigger]
---

# Phase 0 — Triggers & Intake

> [!summary] Plain English
> This is where a referral **enters** the workflow. There are three entry points (email, manual upload, or the standard confirm-input). Whichever fires, the workflow lands on the same starting point: it captures the **document**, the **date received**, and the **referral source**, moves the case to the **"Search for Patients"** stage, and creates roughly **40 working variables** (flags, empty placeholders, option defaults) that the rest of the pipeline fills in.

## The three ways in

```mermaid
flowchart LR
    A["📧 receive email<br/>(EMAIL block)"] --> X
    B["📝 fill form<br/>(MANUAL block)<br/>Document, Date_received, Referral Source"] --> X
    C["✅ confirm input<br/>(main entry)"] --> X
    X["confirm input maps:<br/>document · date_received · referral_source"] --> S["Stage → Search for Patients"]
    S --> V["Create ~40 variables"]
    V --> N["➡️ Phase 1: Tagging & Extraction"]
```

- **`receive email`** — inbound email trigger (the EMAIL workflow block).
- **`fill form`** — a manual trigger where a person supplies `Document`, `Date_received`, and `Referral Source`.
- **`confirm input`** — the main pipeline root. It confirms/maps the three core inputs (`document`, `date_received`, `referral_source`) and hands off to the rest of the flow.

## What gets set up

The first stage update moves the case to **`Search for Patients`** (see [[Stages]]). Then two `CREATE_VARIABLES` steps initialize the workspace. The notable ones:

- **Option defaults:** `create_patient_options = "Create Patient"`, `Insurance Not in Weinfuse? = "NO"`.
- **Boolean-ish flags (Text "TRUE"/"FALSE"):** `dov_flag`, `dosc_flag`, and the scan flags `MRI Scan Flag`, `Amyloid Brain Scan Flag`, `CT Scan Flag`, `DEXA Flag`, `Colonoscopy Flag`, `Presciption Flag` — all start `FALSE` and get flipped on later if a matching document is present.
- **Empty placeholders:** `Patient ID`, `patient_identifier`, `patient_key`, `location_id`, `home_location_state`, `final_allergies`, `ICD10_codes`, `tag_list_raw`, insurance fields, etc.
- **Constants:** `batch_name = "Tennr Uploaded Documents"`, `true = "true"`, `false = "false"`, `same_as_billing_add = "true"`.

> [!note] Why so many "copy" / flag variables?
> Tennr has no central scratch state, so the workflow front-loads every variable it will need. Flags initialized to `FALSE` here are toggled `TRUE` during the page loop in [[04 — Patient Matching & Duplicate Search]]; empty placeholders get overwritten as data is extracted or resolved.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

**Root step:** `CONFIRM_INPUT` "confirm input" (`workflowBlockType: MAIN`, no `incomingId`).
Confirms `document`, `date_received`, `referral_source` (variable IDs map manual-input keys `Document`/`Date_received`/`Referral Source`).

**Alternate roots:** `RECEIVE_EMAIL` "receive email" (block `EMAIL`), `FILL_FORM` "fill form" (block `MANUAL`; form inputs `Document` [Doc], `Date_received` [Text], `Referral Source` [Text] → `input_list`).

**Sequence:**
1. `UPDATE_STAGE` → `Search for Patients` (stageId `8ade...` family).
2. `CREATE_VARIABLES` "Create Patient option, empty string, card name, and tax zone" — ~24 vars incl. all scan flags.
3. `CREATE_VARIABLES` "Create Variables for update/create patient chart" — `batch_name`, `toggle_true/false`, `patient_id`, `patient_key`, `same_as_billing_add`, `tag_list_raw`, `ICD10_codes`, `document_from`, `patient_identifier`.

**Next:** `TAG_PAGES` → [[01 — Page Tagging & AI Extraction]].

</details>

**Next phase →** [[01 — Page Tagging & AI Extraction]]
