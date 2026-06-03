---
title: Variable Map (Data Dictionary)
type: reference
tags: [referral-intake, reference, variables, data-dictionary]
---

# Reference: Variable Map (Data Dictionary)

> [!summary] Plain English
> This is the **complete inventory** of every variable in the workflow — **323 distinct variables** — grouped into 14 functional families, with each one's type, how often it's written/read, its initial value, and what it actually means. Use it to answer "what is `{{x}}` and where does it come from?" The friendlier subset lives in [[Variable Glossary]]; this is the exhaustive version.

## How to read this map

- **Type** — `Text`, `Option` (dropdown), `List of Text`, `Object:*`/`Entity:*` (structured), `Text(extracted)` (filled by AI extraction in [[01 — Page Tagging & AI Extraction]]), `—` (external: a trigger input, module output, or loop item — never declared as a workflow variable).
- **w / r** — number of steps that **write** / **read** it. High-write variables are accumulators or status labels; high-read variables are central state.
- **init** — the initial value if explicitly created via `CREATE_VARIABLES`.
- Names are reproduced **exactly**, including spaces (`# Insurances ?`), punctuation, and misspellings (`paitient_list`, `Presciption`, `date_of_speciment_collection`). Search for them as-is.

## Dataflow at a glance

```mermaid
flowchart TD
    EXT["External inputs<br/>document · date_received · referral_source · curr_user_email"]
    EXT --> AI["AI extraction (Text-extracted)<br/>name/dob/address/insurance/clinical fields"]
    AI --> LK["Lookup-resolved<br/>lookup_*_ins · lookup_provider · home_location · sex_lookup · medication"]
    LK --> STATE["Decision state<br/>Patient_Option · # Insurances ? · *_ins_check · flags · missing Info"]
    AI --> GUARD["Existing-chart guards<br/>Get_patient_Extracted → extracted_*"]
    GUARD --> STATE
    STATE --> OUT["Output assembly<br/>body · subject · json_for_spreadsheet* · tag_list_raw"]
    OUT --> WI["WeInfuse write-back<br/>module_create_* · module_output_* · Patient ID · patient_identifier"]
    WI --> ORD["Order entities<br/>patient_obj · order_obj · medication_object · doc"]
```

---

## 01 · Identity (12)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `first_name` | Text | 3/9 | Patient first name (AI-extracted; overwritten by test-env, DOB-DOB lookup, or `patient_lookup`) |
| `last_name` | Text | 3/9 | Patient last name |
| `patient_middle_name` | Text(extracted) | 1/1 | Middle name / initial → `create_patient.middle_initial` |
| `dob` | Text | 4/10 | Date of birth, normalized to `MM/DD/YYYY` (see [[02 — Test-Env, DOB & First Validation]]) |
| `sex` | Text(extracted) | 1/1 | Raw extracted sex/gender (then resolved via `sex_lookup`) |
| `sex_lookup` | Text | 2/2 | Standardized sex from the [[Lookup Tables\|sex table]] (`.Sex`) |
| `ssn` | Text(extracted) | 1/1 | SSN (canonical query) → `update_patient.ssn` |
| `social_security_number` | Text(extracted) | 1/0 | SSN (alternate query) → `create_patient.ssn` |
| `patient_marital_status` | Text(extracted) | 1/0 | Extracted; not used downstream |
| `race` | Text(extracted) | 1/2 | Raw race text; appended to `race_list` if present |
| `race_list` | List of Text | 2/0 | Race list sent to `create_patient.races` / `update_patient.races` |
| `ethnicity` | Text(extracted) | 1/0 | Ethnicity → chart `ethnicity` |

## 02 · Contact (13)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `patient_mobile_phone` | Text(extracted) | 1/2 | Mobile phone (digit string); feeds duplicate search & missing-info check |
| `patient_home_phone_number` | Text(extracted) | 1/0 | Home phone → chart |
| `patient_email` | Text(extracted) | 1/2 | Email; drives `missing Info` if blank |
| `ec_first_name` / `ec_last_name` | Text(extracted) | 1/1 | Emergency contact name parts |
| `ec_name` | Text | 1/0 | `ec_first_name + ec_last_name` → chart `emergency_contact_name` |
| `ec_mobile` | Text(extracted) | 1/0 | Emergency contact phone → chart |
| `ec_phone` | Text(extracted) | 1/0 | Secondary EC phone (query text appears swapped — see [[01 — Page Tagging & AI Extraction]]) |
| `ec_relationship` | Text(extracted) | 1/0 | EC relationship → chart |
| `extracted_mobile_phone` | Text | 2/1 | Mobile phone **on file** in WeInfuse (from `get_patient`, blanked if unresolved) |
| `extracted_home_phone` | Text | 2/1 | Home phone on file |
| `primary_insurance_phone_number` | Text(extracted) | 1/1 | Insurance phone (back of card) — primary |
| `secondary_insurance_phone_number` | Text(extracted) | 1/1 | Insurance phone — secondary |

