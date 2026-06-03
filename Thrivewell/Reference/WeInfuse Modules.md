---
title: WeInfuse Modules
type: reference
tags: [referral-intake, reference, weinfuse, module]
---

# Reference: WeInfuse Modules

> [!summary] Plain English
> A **module** is a reusable mini-integration. This workflow imports **9 WeInfuse modules** — they're how it talks to the EHR (logging in, searching patients, creating/updating charts, adding insurance, uploading documents). Each is called via a `MODULE` step that maps local variables to the module's inputs and returns results under an output prefix.

## The 9 imported modules

| Module | Purpose | Used in |
|--------|---------|---------|
| `/ehr/weinfuse/login` | Authenticate a session (email, password, OTP) | [[03 — WeInfuse Login]] |
| `/ehr/weinfuse/get_locations` | List clinic locations / connectivity check | [[03 — WeInfuse Login]] |
| `/ehr/weinfuse/duplicate_patient_search` | Find possible existing patients | [[04 — Patient Matching & Duplicate Search]] |
| `/ehr/weinfuse/get_patient` | Pull an existing patient's full chart | [[05 — Existing-Chart Extraction (Get Patient)]] |
| `/ehr/weinfuse/get_appointments` | Retrieve a patient's appointments | [[04 — Patient Matching & Duplicate Search]] |
| `/ehr/weinfuse/create_patient` | Create a new patient chart | [[10 — WeInfuse Write-Back (Create-Update-Upload)]] |
| `/ehr/weinfuse/update_patient` | Update an existing chart | [[10 — WeInfuse Write-Back (Create-Update-Upload)]] |
| `/ehr/weinfuse/add_insurance_to_patient` | Add an insurance benefit to a chart | [[10 — WeInfuse Write-Back (Create-Update-Upload)]] |
| `/ehr/weinfuse/add_document` | Upload a document to a chart | Phases 10 (×3 loops) |

Plus a direct **`EHR_STEP`** "Partner API" using WeInfuse operation **`GET_PATIENT_ORDERS`** (not a module, a built-in EHR action) to pull existing medication orders.

## Key call signatures

### login
Inputs: `wi_email`, `wi_password`, `one_time_password`, `useProd`. (Dev path omits OTP; prod reads `credential.OTP`.) See [[Local Functions]].

### duplicate_patient_search
Inputs: `first_name`, `last_name`, `phone`, `dob`, `useProd`. Output prefix `Getpatients` → `Getpatients_patient_results`.

### get_patient
Inputs: `patientId`, `useProd`, `location_id`. Output `module_output_patient_result` → parsed into `Get_patient_Extracted`.

### create_patient ("Create New Patient - no Insurance")
~50 inputs: name/middle/DOB, `home_location_id`, phones, email, sex, SSN, gender identity, full address, emergency contact, `races`, `ethnicity`, `notes` (= allergies), `useProd`, `skip_eligibility_check=false`. **Does not** include insurance (added separately). Returns `module_create_patient_id`, `module_create_patient_identifier`.

### update_patient
Inputs: `patient_id`, name, `ssn`, `email`, phones, address, emergency contact, middle initial, `races`, `ethnicity`, `sex`, `notes`, `useProd`, `location_id`.

### add_insurance_to_patient
Inputs: `insurance_payor_name`, `insurance_member_id`, `patient_id`, `insurance_type` (Primary/Secondary/Tertiary), `insurance_subscriber_responsible_party`, `with_benefit=FALSE`, `location_id`, `skip_eligibility_check=false`. ⚠️ Currently gated off on update (see [[10 — WeInfuse Write-Back (Create-Update-Upload)]]).

### add_document
Inputs: `patient_id`, `description`, `file_variable_name=document`, `from` (referral source), `category` (file tag), `received_date`, `document` (= `tag_file`), `useProd`, `location_id`. Called once per page inside upload loops.

> [!info] `useProd` everywhere
> Almost every module call passes `useProd = true` (live WeInfuse). The login function decides dev vs prod via `is_prod`; the rest of the workflow assumes production.

---

<details>
<summary><b>🔧 Technical detail — module IDs</b></summary>

| Module | parentModuleId |
|--------|----------------|
| update_patient | `2ac59b3e-2f6f-4da1-9da4-6d6c1e6875c4` |
| duplicate_patient_search | `335c180a-2fba-4844-ac66-daf821c68821` |
| add_insurance_to_patient | `34f52258-f6d8-4610-81c2-daff947c2d38` |
| get_patient | `3d155f47-567c-4e0e-a322-e51b9f713f7c` |
| login | `3e91348c-d256-4aab-8fb5-73be87ddbf62` |
| create_patient | `44eba4dd-cc9a-426f-8d6a-2dd4a0c711c6` |
| get_appointments | `4a592344-48c5-4f61-9ca5-e14e1f33b3d8` |
| get_locations | `b5938ccd-e632-451c-b860-aa6860cbb3d2` |
| add_document | `bc9d8aa8-f7e9-4982-8eed-2a08b0bce806` |

Each `MODULE` step references the id, sets `useDraft=false`, `outputVariablePrefix`, and `inputVariableMappings` (`moduleInputVariableName ← localVariableName`).

</details>
