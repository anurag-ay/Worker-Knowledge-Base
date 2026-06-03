---
title: Variable Glossary
type: reference
tags: [referral-intake, reference, variables]
---

# Reference: Variable Glossary

> [!summary] Plain English
> The most important variables in the workflow, what they mean, and where they come from. Variable names are reproduced exactly as in the workflow (including misspellings like `paitient_list` and `Presciption`), so you can search for them directly.

> [!tip] Looking for the full list?
> This page is the **curated highlights**. For the **complete data dictionary** — all 323 variables with types, write/read counts, and a dataflow diagram — see **[[Variable Map]]**.

## Control / decision variables
| Variable | Meaning |
|----------|---------|
| `Patient_Option` | The action: `Create Patient` / `Update Patient and Upload Document` / `Upload Document`. See [[Patient Option — Create vs Update vs Upload]] |
| `Continuity Patient` | `YES`/`NO` — is this continuing care? Drives the Continuity Worker spawn |
| `# Insurances ?` | Count of insurances 0–3. See [[Number of Insurances Logic]] |
| `Insurance Not in Weinfuse?` | `YES`/`NO` — human flag that the payor isn't in WeInfuse |
| `pri_ins_check` / `sec_ins_check` / `Ter_ins_check` | `TRUE` when that insurance tier needs adding/changing |
| `missing Info` | `Email` / `Phone Number` / `Email and Phone Number` — what contact info is absent |
| `clinical doc flag` | `TRUE` if the packet contains a clinical document |

## Identity / patient
| Variable | Meaning |
|----------|---------|
| `first_name`, `last_name`, `patient_middle_name`, `dob` | Core identity (DOB normalized to MM/DD/YYYY) |
| `Patient ID` | WeInfuse internal patient id (BT id) |
| `patient_identifier` | WeInfuse human-readable identifier (used as `IV{Patient ID}` in emails) |
| `location_id`, `home_location`, `home_location_state` | Clinic location id + state |
| `patient_lookup` | The selected existing-patient record (`.id`, `.homeLocationId`, `.identifier`, …) |
| `Get_patient_Extracted` | The full existing chart pulled from `get_patient` |

## Document / extraction
| Variable | Meaning |
|----------|---------|
| `tagged_pages` | The classified document pages (looped over repeatedly) |
| `tag_file` | The current page inside a loop (`.tag`, `.documentInfo`, `.desc`) |
| `tag_list_raw` / `tag_list` | Assembled list of `{tag, desc, date}` for upload |
| `PatientsOutputList` | Raw duplicate-search results; `[]` = no matches |
| `paitient_list` | *(sic)* `[{{PatientsOutputList}}]` — used by Dynamic Lookup |
| `Clinical document` / `patient demo` / `copay assist` | Per-bucket document lists for the spreadsheet |

## Insurance (per tier: primary / secondary / tertiary)
| Pattern | Meaning |
|---------|---------|
| `lookup_pri_ins` / `_sec_` / `_ter_` | Resolved payor from the lookup table |
| `extracted_pri_ins_name` / `_member` / `_group` | Insurance as currently **on file** (from get_patient) |
| `primary_insurance_policy` / `_group` / `_state` / `_relationship` | Extracted from the document |
| `insurer_first_name` / `sec_insurer_fname` / `ter_insurer_fname` | Subscriber names (note inconsistent naming across tiers) |

## Output assembly
| Variable | Meaning |
|----------|---------|
| `json_for_spreadsheet` (+ `_1/_2/_3`) | JSON row sent to the spreadsheet uploader |
| `body`, `subject` | The referral notification email content |
| `medication` / `medication-for-prescription` / `json medication` | Medication in various forms |
| `referral_provider_name`, `referral_provider_npi` | Resolved referring provider |
| `final_allergies` | `AL: {allergies}` or blank — written to chart `notes` |
| `order_obj`, `order_ent`, `result` (random id) | Rx Order construction (Phase 11) |

> [!warning] Spelling quirks (search as-is)
> `paitient_list`, `Presciption Flag` / `presciption_date`, `date_of_speciment_collection`, `dosc_flag` (date-of-specimen-collection), `dov_flag` (date-of-visit). These are how they appear in the source.

Related: [[Step Types Explained]], [[🏠 Home — Referral Intake Overview]].
