---
title: 06 — Insurance Count & Human Validation
type: phase
phase: 6
tags: [referral-intake, phase, validation, insurance]
---

# Phase 6 — Insurance Count & Human Validation

> [!summary] Plain English
> The workflow now decides **how many insurances** the patient has (0, 1, 2, or 3) and then pauses for the **main human review**. This is the big validation form where intake staff confirm and correct everything before it's written to WeInfuse — demographics, all insurance tiers and subscribers, medication, provider, and document dates. The exact form shown depends on whether we're **creating** a new chart or **updating** an existing one.

## Flow

```mermaid
flowchart TD
    CNT{"Detour for no of insurance"}
    CNT -->|ter ins present| I3["# Insurances = 3"]
    CNT -->|sec ins present| I2["# Insurances = 2"]
    CNT -->|pri ins present| I1["# Insurances = 1"]
    CNT -->|none| I0["# Insurances = 0"]
    I3 --> PV{"Patient Validate"}
    I2 --> PV
    I1 --> PV
    I0 --> PV
    PV -->|Create chart Patient| VC["✅ Big CREATE validation form<br/>(~80 fields) → Patient_Option = Create Patient"]
    PV -->|Update Chart| VU["✅ UPDATE validation form<br/>+ look up existing home location"]
    VC --> N["➡️ Phase 7"]
    VU --> N
```

## Counting insurances
The `Detour for no of insurance` checks the looked-up insurance variables (most-specific first) and sets `# Insurances ?`:
- `lookup_ter_ins` present → **3**
- else `lookup_sec_ins` present → **2**
- else `lookup_pri_ins` present → **1**
- else → **0**

Full logic and the "present" test in [[Number of Insurances Logic]].

## The main validation (`Patient Validate` detour)
Two sub-paths:

### Create chart Patient
Fires when `PatientsOutputList == "[]"` **or** the human chose `Create Patient`. Shows a **large validation form (~80 fields)** covering:
- **Demographics:** home location, sex, phones, email, SSN, race, ethnicity, address (line1/2, city, state, zip)
- **Medication & provider:** `medication`, `lookup_provider`, manual referral provider
- **Insurance (all three tiers):** insurance name, policy #, group #, state, subscriber relationship, phone, and subscriber name/DOB/sex/address/city/zip
- **"Insurance Missing in WeInfuse?"** toggle + manual insurance provider/ID/phone
- **`# Insurances ?`** (the count from above)
- **Dates & flags:** specimen collection, visit, MRI/DEXA/colonoscopy/amyloid/CT/prescription dates, plus all the `copy_*` flags

After validation, `Patient_Option` is set to **`Create Patient`**.

### Update Chart
Fires when the human chose `Update Patient and Upload Document`. Looks up the **existing patient's home location** (`home_location_of_existing_patient`) and shows a slightly smaller validation form (subscriber fields mostly required, demographics mostly optional since they already exist).

> [!info] This is the human bottleneck by design
> Phases 0–5 prepare and pre-fill everything; this is where a person sanity-checks the AI's extraction against the actual document. Required fields here are the ones WeInfuse will reject if wrong (insurance, subscriber, medication).

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `DETOUR` "Detour for no of insurance" (`shouldExecuteAll=false`, first-match): conditions `ter ins not empty` / `sec ins not empty` / `pri ins not empty` each `is not empty '' AND does not contain '{{'`; the `1=1` default → `0`. Each branch overwrites `# Insurances ?`.
- `DETOUR` "Patient Validate":
  - `Create chart Patient` = `{{PatientsOutputList}} == '[]' OR {{Patient_Option}} == 'Create Patient'` → `VALIDATE` "Validate" (~80 entries) → `UPDATE_VARIABLES` `Patient_Option = 'Create Patient'`.
  - `Update Chart` = `{{Patient_Option}} == 'Update Patient and Upload Document'` → `SEARCH_FOR_MATCH` home location (`id is {{location_id}}`) → `FORMAT_TEXT` `saved_text_home_location_of_existing_patient` → `VALIDATE` "Validate" (update variant).
- Just before, `CREATE_VARIABLES` "Create Final Variables" seeds `# Insurances ?`, `pri_ins_check/sec_ins_check/Ter_ins_check = FALSE`, `update_ins_trigger`, `continuity_copy = {{Continuity Patient}}`, `medication-for-prescription`.

**Next:** [[07 — Insurance Normalization & Change Emails]].

</details>

**← Previous:** [[05 — Existing-Chart Extraction (Get Patient)]] | **Next →** [[07 — Insurance Normalization & Change Emails]]
**See also:** [[Number of Insurances Logic]], [[Patient Option — Create vs Update vs Upload]]