## 03 · Address (12)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `address_line_1` / `address_line_2` | Text(extracted) | 1/1 | Patient street address lines |
| `patient_address_city` / `patient_address_state` / `patient_address_zip` | Text(extracted)/Text | 1–2/1–2 | Patient city / state / ZIP |
| `abbreviated_state` | Text | 1/0 | `patient_address_state` → 2-letter (transform `State Abbreviated`) |
| `patient_address_state_abbreviated` | Text | 1/0 | Same transform, second use |
| `extracted_address_line1` / `_line2` | Text | 2/1 | Address lines **on file** (from `get_patient`, blanked if unresolved) |
| `extracted_city` / `extracted_state` / `extracted_zip` | Text | 2/1 | City/state/ZIP on file |
| `pri_insurer_address` / `sec_insurer_address` / `ter_insurer_address` | Text | 2/0 | Subscriber address per tier (set when relationship = Self) |

## 04 · Patient IDs & Location (11)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `Patient ID` | Text | 3/5 | **WeInfuse internal patient id (BT id)** — the key identifier for all EHR calls |
| `patient_identifier` | Text | 3/4 | WeInfuse human-readable id; shown as `IV{Patient ID}` in emails |
| `patient_id` | Text | 1/0 | Empty placeholder created at intake (largely vestigial) |
| `patient_key` | Text | 1/0 | Empty placeholder (vestigial) |
| `patient_id_lookup` | — | 0/1 | Probe used in the "Create Patient override" guard |
| `location_id` | Text | 2/1 | Patient's WeInfuse location id (existing patients) |
| `home_location` | Text | 2/4 | Resolved home location → its `.id` after resolution |
| `home_location_state` | Text | 3/2 | Home location state (e.g. `TN`) — used in subjects & insurance gate |
| `home_location_of_existing_patient` | — | 1/2 | Location row for an existing patient (Update path) |
| `saved_text_home_location_of_existing_patient` | Text | 1/1 | Stringified copy of the above; `.state` gates the insurance add |
| `searchAnswer` | — | 1/2 | Location lookup result on the continuity branch → `home_location_state` |

