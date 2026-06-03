---
title: 04 — Patient Matching & Duplicate Search
type: phase
phase: 4
tags: [referral-intake, phase, weinfuse, matching]
---

# Phase 4 — Patient Matching & Duplicate Search

> [!summary] Plain English
> Now the workflow figures out **whether this patient already exists in WeInfuse**. It searches for duplicates by name + DOB + phone, scans the document pages to set "what kinds of documents are here" flags, looks up reference data (medication, insurance, provider, location, sex), and then forks into two worlds: **New Patient** (nothing found → create) or **Existing patient** (a human picks the right match and the workflow pulls their appointments/orders).

## Flow

```mermaid
flowchart TD
    PS["Patient Step (MATCH_GIVEN)<br/>wrapped in Try/Catch"] --> DS["duplicate_patient_search module<br/>→ PatientsOutputList"]
    DS --> STAGE["Stage → Duplicate Patient Check"]
    STAGE --> LOOP["🔁 Loop over tagged pages<br/>set flags: lab/progress note/MRI/CT/<br/>Amyloid/DEXA/Colonoscopy/Prescription"]
    LOOP --> SRCH["🔎 Search lookups:<br/>medication, pri/sec/ter insurance,<br/>provider, home location, sex"]
    SRCH --> SEL{"Select Patient"}
    SEL -->|PatientsOutputList == empty| NEW["🆕 New Patient<br/>Patient_Option = Create Patient<br/>Continuity = NO"]
    SEL -->|matches exist| EXIST["👥 Existing patients"]
    EXIST --> DL["Dynamic Lookup → patient_lookup"]
    DL --> VAL["✅ VALIDATE (human):<br/>pick patient + confirm option + flags"]
    VAL --> LOGIN["Re-login to WeInfuse"]
    LOGIN --> BT{"Update BT ID"}
    BT -->|Update/Upload| IDS["Set Patient ID, location_id,<br/>identifier, names from lookup<br/>→ pull appointments & orders"]
    BT -->|Create Patient| CARD["Set card name, Continuity=NO"]
    NEW --> NEXT
    IDS --> NEXT
    CARD --> NEXT
    NEXT["➡️ Phase 5 / 6"]
```

## Duplicate search
- **`Patient Step` (MATCH_GIVEN)** inside a **Try/Catch** — Tennr's native patient-matching attempt on `first_name` / `last_name` / `dob`.
- **`duplicate_patient_search` module** (WeInfuse) by `first_name`, `last_name`, `phone`, `dob` → results land in `PatientsOutputList` (only if the result isn't an empty list marker).
- Stage moves to **`Duplicate Patient Check`**.

## Document-type flags (the page loop)
A `LOOP` over `tagged_pages` inspects each page's tag and flips flags:
- **Lab Results / Lab orders** → `dosc_flag = TRUE`
- **Progress Notes** → `dov_flag = TRUE`
- **MRI Scans** → `MRI Scan Flag`; **PET/CT Amyloid Brain Scan** → `Amyloid Brain Scan Flag`; **CT Scan** → `CT Scan Flag`; **DEXA** → `DEXA Flag`; **Colonoscopy** → `Colonoscopy Flag`; **Prescription** → `Presciption Flag`.

These flags (and their `copy_*` snapshots) drive later validation and date-tagging.

## Reference lookups (`SEARCH_FOR_MATCH`)
One step resolves several lookups against Tennr tables (see [[Lookup Tables]]): `medication`, `lookup_pri_ins` / `lookup_sec_ins` / `lookup_ter_ins` (insurance payors), `lookup_provider`, `home_location`, `sex_lookup`.

## The fork — New vs Existing
The **`Select Patient`** detour decides the path. Full logic in [[Select Patient — New vs Existing]]:
- **New Patient** (`PatientsOutputList == "[]"`): set `Patient_Option = "Create Patient"`, `Continuity Patient = "NO"`, card name.
- **Existing patients**: `DYNAMIC_LOOKUP` builds `patient_lookup` from the candidate list; a `VALIDATE` step lets a human **select the patient and the action** (Create / Update+Upload / Upload). Then re-login and the **Update BT ID** detour:
  - **Update/Upload** → copy `id`, `homeLocationId`, `identifier`, `firstName`, `lastName` from the selected match into working vars, then call **`get_appointments`** + the **GET_PATIENT_ORDERS** partner API, parse the orders/medications into `order_list`, and stage → **Continuity Decision** with another validation.
  - **Create Patient** → just set the card name and `Continuity = NO`.

> [!note] Appointments & orders pull
> For existing patients on the Update/Upload path, the workflow fetches the patient's WeInfuse **appointments** and **orders** (order id, dates, indication code, provider, medications) so staff can make a continuity decision. This is read-only context, not written back here.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `TRY_CATCH_BLOCK` "Try Catch Block for Patient Step" (`caught_error`) → `PATIENT_STEP` "Patient Step" `type=MATCH_GIVEN` (fn/ln/dob).
- `MODULE` "Call duplicate patient search" `/ehr/weinfuse/duplicate_patient_search` prefix `Getpatients`; output gate: `Detour to update patient list` sets `PatientsOutputList = {{Getpatients_patient_results}}` only if the result `does not contain 'List:'`.
- `FORMAT_TEXT` `paitient_list = [{{PatientsOutputList}}]` *(note: variable spelled `paitient_list`)*, `patient_list_length`.
- `LOOP` "Loop to check lab order and progress note" over `tagged_pages` with a `Detour for flag` (conditions on `{{tag_file.tag}}`) → sets the flags above; then `copy_*` snapshots created.
- `SEARCH_FOR_MATCH` "Search for Matches": tables `3dd47fe3…`(medication), `760ca115…`(insurance ×3 + extracted), `65a9f5b3…`(provider), `cda1172d…`(home location), `75f65162…`(sex). See [[Lookup Tables]].
- `DETOUR` "Select Patient": `New Patient` = `{{PatientsOutputList}} == '[]'`; `Existing patients` is the else path → `DYNAMIC_LOOKUP` "Dynamic Lookup Patient" (`lookupTable={{paitient_list}}` → `patient_lookup`) → `VALIDATE` "validate patient option , select patient , tagged pages" → `LOCAL_FUNCTION` login → `DETOUR` "Update BT ID" (`Update/Upload` vs `Create Patient`).
- Existing/Update path: `UPDATE_VARIABLES` "Update Ids" pulls from `patient_lookup.*`; `DETOUR` "Detour" `Get Appointment` → `MODULE` `/ehr/weinfuse/get_appointments` + `EHR_STEP` `GET_PATIENT_ORDERS`; orders parsed via `PARSE_ARRAY` + `LOOP`.

**Next:** existing → [[05 — Existing-Chart Extraction (Get Patient)]]; both paths converge at [[06 — Insurance Count & Human Validation]].

</details>

**← Previous:** [[03 — WeInfuse Login]] | **Next →** [[05 — Existing-Chart Extraction (Get Patient)]]
**See also:** [[Select Patient — New vs Existing]], [[Patient Option — Create vs Update vs Upload]]
