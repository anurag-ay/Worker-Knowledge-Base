---
title: 02 — Test-Env, DOB & First Validation
type: phase
phase: 2
tags: [referral-intake, phase, validation]
---

# Phase 2 — Test-Env, DOB & First Validation

> [!summary] Plain English
> Three quick housekeeping steps before talking to WeInfuse: (1) if a **Tennr employee** triggered the run, swap in a **fake test patient** so test runs never create real charts; (2) **standardize the date of birth** into `MM/DD/YYYY`; (3) pause for the **first human validation** — a person confirms the patient's name, DOB, and phone are correct.

## Flow

```mermaid
flowchart TD
    D0["Format current date → MM/DD/YYYY"] --> T{"Is trigger user a<br/>Tennr email?"}
    T -->|Yes| TEST["Override to TEST PERSON<br/>first=Test, last=Person, dob=08/18/1958"]
    T -->|No| DOB{"Is DOB present?"}
    DOB -->|Yes| FMT["Format DOB → MM/DD/YYYY"]
    DOB -->|No / already set| V["✅ VALIDATE (human):<br/>name, DOB, phone, affiliation"]
    TEST --> V
    FMT --> V
    V --> N["➡️ Phase 3: WeInfuse Login"]
```

## Test-environment override
`Detour to set Test Env` checks: does `{{curr_user_email}}` **contain** a Tennr address? If yes, it overwrites `first_name = "Test"`, `last_name = "Person"`, `dob = "08/18/1958"`. This guarantees test runs operate on a known dummy patient instead of a real referral. *(In the live config the match string is annotated "NO LONGER TESTING," so in production this branch effectively never fires.)*

## DOB formatting
`Detour if DOB not empty` → if `{{dob}}` is set, `Format DOB` converts it to **MDY Slashes** (`MM/DD/YYYY`) via a date-format transform, then `dob` is overwritten with the clean value. If DOB is empty, it skips straight to validation.

## First human validation (`VALIDATE`)
"Validate Name/DOB/Phone" pauses the workflow for a human to confirm:
- **Required:** `tagged_pages`, `first_name`, `last_name`, `dob`
- **Optional:** `patient_mobile_phone`, `document_from` (affiliation)

> [!info] What "VALIDATE" means in Tennr
> A `VALIDATE` step is a **human-in-the-loop checkpoint**. The workflow pauses and a person reviews/edits the listed fields in Tennr's UI before it continues. Required fields must be filled. See [[Step Types Explained]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `FORMAT_TEXT` "Format curr date" (mode `Variable`): `curr_date → current_date` as `MDY Slashes`.
- `DETOUR` "Detour to set Test Env": condition `Tennr Email` = `{{curr_user_email}} contains '<NO LONGER TESTING>@tennr'`. Matched branch overwrites test identity then `PATH_END`. Else → next detour.
- `DETOUR` "Detour if DOB not empty": condition `DOB Not Empty` = `{{dob}} is not equal to ''`. Matched → `FORMAT_TEXT` "Format DOB" (`dob → formatteddob`, MDY Slashes) → `UPDATE_VARIABLES` `dob = {{formatteddob}}`. Else → VALIDATE.
- `VALIDATE` "Validate Name/DOB/Phone": entries as above.

**Next:** `LOCAL_FUNCTION` "Call Login module" → [[03 — WeInfuse Login]].

</details>

**← Previous:** [[01 — Page Tagging & AI Extraction]] | **Next →** [[03 — WeInfuse Login]]
