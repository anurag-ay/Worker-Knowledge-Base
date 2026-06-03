---
title: Detour Index (All 100)
type: reference
tags: [referral-intake, reference, detour, complete]
---

# Reference: Detour Index — All 100 Branches

> [!summary] Plain English
> The workflow contains **exactly 100 `DETOUR` steps** (the branch/switch points). The phase and decision notes explain the important ones in context; **this page lists every single one** with its exact conditions, so nothing is left undocumented. Numbers `[001]`–`[100]` are the order they're reached in an execution traversal.

> [!info] How to read a detour
> - **first-match** = a switch; the first condition that's true wins, others are skipped. **ALL** = every true condition's branch runs (`shouldExecuteAll`).
> - A branch whose condition is `'' is equal to ''` or `1 is equal to '1'` is an **always-true** default/sentinel; `1 is equal to '0'` is an **always-false kill-switch**.
> - The `is empty '' OR contains '{{'` idiom means **"this value is missing"** — see [[Design Rationale & Patterns]].
> - Every detour also has an implicit **else/default** path (the child tagged with no condition) — see [[Step Types Explained]].

---

## Phase 2 — Test-Env & DOB → [[02 — Test-Env, DOB & First Validation]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 001 | Detour to set Test Env | first | `Tennr Email`: `{{curr_user_email}} contains '<NO LONGER TESTING>@tennr'` |
| 002 | Detour if DOB not empty | first | `DOB Not Empty`: `{{dob}} != ''` |

## Phase 4 — Patient Matching → [[04 — Patient Matching & Duplicate Search]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 003 | Detour *(Get Duplicate Patients)* | first | `1 == '1'` (always-on gate to run the duplicate search) |
| 004 | Detour to update patient list | first | `Patient list not empty`: `{{formatted_text_5}} does not contain 'List:'` |
| 005 | Detour for flag | first | `Lab order`: tag = `Lab Results`/`Lab orders` · `Progress Note`: tag=`Progress Notes` · `#3` MRI · `#4` PET/CT Amyloid · `#5` CT Scan · `#6` DEXA · `#7` Colonoscopy · `#8` Prescription → sets the matching scan/visit flag |
| 006 | Select Patient | first | `New Patient`: `{{PatientsOutputList}} == '[]'` · `Existing patients`: (selected/else). See [[Select Patient — New vs Existing]] |

### Existing-patient sub-branches (reached via Select Patient → Update BT ID)
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 095 | Update BT ID | first | `Update/Upload`: `Patient_Option ∈ {Update Patient and Upload Document, Upload Document}` · `Create Patient`: `== 'Create Patient'` |
| 096 | Detour *(Get Appointment)* | first | `1 == '1'` (always-on → calls `get_appointments` + GET_PATIENT_ORDERS) |
| 097 | Detour *(Empty Birthdate)* | first | `Empty Birthdate`: `{{dob}} == ''` → backfill `dob` from `patient_lookup.dob` |
| 098 | Detour to separate update and upload | first | `Update and Upload`: `== 'Update Patient and Upload Document'` · `Upload Document`: `== 'Upload Document'` → sets card name / continuity stage |
| 099 | Detour *(orders error)* | first | `{{caught_error_1}} == 'true'` → set `appointment = 'No Appointments Found'` |

## Phase 5 — Existing-Chart Extraction → [[05 — Existing-Chart Extraction (Get Patient)]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 007 | Detour for patient chart information | first | `Existing`: `{{Patient_Option}} != 'Create Patient'` |
| 008 | Detour *(Get Patient)* | first | `1 == '1'` (always-on → calls `get_patient`) |

**Guard cascade (009–026)** — each reads one chart field and **blanks it if missing** (`is empty '' OR contains '{{'`). This is the repeated pattern from [[Design Rationale & Patterns]]:
| # | Field checked |
|---|---------------|
| 009 | `extracted_email` |
| 010 | `extracted_mobile_phone` |
| 011 | `extracted_home_phone` |
| 012 | `extracted_address_line1` |
| 013 | `extracted_address_line2` |
| 014 | `extracted_city` |
| 015 | `extracted_state` |
| 016 | **Null zip** — `extracted_zip is empty 'null' AND does not contain '{{'` (note: checks the literal string `null`) |
| 017 | `extracted_pri_ins_member` |
| 018 | `extracted_pri_ins_group` |
| 019 | `extracted_pri_ins_name` |
| 020 | `extracted_sec_ins_member` |
| 021 | `extracted_sec_ins_group` |
| 022 | `extracted_sec_ins_name` |
| 023 | `extracted_ter_ins_member` |
| 024 | `extracted_ter_ins_group` |
| 025 | `extracted_ter_ins_name` |
| 026 | `extracted_ssn` |

