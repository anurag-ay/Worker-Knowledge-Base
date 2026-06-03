---
title: Self-Relationship Subscriber Copy
type: decision
tags: [referral-intake, decision, insurance]
---

# Decision: Self-Relationship Subscriber Copy

> [!summary] Plain English
> Insurance records need a "subscriber" (the policyholder). Often the patient **is** their own policyholder — the relationship is "Self." In that case the subscriber's name, DOB, and address are the same as the patient's, so the workflow auto-copies the patient's info into the subscriber fields rather than asking staff to re-type it.

## The logic

```mermaid
flowchart TD
    D{"Detour condition for self relationship<br/>(runs ALL matching branches)"}
    D -->|"primary relationship == 'Self'"| P["Copy patient → primary subscriber fields"]
    D -->|"secondary relationship == 'Self'"| S["Copy patient → secondary subscriber fields"]
    D -->|"tertiary relationship == 'Self'"| T["Copy patient → tertiary subscriber fields"]
```

This detour has `shouldExecuteAll = true`, so **every** tier that says "Self" gets copied — a patient could be Self on primary *and* secondary.

## What gets copied (per tier)
For a tier where relationship == `Self`:
- subscriber first name ← `first_name`
- subscriber last name ← `last_name`
- subscriber DOB ← `dob`
- subscriber address ← `address_line_1 + address_line_2`
- subscriber city ← `patient_address_city`
- subscriber state ← `patient_address_state`
- subscriber zip ← `patient_address_zip`

> [!note] Field-name asymmetry
> The three tiers use slightly different variable names (`insurer_first_name` for primary, `sec_insurer_fname`, `ter_insurer_fname`). The primary branch also writes `primary_insurance_state` and `patient_address_zip` where the others write `*_insurer_state`/`*_insurer_zip` — a minor inconsistency carried from the source. See [[Variable Glossary]].

Related: [[07 — Insurance Normalization & Change Emails]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

`DETOUR` "Detour condition for self relationship" (`shouldExecuteAll=true`):
- `Self Primary Ins` = `{{primary_insurance_relationship}} == 'Self'` → set `insurer_first_name`, `insurer_last_name`, `pri_insurer_dob`, `pri_insurer_address`, `pri_insurer_city`, `primary_insurance_state`, `patient_address_zip`.
- `Self Secondary Ins` = `{{secondary_insurance_relationship}} == 'Self'` → `sec_insurer_fname/lname/dob/address/city`, `secondary_insurance_state`, `sec_insurer_zip`.
- `Self Ter Ins` = `{{tertiary_insurance_relationship}} == 'Self'` → `ter_insurer_fname/lname/dob/address/city/state/zip`.

</details>
