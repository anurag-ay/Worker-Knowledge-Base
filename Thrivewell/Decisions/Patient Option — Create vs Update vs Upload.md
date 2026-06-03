---
title: Patient Option — Create vs Update vs Upload
type: decision
tags: [referral-intake, decision]
---

# Decision: Patient Option — Create vs Update vs Upload

> [!summary] Plain English
> `Patient_Option` is the single most important variable in the workflow. It has three possible values, and it determines which validation form a human sees, what gets written to WeInfuse, and which emails/spreadsheets fire. It's set either automatically (new patients) or by a human (existing patients).

## The three options

| Option | When | What it does in WeInfuse |
|--------|------|--------------------------|
| **Create Patient** | New patient (no duplicate found), or human chose it | Builds a new chart via `create_patient`, uploads docs |
| **Update Patient and Upload Document** | Existing patient needing chart refresh | `update_patient`, (optionally add insurance), uploads docs |
| **Upload Document** | Existing patient, chart is fine | Uploads docs only — no demographic changes |

## Where it's set

```mermaid
flowchart TD
    A["Phase 4: Select Patient"] -->|New Patient| C1["= 'Create Patient' (auto)"]
    A -->|Existing| H["Human VALIDATE selects the option"]
    H --> B["Phase 6: Patient Validate detour<br/>confirms/forces the option"]
    B --> D["Phase 10: 'Detour for create update'<br/>routes to the matching WeInfuse action"]
```

- **Auto (Create):** New-patient branch forces `Patient_Option = 'Create Patient'`.
- **Human (Existing):** the patient-selection `VALIDATE` lets staff pick the option.
- **Reconfirmed (Phase 6):** the `Patient Validate` detour re-checks — if `PatientsOutputList == '[]'` or option is `Create Patient`, it runs the create validation form and sets `Create Patient`; if `Update Patient and Upload Document`, it runs the update form.
- **Acted on (Phase 10):** `Detour for create update` (first-match) sends the case down the Create / Update / Upload write-back path.

## Downstream effects
- **Validation form** size differs (Create = ~80 fields with demographics required; Update = fewer required). See [[06 — Insurance Count & Human Validation]].
- **Insurance add** only happens on the **Update** path (and only for `TN`, and currently behind a disabled guard). See [[10 — WeInfuse Write-Back (Create-Update-Upload)]].
- **Spreadsheet/email** wording branches on Create vs Existing. See [[09 — Spreadsheet Logging & Referral Email]].
- **Card name** (the label staff see in Tennr) is set to "Creating Patient…" / "Updating Patient…" / "Upload Document…" accordingly.

Related: [[Select Patient — New vs Existing]], [[10 — WeInfuse Write-Back (Create-Update-Upload)]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

Values (exact strings): `Create Patient`, `Update Patient and Upload Document`, `Upload Document`.
Key detours that read it: `Update BT ID`, `Patient Validate` (`Create chart Patient` / `Update Chart`), `Detour for create update` (`Create Patient` / `Update Patient` / `Upload Document`), `Detour for card name`, the Phase 9 spreadsheet routing detour, and the Phase 11 routing.

</details>
