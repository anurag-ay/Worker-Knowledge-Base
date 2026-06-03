---
title: Stages
type: reference
tags: [referral-intake, reference, stage]
---

# Reference: Stages

> [!summary] Plain English
> A **stage** is the status label staff see on a case in Tennr — it tells everyone where the referral is in the pipeline. The workflow advances the stage at key milestones via `UPDATE_STAGE` steps. Here are all 8 stages, in the order they typically occur.

## The pipeline stages

```mermaid
flowchart LR
    A["Search for Patients"] --> B["Duplicate Patient Check"]
    B --> C["Extract Patient Info"]
    C --> D["Create/Update Patient"]
    D --> E["Update Spreadsheet"]
    E --> F["Upload Documents"]
    F --> G["Completed"]
    C -. existing path .-> H["Continuity Decision"]
```

| Stage | Set when | Phase |
|-------|----------|-------|
| **Search for Patients** | Right after intake | [[00 — Triggers & Intake]] |
| **Duplicate Patient Check** | After duplicate search | [[04 — Patient Matching & Duplicate Search]] |
| **Continuity Decision** | Existing patient, before continuity review | [[04 — Patient Matching & Duplicate Search]] |
| **Extract Patient Info** | Before pulling/validating chart data | [[05 — Existing-Chart Extraction (Get Patient)]] |
| **Create/Update Patient** | Before EHR write decisions | [[07 — Insurance Normalization & Change Emails]] |
| **Update Spreadsheet** | Before logging the referral row | [[09 — Spreadsheet Logging & Referral Email]] |
| **Upload Documents** | Before/while attaching documents | [[10 — WeInfuse Write-Back (Create-Update-Upload)]] |
| **Completed** | At the very end | [[11 — Final Routing Emails & Order Creation]] |

> [!note] Stages aren't strictly linear
> The exact sequence depends on the path (new vs existing, create/update/upload). `Upload Documents` in particular is set in multiple places because all three write-back paths upload documents. Use the phase the case is in (not just the stage) to know what's happening.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

`UPDATE_STAGE` steps reference a `stage` name + `stageId`. Distinct stages found in the live workflow: `Search for Patients`, `Duplicate Patient Check`, `Extract Patient Info`, `Continuity Decision`, `Create/Update Patient`, `Update Spreadsheet`, `Upload Documents`, `Completed`. (Example stageId: `Upload Documents` = `8ade5290-8bca-4f0e-82a3-17d78db5d433`.)

</details>