## 05 · Matching & Option (10)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `PatientsOutputList` | Text | 2/3 | Raw duplicate-search results; `"[]"` ⇒ no match ⇒ new patient. init `[]` |
| `paitient_list` *(sic)* | Text | 1/2 | `[{{PatientsOutputList}}]` — fed to the Dynamic Lookup |
| `patient_list_length` | Text | 1/0 | Count of candidates |
| `patient_lookup` | — | 1/2 | The selected existing-patient record (`.id`, `.homeLocationId`, `.identifier`, `.firstName`, `.lastName`, `.dob`) |
| `Patient_Option` | Option | 4/10 | **The central action switch**: Create / Update+Upload / Upload. See [[Patient Option — Create vs Update vs Upload]] |
| `create_patient_options` | Option | 1/0 | Constant default `Create Patient` |
| `Continuity Patient` | Option | 3/3 | `YES`/`NO` — drives the Continuity Worker spawn |
| `continuity_copy` | Text | 1/0 | Snapshot of `Continuity Patient` |
| `Get_patient_Extracted` | Text | 2/**19**| The existing chart pulled by `get_patient`; source for every `extracted_*` field |
| `get_patient_output` | Text | 1/0 | Stringified module output (visualization) |

## 06 · Insurance (56)
> The three tiers (primary / secondary / tertiary) repeat the same shape. **Two parallel sets exist:** the values **on the document** (`primary_insurance_*`, `*_insurer_*`) and the values **on file in WeInfuse** (`extracted_*`). They're compared to detect changes (see [[07 — Insurance Normalization & Change Emails]]).

| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `# Insurances ?` | Option | 5/2 | Count 0–3. See [[Number of Insurances Logic]] |
| `lookup_pri_ins` / `lookup_sec_ins` / `lookup_ter_ins` | Text | 5/6–8 | Resolved payor (from lookup table), reduced to `.Insurance Name` by count |
| `extracted_pri_ins` / `extracted_sec_ins` | — | 1/0 | On-file payor match rows |
| `extracted_pri_ins_name` / `_member` / `_group` | Text | 2/1–5 | On-file primary payor name / member id / group (blanked if unresolved) |
| `extracted_sec_ins_name` / `_member` / `_group` | Text | 2/1–5 | On-file secondary |
| `extracted_ter_ins_name` / `_member` / `_group` | Text | 2/1–4 | On-file tertiary |
| `primary_insurance_provider` / `policy` / `group` / `relationship` / `state` | Text(extracted)/Text | 1–2/0–2 | Document primary insurance details (`policy` = member id) |
| `secondary_insurance_*` / `tertiary_insurance_*` | Text(extracted)/Text | 1–2/0–2 | Document secondary / tertiary details |
| `insurer_first_name` / `insurer_last_name` | Text | 2/0 | **Primary** subscriber name (note: no `pri_` prefix) |
| `pri_insurer_dob` / `_city` / `_zip` / `_sex` | Text | 1–2/0 | Primary subscriber details |
| `sec_insurer_fname` / `_lname` / `_dob` / `_city` / `_zip` / `_sex` | Text | 1–2/0 | Secondary subscriber (uses `fname`/`lname`) |
| `ter_insurer_fname` / `_lname` / `_dob` / `_city` / `_zip` / `_sex` / `_state` | Text | 1–2/0 | Tertiary subscriber |
| `pri_ins_check` / `sec_ins_check` / `Ter_ins_check` | Text | 2/1 | `TRUE` when that tier needs adding/changing (init `FALSE`). Note inconsistent casing (`Ter_`) |
| `Insurance Not in Weinfuse?` | Option | 1/3 | Human flag → triggers "Add Insurance" email. init `NO` |
| `Insurance Provider` / `Insurance ID` / `Insurance Phone Number` | Text | 1/2 | Manually-entered missing-insurance details |
| `update_ins_trigger` | Option | 1/0 | Reserved trigger (declared, unused) |

## 07 · Flags (17)
> Text flags `"TRUE"`/`"FALSE"` set during the page loops; the `copy_*` versions are snapshots taken so the values survive into the validation form even after the loop variables change.

| Variable | init | Set TRUE when… |
|----------|------|----------------|
| `dov_flag` | FALSE | A **Progress Notes** page is present (date-of-visit) |
| `dosc_flag` | FALSE | A **Lab** page is present (date-of-specimen-collection) |
| `MRI Scan Flag` | FALSE | MRI Scans page present |
| `Amyloid Brain Scan Flag` | FALSE | PET/CT Amyloid Brain Scan present |
| `CT Scan Flag` | FALSE | CT Scan present |
| `DEXA Flag` | FALSE | DEXA present |
| `Colonoscopy Flag` | FALSE | Colonoscopy present |
| `Presciption Flag` *(sic)* | FALSE | Prescription present |
| `clinical doc flag` | FALSE | Any clinical document present (gates Continuity Worker) |
| `copy_dov_flag` / `copy_dosc_flag` / `copy_mri_flag` / `copy_amyloid_flag` / `copy_ct_flag` / `copy_dexa_flag` / `copy_colonoscopy_flag` / `copy_prescription_flag` | `{{source flag}}` | Snapshots of the above for the validation form |

## 08 · Dates (16)
| Variable | Type | Meaning |
|----------|------|---------|
| `date_received` | — | Date the referral was received (trigger input) |
| `current_date` / `formatted_date` | Text | Today's date, `MM/DD/YYYY` |
| `date_of_visit` | Text(extracted) | Progress-note visit date |
| `date_of_speciment_collection` *(sic)* | Text(extracted) | Lab specimen collection date |
| `mri_scan_date` / `amyloid_brain_scan_date` / `ct_scan_date` / `dexa_date` / `colonoscopy_date` / `presciption_date` *(sic)* | Text(extracted) | Per-scan/Rx dates from the document |
| `consults_outside_rec_date` / `pharmacy_notes_date` / `referral_copy_date` / `supporting_medical_documents_date` / `mckesson_documents_date` | Text | Per-document dates extracted in the [[08 — Document Date Tagging\|"tag names"]] loop (blanked if unresolved) |

## 09 · Documents & Tags (12)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `tagged_pages` | — | 1/0 | The classified pages (output of `TAG_PAGES`); looped over repeatedly |
| `tag_file` | — | 0/10 | The **current page** inside a loop (`.tag`, `.documentInfo`, `.desc`) |
| `tag_list_raw` | List of Text | **22**/1 | Accumulated `{tag, desc, date}` entries — one append per document category |
| `tag_list` | Text | 2/5 | `[{{tag_list_raw}}]` — the upload-ready list (`tag_list[i].tag/.desc`) |
| `Clinical document` / `patient demo` / `copay assist` | List of Text | 2/2 | Per-bucket document lists → spreadsheet variants |
| `*_doc_info` (consults/pharmacy/referral/supporting/mckesson) | Text | 1/1 | Raw `documentInfo` for that category, parsed for `.Date` |

