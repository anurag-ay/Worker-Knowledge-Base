---
title: 09 — Spreadsheet Logging & Referral Email
type: phase
phase: 9
tags: [referral-intake, phase, email, spreadsheet]
---

# Phase 9 — Spreadsheet Logging & Referral Email

> [!summary] Plain English
> The workflow now **announces the referral**. It composes a notification email (with one of four wordings depending on whether info or insurance is missing), logs the patient to a **tracking spreadsheet** by spawning a separate uploader workflow, and — if this is a **continuity patient** with a clinical document — kicks off the **Continuity Worker** workflow. This is the "tell the humans + record it" phase, separate from the EHR write-back that follows.

## Flow

```mermaid
flowchart TD
    STAGE["Stage → Update Spreadsheet"] --> EMAILBODY{"Compose referral email<br/>(🌲 SEND EMAIL 🌲)"}
    EMAILBODY -->|no missing info| B1["body = standard referral summary"]
    EMAILBODY -->|missing info| B2["body + 'Missing Information: ...'"]
    EMAILBODY -->|missing insurance| B3["body + 'Missing Insurance!'"]
    EMAILBODY -->|missing info + insurance| B4["body + both"]
    B1 --> ROUTE{"Patient_Option?"}
    B2 --> ROUTE
    B3 --> ROUTE
    B4 --> ROUTE
    ROUTE -->|Create Patient| SHEET1["Assemble JSON → spawn spreadsheet uploader<br/>+ send referral email"]
    ROUTE -->|Existing| SHEET2["Assemble JSON by doc bucket<br/>(clinical / demo / copay) → spawn uploader(s)"]
    SHEET1 --> CONT
    SHEET2 --> CONT
    CONT{"Continuity patient + clinical doc?"}
    CONT -->|Yes| CW["Spawn Continuity Worker workflow"]
    CONT -->|No| N["➡️ Phase 10"]
    CW --> N
```

## The referral notification email
The **`🌲 SEND EMAIL 🌲`** detour builds the email `body` and `subject` based on what's missing. Four body variants:
1. **No missing info** — clean referral summary (patient, state, medication, referring provider + NPI, referral source, received date, insurance info).
2. **Missing info exists** — prepends `Missing Information: {{missing Info}}`.
3. **Missing Insurance** — notes the insurance wasn't found in WeInfuse and that Quiara/Rachel/Peta were notified.
4. **Missing info + missing insurance** — both.

Subject pattern: `{{home_location_state}} | {{medication.MEDICATION}} | Patient: {{first_name}} {{last_name}} IV{{Patient ID}} | …`. Full variants in [[Missing Info & Missing Insurance Email Variants]].

## Spreadsheet logging (`SPAWN_WORKFLOW`)
A `FORMAT_TEXT` assembles a JSON row (date received, patient id, affiliation, name, medication, referring provider, NPI, primary/secondary insurance, status `Open`, DOB, docs) and a **`SPAWN_WORKFLOW`** step triggers the **spreadsheet uploader** workflow, passing that JSON plus name/DOB/Patient ID/subject/body.

There are **multiple variants** depending on `Patient_Option` and which document bucket is present:
- **Create Patient** → one spreadsheet row + the referral email (to the intake team).
- **Existing patient** → up to three spawns, one per non-empty bucket (`Clinical document`, `patient demo` with `Doc_type=demo`, `copay assist` with `Doc_type=copay`), each into the appropriate sheet (`Marielle_sheet` flag toggles which sheet).

The referral email itself goes **to:** `ppamorada@`, `jrodriguez@`, `mandaya@thrivewellinfusion.com` (Create path), with `document` attached.

## Continuity Worker
If `Continuity Patient == "YES"` **and** `clinical doc flag == TRUE`, a `SPAWN_WORKFLOW` "Trigger Workflow: Continuity Worker" passes the document, medication, name, DOB, and patient identifier to a separate continuity-handling workflow.

> [!info] What "spawn workflow" means
> `SPAWN_WORKFLOW` launches a **different** Tennr workflow and hands it inputs — like calling another program. The spreadsheet uploader and Continuity Worker are separate workflows not contained in this file.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `UPDATE_STAGE` → `Update Spreadsheet` (only on the non-continuity branch path).
- `DETOUR` "🌲 SEND EMAIL 🌲" (`shouldExecuteAll=true`) → `FORMAT_TEXT` `formatted_text_24 = {{Patient_Option}}` → `DETOUR` (all) `No missing info` / `Missing info exist` / `Missing Insurance in Weinfuse` → builds `formatted_text_20/21/22/23` → sets `body` + `subject`.
- `DETOUR` (first-match) on `Patient_Option`:
  - `Create Patient` → `FORMAT_TEXT` `json_for_spreadsheet` → `SPAWN_WORKFLOW` (`Marielle_sheet ← FALSE`, `Doc_type ← empty_string`) → `SEND_EMAIL` to ppamorada/jrodriguez/mandaya (`attach document`).
  - else (`Condition #2`) → `DETOUR` (all) `Condition #1/2/3` on `Clinical document` / `patient demo` / `copay assist` non-empty → `json_for_spreadsheet_1/2/3` → `SPAWN_WORKFLOW` (Doc_type `''`/`demo`/`copay`, `Marielle_sheet` `FALSE`/`TRUE`/`TRUE`).
- `DETOUR` "Detour for continuity patient": `Not a continuity patient` (`Continuity Patient == 'NO'`) vs `Continuity patient` (`== 'YES'`) → if `clinical doc flag == TRUE` → `SPAWN_WORKFLOW` "Continuity Worker".
- A `SEARCH_FOR_MATCH` on the continuity path resolves `searchAnswer` (home location by `location_id`) → `home_location_state`.

**Next:** [[10 — WeInfuse Write-Back (Create-Update-Upload)]].

</details>

**← Previous:** [[08 — Document Date Tagging]] | **Next →** [[10 — WeInfuse Write-Back (Create-Update-Upload)]]
**See also:** [[Missing Info & Missing Insurance Email Variants]], [[Email Notifications]]
