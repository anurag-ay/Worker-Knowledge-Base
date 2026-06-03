---
title: 10 — WeInfuse Write-Back (Create/Update/Upload)
type: phase
phase: 10
tags: [referral-intake, phase, weinfuse, write]
---

# Phase 10 — WeInfuse Write-Back (Create / Update / Upload)

> [!summary] Plain English
> This is where the workflow **actually changes WeInfuse**. After re-logging in, it branches on the chosen `Patient_Option` into one of three actions: **Create** a brand-new patient, **Update** an existing patient (and add any new insurance), or just **Upload** documents. All three paths end by **uploading the tagged documents** to the patient's chart, one page at a time.

## Flow

```mermaid
flowchart TD
    LOGIN["Re-login to WeInfuse"] --> CU{"Detour for create update"}
    CU -->|Create Patient| CREATE["create_patient module<br/>(full demographics, no insurance)"]
    CU -->|Update Patient| UPDATE["update_patient module"]
    CU -->|Upload Document| UPLOADONLY["(documents only)"]
    CREATE --> CUPLOAD["🔁 Loop: add_document per page<br/>then detect missing email/phone"]
    UPDATE --> ADDINS["Add insurance per tier<br/>(only if location state = TN)"]
    ADDINS --> UUPLOAD["🔁 Loop: add_document per page"]
    UPLOADONLY --> OUPLOAD["🔁 Loop: add_document per page"]
    CUPLOAD --> N["➡️ Phase 11"]
    UUPLOAD --> N
    OUPLOAD --> N
```

Which option you're on is decided earlier — see [[Patient Option — Create vs Update vs Upload]].

## Create Patient
- 5-second `DELAY` (let the session settle), then `create_patient` module (`/ehr/weinfuse/create_patient`) with a **very large field map**: name, middle initial, DOB, home location, phones, email, sex, SSN, full address, emergency contact, race/ethnicity, notes (= `final_allergies`), `useProd=true`, `skip_eligibility_check=false`. *(Insurance is added separately, not in this call.)*
- Captures `Patient ID` and `patient_identifier` from the response.
- **Upload loop:** for each tagged page, build `file_tag`/`file_description` from `tag_list` and call `add_document`.
- **Missing-info detection:** if email and/or mobile phone are empty, set `missing Info` to `"Email"`, `"Phone Number"`, or `"Email and Phone Number"` (used by the referral email variants).

## Update Patient
- 5-second `DELAY`, then `update_patient` module (`/ehr/weinfuse/update_patient`) refreshing name, SSN, email, phones, address, emergency contact, middle initial, race/ethnicity, sex, notes, `location_id`.
- **Add insurance:** `Detour to fill insurance` adds primary/secondary/tertiary via `add_insurance_to_patient` — but **only when `*_ins_check == TRUE` AND the existing patient's home location state is `TN`**. Each tier sends `insurance_payor_name`, `member_id`, `insurance_type` (Primary/Secondary/Tertiary), subscriber responsible party, `with_benefit=FALSE`.
- **Upload loop:** same `add_document` loop as above.

## Upload Document only
- Stage → `Upload Documents`, 5-second `DELAY`, then just the `add_document` loop.

> [!warning] The "This step doesn't run" guard
> On the Update path the add-insurance logic sits behind a detour literally named **"This step doesn't run"** with condition `1 is equal to '0'` (always false). This is a **deliberate kill-switch** — the add-insurance block is currently disabled in production. Worth knowing if someone asks "why isn't insurance being added on update?"

> [!note] TN-only insurance add
> Even within that block, insurance is only added when the patient's home location state is **Tennessee (`TN`)** — a business rule likely tied to where eligibility checks are configured.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `LOCAL_FUNCTION` "Call Login module" (re-auth) → `DETOUR` "Detour for create update" (first-match on `Patient_Option`).
- **Create Patient:** `CREATE_VARIABLES` PAPI booleans → `DELAY 5s` → `DETOUR` (else) → `MODULE` "Create New Patient - no Insurance" `/ehr/weinfuse/create_patient` (~50 inputs) ; `Patient ID = {{module_create_patient_id}}`, `patient_identifier = {{module_create_patient_identifier}}`; `PARSE_NUMBER` index → `UPDATE_STAGE Upload Documents` → `LOOP` "Loop to add documents" (`file_tag`, `file_description`, `MODULE` `/ehr/weinfuse/add_document`, `MATH index+1`); then `Detour for missing info` sets `missing Info`.
- **Update Patient:** `CREATE_VARIABLES` PAPI → `DELAY 5s` → `MODULE` "Call Update Patient Module" `/ehr/weinfuse/update_patient` → `PARSE_NUMBER` → `DETOUR` "This step doesn't run" (`1 == '0'`, never true) → `Detour to fill insurance` (`shouldExecuteAll=true`): `primary/secondary/tertiary` require `*_ins_check == 'TRUE' AND saved_text_home_location_of_existing_patient.state == 'TN'` → `LOCAL_FUNCTION` Inline Documentation + `FORMAT_TEXT` type + `MODULE` `/ehr/weinfuse/add_insurance_to_patient`. Else → `UPDATE_STAGE Upload Documents` → `LOOP` "Loop to upload documents" (add_document, index_var_2).
- **Upload Document:** `UPDATE_STAGE Upload Documents` → `PARSE_NUMBER` index_var_1 → `DELAY 5s` → `LOOP` add_document.

Modules used: [[WeInfuse Modules#create_patient|create_patient]], [[WeInfuse Modules#update_patient|update_patient]], [[WeInfuse Modules#add_insurance_to_patient|add_insurance_to_patient]], [[WeInfuse Modules#add_document|add_document]].

**Next:** [[11 — Final Routing Emails & Order Creation]].

</details>

**← Previous:** [[09 — Spreadsheet Logging & Referral Email]] | **Next →** [[11 — Final Routing Emails & Order Creation]]
**See also:** [[Patient Option — Create vs Update vs Upload]], [[WeInfuse Modules]]