## 10 · Medication / Provider / Order (25)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `medication` | Text | 2/6 | Resolved medication record (`.MEDICATION`) from the lookup table |
| `medication_raw` | Text(extracted) | 1/1 | Raw medication text from the document |
| `medication-for-prescription` | Text | 2/2 | `medication.MEDICATION` for emails |
| `json medication` | Text | 2/2 | Medication string for the spreadsheet JSON |
| `lookup_provider` | — | 1/3 | Resolved referring provider (`.firstName/.lastName/.npi`) |
| `referral_provider_name` / `referral_provider_npi` | Text | 2/2 | Resolved provider name / NPI |
| `Referral Provider(Optional)` | Text | 1/0 | Manual referral provider (required field in validation) |
| `referral_source` | — | 0/1 | Where the referral came from (trigger input) → `add_document.from` |
| `referring_type` | Text | 1/0 | Declared on Update path (unused) |
| `hcp_npi` / `hcp_first_name` / `hcp_last_name` | Text(extracted) | 1/0–1 | Healthcare provider (NPI + name) from the document |
| `specialty_pharmacies` | Text(extracted) | 1/2 | Specialty pharmacy mentions → routing email |
| `jcode_search` | — | 1/1 | J-code lookup result |
| `jcode` | Text | 1/1 | `jcode_search.Drug Code` — used in the Order's medication code |
| `medication_object` / `medication_item_object` / `order_item_object` / `order_obj` | Object:* | 1/0–1 | Nested objects building the prescription Order |
| `order_items_medications` / `order_list` | List of Text | 2/1 | Lists assembled for orders |
| `order_ent` | Entity:ORDER | 1/0 | Materialized Tennr Order entity |
| `orders` | Text | 1/0 | `[{{order_list}}]` (existing-patient orders summary) |
| `parsed_list_medications` | — | 1/1 | Parsed medications array from existing orders |

## 11 · Output Assembly (27)
| Variable | Type | w/r | Meaning |
|----------|------|-----|---------|
| `body` | Text | 5/1 | Final referral email body (one of 4 variants) |
| `subject` | Text | 5/1 | Final referral email subject |
| `formatted_text_20` / `_21` / `_22` / `_23` | Text | 1/1 | The 4 email-body variants (no-missing / missing-info / missing-ins / both). See [[Missing Info & Missing Insurance Email Variants]] |
| `formatted_text_24` | Text | 1/0 | `{{Patient_Option}}` snapshot for the email detour |
| `formatted_text_25` | Text | 1/0 | `{{Patient ID}}` snapshot (Order branch) |
| `json_for_spreadsheet` / `_1` / `_2` / `_3` | Text | 1/0 | Spreadsheet-row JSON (base / clinical / demo / copay variants) |
| `formatted_text_order-id` / `created-at` / `expiry-date` / `indication-code` / `last-treatment-date` / `order-date` / `provider` / `provider.id` / `medications` / `_101` / `_90_name` / `parsed_list_medications` | Text | 1/0–2 | Fields pulled out of existing WeInfuse **orders** (Update path) |
| `email_body_600` | Text | — | Output var of an insurance-change email |

## 12 · External / Module / Auth (15)
| Variable | Type | Meaning |
|----------|------|---------|
| `curr_user_email` | — | Email of the triggering user (test-env check) |
| `credential` | — | Secure credential record (`.Username/.Password/.OTP`) from a credential block |
| `cred_otp` | Text | OTP read from `credential.OTP` (production login) |
| `is_prod` | Option | `true` — selects prod vs dev in the login function |
| `Getpatients_*` / `Getpatients_patient_results` | — | Output of `duplicate_patient_search` |
| `module_output_*` | — | Generic module output prefix (get_patient, update_patient, get_appointments, add_insurance…) |
| `module_output_patient_result` | — | `get_patient` chart payload → `Get_patient_Extracted` |
| `module_output_appointments_parsed` | — | Parsed appointments from `get_appointments` |
| `module_create_*` / `module_create_patient_id` / `_identifier` | — | Output of `create_patient` → `Patient ID` / `patient_identifier` |
| `module_upload_output_*` | — | Output of each `add_document` call |
| `output` | — | `GET_PATIENT_ORDERS` partner-API result |
| `result` | — | Random 10-digit string from the `CODE_BLOCK` → Order `externalId` |

