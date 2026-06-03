---
title: 05 — Existing-Chart Extraction (Get Patient)
type: phase
phase: 5
tags: [referral-intake, phase, weinfuse]
---

# Phase 5 — Existing-Chart Extraction (Get Patient)

> [!summary] Plain English
> This phase only runs for **existing patients** (not new ones). It calls WeInfuse to **pull the patient's current chart**, then carefully reads out each field already on file — email, phones, address, and all three tiers of insurance. The point is to know **what's already in WeInfuse** so later phases can compare it against what was extracted from the document and decide what (if anything) needs updating.

## Flow

```mermaid
flowchart TD
    G{"Existing patient?<br/>(Patient_Option != Create Patient)"}
    G -->|Yes| GP["get_patient module<br/>→ Get_patient_Extracted"]
    G -->|No / Create| SKIP["skip — go straight to Phase 6"]
    GP --> EXTRACT["Read each chart field with a<br/>guard: email, mobile, home phone,<br/>address lines, city, state, zip,<br/>pri/sec/ter insurance member/group/name, SSN"]
    EXTRACT --> INS["Search insurance matches<br/>extracted_pri_ins / extracted_sec_ins"]
    INS --> N["➡️ Phase 6"]
```

## The "guard cascade"
For each field pulled from `Get_patient_Extracted`, the workflow does the same little dance:
1. `FORMAT_TEXT` reads the raw field (e.g. `{{Get_patient_Extracted.attributes.email}}`).
2. A `DETOUR` checks **"is it empty OR did the template fail to resolve (`contains '{{'`)?"**
   - If yes → blank the variable (set to `''`) so downstream logic sees a clean empty value.
   - If no → keep it and move to the next field.

This repeats for ~15 fields, producing a clean set of `extracted_*` values:
`extracted_email`, `extracted_mobile_phone`, `extracted_home_phone`, `extracted_address_line1/line2`, `extracted_city`, `extracted_state`, `extracted_zip`, `extracted_pri_ins_member/group/name`, `extracted_sec_ins_member/group/name`, `extracted_ter_ins_member/group/name`, `extracted_ssn`.

> [!tip] Why the obsessive empty-checks?
> WeInfuse returns nested JSON; if a path doesn't exist, Tennr leaves the literal `{{...}}` text. Blanking those to `''` prevents the workflow from later treating `"{{...attributes.email}}"` as a real email. This is the same defensive pattern described in [[Step Types Explained]].

## Insurance match
After cleaning, a `SEARCH_FOR_MATCH` looks up `extracted_pri_ins_name` and `extracted_sec_ins_name` against the insurance payor table → `extracted_pri_ins` / `extracted_sec_ins`. These are the **on-file** insurances, compared against the **document** insurances in [[07 — Insurance Normalization & Change Emails]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- Entered via `DETOUR` "Detour for patient chart information" → branch `Existing` = `{{Patient_Option}} is not equal to 'Create Patient'`.
- `DETOUR` "Detour" `Get Patient` → `MODULE` "Call Module to get patient" `/ehr/weinfuse/get_patient` (`patientId ← Patient ID`, `useProd ← true`, `location_id`) → `Get_patient_Extracted = {{module_output_patient_result}}`.
- Guard cascade: pairs of `FORMAT_TEXT` (`extracted_X = {{Get_patient_Extracted.attributes.…}}`) + `DETOUR` (`{{extracted_X}} is empty '' OR contains '{{'` → blank). Paths read `attributes.email`, `attributes.mobile-phone`, `attributes.home-phone`, `attributes.patient-address.line1/line2/city/state/zip_code`, `attributes.primary/secondary/tertiary-insurance-benefit.insurance.member-id/group-id/name`, `attributes.ssn`.
- Final `SEARCH_FOR_MATCH` on table `760ca115…` → `extracted_pri_ins`, `extracted_sec_ins`.

**Next:** [[06 — Insurance Count & Human Validation]].

</details>

**← Previous:** [[04 — Patient Matching & Duplicate Search]] | **Next →** [[06 — Insurance Count & Human Validation]]
