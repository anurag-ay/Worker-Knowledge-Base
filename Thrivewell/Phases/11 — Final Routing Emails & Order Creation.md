---
title: 11 — Final Routing Emails & Order Creation
type: phase
phase: 11
tags: [referral-intake, phase, email, order]
---

# Phase 11 — Final Routing Emails & Order Creation

> [!summary] Plain English
> The finish line. The workflow marks the case **Completed**, then loops over the document pages one last time to **route specific document types to the right teams** (copay, McKesson, TOUCH, specialty pharmacy) and, for **prescriptions**, to build a structured **Tennr Order** so the medication order is created in the system. Then it's done.

## Flow

```mermaid
flowchart TD
    DONE["Stage → Completed → Output"] --> LOOP["🔁 Loop over tagged pages:<br/>'Detour based on category'"]
    LOOP -->|Prescription| RX["🧾 Build Tennr Order entity<br/>(J-code → Medication → Order)"]
    LOOP -->|Copay / Financial| COPAY["✉️ route by medication/location<br/>(Tepezza team, location 1424)"]
    LOOP -->|TOUCH Auth/Denial| TOUCH["✉️ neuro@thrivewellinfusion.com"]
    LOOP -->|McKesson Documents| MCK["✉️ ylisker, mstareshefsky"]
    LOOP -->|Specialty pharmacy mentioned| SP["✉️ tyler, apasagday"]
```

## Completion
`Loop to send final email` → `UPDATE_STAGE → Completed` → `OUTPUT`. The case is now marked done in Tennr.

## Document-type routing (`Detour based on category`)
For each page, depending on its tag:

| Document category | Action |
|-------------------|--------|
| **Prescription** | Create a **Tennr Order** (see below) |
| **Copay / financial** (PAD programs, PATH VMC, ABN, EOB, etc.) | Email by medication: **Tepezza** → `pbrown/jbrown/jcarrascal`; otherwise same team. Plus: if **home location = 1424** → email `aponce/aoakes` |
| **TOUCH Authorization / Denial** | Email **`neuro@thrivewellinfusion.com`** |
| **McKesson Documents** | Email `ylisker`, `mstareshefsky` |

Each routing email subject is `{{first_name}} {{last_name}} || ID: {{Patient ID}} || {{tag_file.tag}}` with the document attached. All recipients in [[Email Notifications]] and category groupings in [[Document Category Routing]].

## Specialty pharmacy
Back in [[08 — Document Date Tagging]], a `Detour for specialty pharmacies mail` checks `specialty_pharmacies`; if present (CVS Caremark / OptumRx / Accredo / AllianceRx Walgreens), it emails **`tyler@`, `apasagday@thrivewellinfusion.com`** noting the patient has a specialty pharmacy on their referral.

## Creating the prescription Order
When a page is a **Prescription**, the workflow builds a real order object:
1. `CODE_BLOCK` generates a random 10-digit string → used as the order's `externalId`.
2. `SEARCH_FOR_MATCH` looks up the **J-code / Drug Code** for the medication (`jcode_search` table).
3. Build nested Tennr objects: **Medication** (`medicationCode = jcode`) → **MedicationItem** (amount 1) → **OrderItem** (`itemType: medication`) → **Order** (`stage: Intake`, `status: On Track`, `externalId`, `orderItems`).
4. `CREATE_TENNR_OBJECT` materializes the **ORDER** entity and a **DOCUMENT** entity (`documentFile = {{tag_file}}`), linking the uploaded document to the order.

> [!info] Why a separate Order entity?
> Uploading the prescription as a document (Phase 10) makes it *visible*; creating an **Order** entity makes it *actionable* in WeInfuse/Tennr — it becomes a tracked medication order at the `Intake` stage rather than just a PDF in the chart.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `LOOP` "Loop to send final email" over `tagged_pages` → `UPDATE_STAGE Completed` → `OUTPUT` → `DETOUR` "Detour based on category" (`shouldExecuteAll=true`):
  - `Condition #5` (`tag == 'Prescription'`): `SAVE_STATE` → `FORMAT_TEXT formatted_text_25 = {{Patient ID}}` → `TRY_CATCH` → `CREATE_OBJECT` patient_obj (Patient) → `CREATE_TENNR_OBJECT` patient → `CODE_BLOCK` (random 10-digit `result`) → `SEARCH_FOR_MATCH` `jcode_search` (table `0d8edf91…`) → `FORMAT_TEXT jcode = {{jcode_search.Drug Code}}` → `CREATE_OBJECT` medication_object / medication_item_object / order_item_object → `UPDATE_VARIABLES` append → `CREATE_OBJECT` order_obj (`stage:Intake, status:On Track, externalId:{{result}}`) → `CREATE_TENNR_OBJECT` `ORDER` (order_ent) + `DOCUMENT` (doc, `documentFile={{tag_file}}`).
  - `Condition #1` (copay/financial set) → `DETOUR based on medication` (`Tepezza` vs not) → `SEND_EMAIL` pbrown/jbrown/jcarrascal; sibling `Detour for home location` (`home_location == '1424'`) → email aponce/aoakes.
  - `TOUCH` (`TOUCH Authorization`/`TOUCH Denial`) → `SEND_EMAIL` neuro@.
  - `McKesson Documents` → `SEND_EMAIL` ylisker/mstareshefsky.
- Specialty-pharmacy email (`SEND_EMAIL` tyler/apasagday) is reached from the Phase 8 detour `Specialty Pharmacies not empty`.

Object types: `Patient`, `Medication`, `MedicationItem`, `OrderItem`, `Order` (`CREATE_OBJECT`); `PATIENT_ENTITY`, `ORDER`, `DOCUMENT` (`CREATE_TENNR_OBJECT`).

</details>

**← Previous:** [[10 — WeInfuse Write-Back (Create-Update-Upload)]] | **🏠 [[🏠 Home — Referral Intake Overview|Back to Home]]**
**See also:** [[Document Category Routing]], [[Email Notifications]]