## 13 · Constants, Loops & Status (39)
| Variable | init | Meaning |
|----------|------|---------|
| `card_name` | "Extracting Information…" | **Live status label** staff see in Tennr; rewritten 11× as the case progresses |
| `missing Info` | — | `Email` / `Phone Number` / `Email and Phone Number` — drives email variant |
| `final_allergies` | — | `AL: {allergies}` or blank → chart `notes` |
| `allergies` | — | Raw extracted allergies |
| `index` | `0` | Loop index (Text); reset across loops |
| `index_var` / `index_var_1` / `index_var_2` | — | Numeric loop indices (parsed) for the three upload loops |
| `math_output` | — | `index + 1` result |
| `loop_output*` / `parsed_list_app` / `parsed_list_order` | — | Loop outputs / parsed JSON lists |
| `empty_string` | `''` | Reused empty constant |
| `true` / `false` | true/false | Lowercase boolean constants (module args) |
| `TRUE` / `FALSE` | TRUE/FALSE | Uppercase text-flag constants |
| `True_Boolean` / `False_Boolean` (+`_1`) | true/false | "PAPI" boolean constants for patient-API calls |
| `toggle_true` / `toggle_false` | TRUE/FALSE | Toggle constants |
| `batch_name` | "Tennr Uploaded Documents" | Document batch label |
| `same_as_billing_add` | `true` | Billing-address-same flag |
| `demo` / `copay` | demo/copay | `Doc_type` literals for spreadsheet spawns |
| `caught_error` / `caught_error_1` / `caught_error_variable` | — | Try/Catch error captures (e.g. "No Appointments Found") |
| `data` / `$row$` | — | Loop-item placeholders inside Parse/Loop bodies |

## 14 · FORMAT_TEXT intermediates (58)
> [!info] Why so many `formatted_text_N`
> `FORMAT_TEXT` is the workflow's general-purpose "compute a value" step, so dozens of throwaway intermediates exist. They fall into recognizable families:

| Family | Examples | Purpose |
|--------|----------|---------|
| **Existing-chart guards** | `extracted_email`, `extracted_city`, `extracted_state`, `extracted_zip`, `extracted_ssn` | Cleaned chart fields (see [[05 — Existing-Chart Extraction (Get Patient)]]) |
| **Per-document date reads** | `formatted_text_6`–`formatted_text_18` (+ `_1`/`_2` suffixes), `formatted_text_1_1`, `_1_1_1`, `_9_2`, `_15_1` | Read `tag_file.documentInfo` then `.Date` for each document category in the [[08 — Document Date Tagging\|"tag names"]] loop |
| **Order field reads** | `formatted_text_101`, `_90_name`, `formatted_text_provider`, `formatted_text_medications` | Pull fields from parsed existing orders |
| **Insurance-type labels** | `formatted_text_1` (`Primary`), `formatted_text_4` (`Primary`), `_4_1` (`Secondary`), `_4_2` (`Tertiary`) | `insurance_type` arg for `add_insurance_to_patient` |
| **Module output stringifiers** | `formatted_text_3`, `_5`, `_14`, `_19`, `get_patient_output` | Visualize/stringify module results |
| **Upload-loop fields** | `file_tag`, `file_description` | Per-page tag/description for `add_document` |
| **Date/state transforms** | `formatteddob`, `formatted_date`, `abbreviated_state` | Format-transform outputs |
| **Document/order assembly** | `patient_obj`, `patient`, `order_obj`, `order_ent`, `doc`, `appointment`, `appointment_list` | Object/entity construction |
| **Declared-but-unused** | `ICD10_codes`, `pivot_items`, `otp`, `all_found_info*`, `document_from` | Reserved/legacy variables |

---

> [!tip] Maintenance tip
> When the workflow JSON changes, regenerate this table from the source rather than editing by hand — the families above are derived from `CREATE_VARIABLES` / `FORMAT_TEXT` / `UPDATE_VARIABLES` / `SEARCH_FOR_MATCH` output names and a `{{...}}` read-scan.

**See also:** [[Variable Glossary]] (friendly subset), [[Step Types Explained]], [[Design Rationale & Patterns]]