## Phase 6 — Insurance Count & Validation → [[06 — Insurance Count & Human Validation]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 027 | Detour for no of insurance | first | `ter ins not empty` → 3 · `sec ins not empty` → 2 · `pri ins not empty` → 1 · `1=1` → 0. See [[Number of Insurances Logic]] |
| 028 | Patient Validate | first | `Create chart Patient`: `PatientsOutputList == '[]' OR Patient_Option == 'Create Patient'` · `Update Chart`: `== 'Update Patient and Upload Document'` |
| 031 | Create Patient override | first | `Patient Lookup is empty`: `{{patient_id_lookup}} is empty ''` → force `Create Patient` |

## Phase 7 — Insurance Normalization → [[07 — Insurance Normalization & Change Emails]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 032 | Detour for Insurance lookup based on number | first | `2 ins`/`1 ins`/`0 ins`/`3 ins` on `{{# Insurances ?}}` → set `lookup_*_ins` names |
| 033 | Detour condition for self relationship | **ALL** | `Self Primary/Secondary/Ter Ins`: each `*_insurance_relationship == 'Self'` → copy patient → subscriber. See [[Self-Relationship Subscriber Copy]] |
| 034 | Detour to send email for adding insurance | first | `Insurance missing in weinfuse`: `{{Insurance Not in Weinfuse?}} == 'YES'` → email Qiara/Rachel/Peta |
| 035 | Detour for Home location | **ALL** | `home location`: `{{home_location}}` present · `referral provider`: `{{lookup_provider}}` present → set state/provider vars |
| 036 | Detour for card name | first | `Create Patient` / `Update Patient` / `Upload Document` on `Patient_Option` → set card label |
| 037 | Detour To check if we need to add new insurance | **ALL** | `Pri/sec/ter insurance`: `lookup_*_ins` present **AND** `Patient_Option == 'Update Patient and Upload Document'` |
| 038 | Detour to see if ins matches *(secondary)* | first | `Extracted ins not empty`: `extracted_sec_ins_name` present · `1=1` (else→send change email) |
| 039 | Detour to check if update ins needed *(secondary)* | first | `Update Insurance`: `{{lookup_sec_ins}} != '{{extracted_sec_ins_name}}'` → email |
| 040 | Detour to see if ins matches *(tertiary)* | first | `Extracted ins not empty`: `extracted_ter_ins_name` present · `1=1` |
| 041 | Detour to check if update ins needed *(tertiary)* | first | `Update Insurance`: `{{lookup_ter_ins}} != '{{extracted_ter_ins_name}}'` → email |
| 042 | Detour to see if ins matches *(primary)* | first | `Extracted ins not empty`: `extracted_pri_ins_name` present · `1=1` |
| 043 | Detour to check if update ins needed *(primary)* | first | `Update Insurance`: `{{lookup_pri_ins}} != '{{extracted_pri_ins_name}}'` → email |

