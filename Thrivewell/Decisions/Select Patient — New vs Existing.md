---
title: Select Patient — New vs Existing
type: decision
tags: [referral-intake, decision, matching]
---

# Decision: Select Patient — New vs Existing

> [!summary] Plain English
> After the duplicate search, the workflow decides: is this a brand-new patient, or one already in WeInfuse? Everything downstream (create vs update, which validation form, which spreadsheet) hinges on this fork. The test is simply **"did the duplicate search return any candidates?"**

## The condition

```mermaid
flowchart TD
    SEL{"Select Patient detour<br/>PatientsOutputList == '[]' ?"}
    SEL -->|empty list → no candidates| NEW["🆕 New Patient branch"]
    SEL -->|non-empty → candidates exist| EX["👥 Existing patients branch (else)"]
    NEW --> NEWA["Patient_Option = 'Create Patient'<br/>Continuity Patient = 'NO'<br/>set card name"]
    EX --> EXA["Dynamic Lookup → patient_lookup<br/>human VALIDATE: pick patient + action<br/>re-login → Update BT ID"]
```

- **New Patient:** matched when `{{PatientsOutputList}}` equals the empty-list string `"[]"`. No human selection needed — the option is forced to `Create Patient`.
- **Existing patients:** the **default/else** branch (its placeholder condition `'' is equal to ''` never matches as a real test). A human then picks the actual patient from the candidate list and chooses the action.

## What "Existing" then does
1. **`DYNAMIC_LOOKUP`** turns the candidate list (`paitient_list`) into a selectable `patient_lookup` keyed on first name / last name / DOB.
2. **`VALIDATE`** ("validate patient option , select patient , tagged pages") — the human selects the patient and sets **`Patient_Option`** (Create / Update+Upload / Upload), plus reviews scan flags & dates.
3. Re-login, then the **`Update BT ID`** detour:
   - **Update/Upload** → copy `id`, `homeLocationId`, `identifier`, `firstName`, `lastName` from the chosen match; pull appointments/orders; stage → Continuity Decision.
   - **Create Patient** → set card name, `Continuity = NO`.

> [!note] Why a human still chooses on the existing path
> The duplicate search can return **several** plausible matches (same name, similar DOB). Tennr surfaces them and a person confirms the right chart — avoiding the classic "merged the wrong patient" error.

Related: [[04 — Patient Matching & Duplicate Search]], [[Patient Option — Create vs Update vs Upload]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

`DETOUR` "Select Patient", `shouldExecuteAll=false`:
- `New Patient` (`id 67168c71`): `{{PatientsOutputList}} is equal to '[]'`.
- `Existing patients` (same condition id, second entry): `'' is equal to ''` — effectively the else/selected path.

New branch → `UPDATE_VARIABLES` `Patient_Option='Create Patient'`, `Continuity Patient='NO'`, card name.
Existing branch → `DYNAMIC_LOOKUP` (`patient_lookup`) → `VALIDATE` → `LOCAL_FUNCTION` login → `DETOUR` "Update BT ID" (`Update/Upload` = `Patient_Option in (Update Patient and Upload Document, Upload Document)`; `Create Patient`).

</details>