## Phase 8 — Document Date Tagging → [[08 — Document Date Tagging]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 029 | Detour *(medication for json)* | first | `{{medication}}` present → `medication-for-prescription` |
| 030 | Sex Detour | first | `Sex lookup not empty`: `{{sex_lookup}} is not empty ''` → reduce to `.Sex` |
| 044 | Detour for empty tag list | first | `Tag List empty`: `{{tag_list}} == '[List:' AND {{tag_list[0]}}` present · `#2`: `{{medication}}` missing → blank medication |
| 045 | Detour *(race)* | first | `race is not empty`: `{{race}}` present → append to `race_list` |
| 046 | Detour for specialty pharmacies mail | first | `Specialty Pharmacies not empty`: `{{specialty_pharmacies}}` present → email tyler/apasagday |
| 047 | Detour *(medication for json #2)* | first | `{{medication}}` present → `json medication` |
| 048 | Detour *(Clinical/Demo/Copay classify)* | **ALL** | `Clinical Document` / `Patient demo` / `Copay` — large tag lists → append to bucket lists. See [[Document Category Routing]] |
| 070 | Allergies *(update path)* | first | `allergy not empty` → `final_allergies = 'AL: …'` · `1=1` → blank |
| 071 | Allergies *(create path)* | first | `allergy not empty` → `final_allergies = 'AL: …'` · `1=1` → blank |
| 072 | **tag names** | first | 19 conditions mapping each tag → category (Financial, Others, Diagnostic/Imaging, Labs, Medication List, Insurance card, Demographics, Amyloid #9, CT #10, DEXA #11, Colonoscopy #12, Other #13, Leqembi #14, Consults, Pharmacy Notes, Referral Copy, Supporting Med Docs, McKesson #19) |

**Per-category date guards (073–094)** — each follows `tag names`, reading `{tag}_date` and **blanking it if missing** (`is empty '' OR contains '{{'`). Append-to-`tag_list_raw` happens on the else branch:
| # | Date variable checked | # | Date variable checked |
|---|----------------------|---|----------------------|
| 073 | `formatted_text_18_3` (Leqembi) | 084 | `formatted_text_12_1` (Financial) |
| 074 | `formatted_text_16_1` (Med List) | 085 | `formatted_text_13_1` (Consults sample) |
| 075 | `formatted_text_18_2` (Other) | 086 | `consults_outside_rec_date` |
| 076 | `formatted_text_13_2` (Demographics) | 087 | `pharmacy_notes_date` |
| 077 | `formatted_text_13` (Labs) | 088 | `referral_copy_date` |
| 078 | `formatted_text_15` (Amyloid) | 089 | `supporting_medical_documents_date` |
| 079 | `formatted_text_17` (DEXA) | 090 | **Others sub-switch**: `Progress Notes` / `Prescription` / else |
| 080 | `formatted_text_18` (Colonoscopy) | 091 | `formatted_text_1_1` (Progress Notes date) |
| 081 | `formatted_text_12` (Diagnostic/MRI) | 092 | `formatted_text_1_1_1` (Prescription date) |
| 082 | `formatted_text_16` (CT) | 093 | `formatted_text_15_1` (Others else date) |
| 083 | `formatted_text_17_1` (Insurance card) | 094 | `mckesson_documents_date` |

## Phase 9 — Spreadsheet & Email → [[09 — Spreadsheet Logging & Referral Email]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 049 | Detour *(Condition #1)* | first | `'' == ''` (always-on wrapper) |
| 050 | Detour *(Create/Update/Upload)* | first | `1 == '1'` (always-on wrapper) |
| 051 | Detour *(Condition #1)* | first | `{{Patient_Option}} != 'Create Patient'` |
| 052 | Detour for continuity patient | first | `Not a continuity patient`: `Continuity Patient == 'NO'` · `Continuity patient`: `== 'YES'` |
| 053 | 🌲 SEND EMAIL 🌲 | **ALL** | `'' == ''` (always-on → build referral email) |
| 054 | Detour *(missing info/insurance)* | **ALL** | `No missing info` / `Missing info exist` / `Missing Insurance in Weinfuse`. See [[Missing Info & Missing Insurance Email Variants]] |
| 055 | Detour *(missing info sub-split)* | **ALL** | `#1`: `missing Info == ''` · `#2`: `missing Info != ''` |
| 056 | Detour *(create vs existing)* | first | `#1`: `Patient_Option == 'Create Patient'` · `#2`: `!= 'Create Patient'` |
| 057 | Detour *(bucket present)* | **ALL** | `#1` Clinical document · `#2` patient demo · `#3` copay assist — each present (not empty/`{{`/`List:`) → spreadsheet variant |
| 058 | Detour *(continuity clinical)* | first | `{{clinical doc flag}} == 'TRUE'` → spawn Continuity Worker |
| 059 | Detour *(searchAnswer)* | first | `{{searchAnswer}}` present (not `List`) → set `home_location_state` |

## Phase 10 — WeInfuse Write-Back → [[10 — WeInfuse Write-Back (Create-Update-Upload)]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 060 | Detour for create update | first | `Create Patient` / `Update Patient` / `Upload Document` on `Patient_Option` → routes the write action |
| 061 | Detour *(Condition #2)* | first | `'' == ''` (always-on wrapper before create) |
| 062 | Detour for missing info | first | `Email is empty`: `patient_email` missing · `Mobile No empty`: `patient_mobile_phone` missing |
| 063 | Detour to check phone number | first | `mobile no is not empty`: `patient_mobile_phone` missing · `#2` else → set `missing Info = 'Email…'` |
| 064 | Detour *(email empty)* | first | `#1`: `patient_email` missing · `#2` else → set `missing Info` |
| 065 | **This step doesn't run** | first | `1=0`: `1 == '0'` — **always-false kill-switch** disabling the insurance-add block |
| 066 | Detour to fill insurance | **ALL** | `primary/secondary/tertiary`: `*_ins_check == 'TRUE' AND saved_text_home_location_of_existing_patient.state == 'TN'` → `add_insurance_to_patient` |

## Phase 11 — Final Routing & Order → [[11 — Final Routing Emails & Order Creation]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 067 | Detour based on category | **ALL** | `#1` copay/financial set → email · `TOUCH`: `TOUCH Authorization/Denial` → neuro@ · `#3` (broad not-equal set) · `McKesson Documents` → email · `#5` `Prescription` → build Order. See [[Document Category Routing]] |
| 068 | Detour for home location | first | `Home location = 1424`: `{{home_location}} == '1424'` → email aponce/aoakes |
| 069 | Detour based on medication | first | `medication = Tepezza`: `{{json medication}} == 'Tepezza'` · `medication is not Tepezza`: `{{medication}} != 'Tepezza'` |

## Phase 3 — Login function → [[03 — WeInfuse Login]] / [[Local Functions]]
| # | Name | Mode | Conditions |
|---|------|------|-----------|
| 100 | Detour : Login | first | `Dev Environment`: `{{is_prod}} == 'false'` · `Staging OR Production Environment`: `{{is_prod}} == 'true'` |

---

> [!note] Coverage check
> 100 of 100 detours listed. The 59 generically-named "Detour" steps are mostly the **guard cascades** (009–026, 073–094) and **always-on wrappers** (003, 008, 049, 050, 061) — repetitive by design, documented here individually and as patterns in [[Design Rationale & Patterns]].

**See also:** [[Step Types Explained]], [[Design Rationale & Patterns]], [[Variable Map]]
