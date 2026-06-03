---
title: Lookup Tables
type: reference
tags: [referral-intake, reference, lookup]
---

# Reference: Lookup Tables

> [!summary] Plain English
> The workflow matches free-text extracted from documents against **reference tables** in Tennr to turn messy text into clean, valid values. For example, "Blue Cross of TN" on a document gets matched to the official payor name + ID in the insurance table. These `SEARCH_FOR_MATCH` lookups are how the workflow standardizes insurance, medication, providers, locations, sex, and drug codes.

## The tables

| Output variable(s) | Table | What it resolves |
|--------------------|-------|------------------|
| `medication` | `3dd47fe3-…` | Extracted medication name → standardized medication record (`.MEDICATION`) |
| `lookup_pri_ins`, `lookup_sec_ins`, `lookup_ter_ins`, `extracted_pri_ins`, `extracted_sec_ins` | `760ca115-…` | Insurance payor name → official **Insurance Name** + Id |
| `lookup_provider` | `65a9f5b3-…` | Referring provider → `firstName`, `lastName`, `npi` |
| `home_location`, `home_location_of_existing_patient`, `searchAnswer` | `cda1172d-…` | Clinic location → `id`, `state` |
| `sex_lookup` | `75f65162-…` | Extracted sex/gender → standardized `Sex` value |
| `jcode_search` | `0d8edf91-…` | Medication → **J-code / Drug Code** (for the Rx Order) |

## How a lookup works
A `SEARCH_FOR_MATCH` step defines, per search:
- a **target table** (`searchTableId`),
- one or more **match conditions** (e.g. `Insurance Name contains '{{extracted_pri_ins_name}}'`),
- an **output variable** holding the matched row.

Downstream, fields are read with dot-notation: `lookup_pri_ins.Insurance Name`, `lookup_provider.npi`, `home_location.state`, `sex_lookup.Sex`, `jcode_search.Drug Code`, etc.

> [!note] "contains" vs exact
> Insurance matching uses **`contains`** (fuzzy) because document text rarely matches the payor name exactly. Location matching uses **`is`** on `id` (exact) because the id is already known. This affects how forgiving each lookup is.

> [!tip] When a lookup fails
> If a search returns nothing, the variable stays empty or holds a `List:` marker. The workflow's `is empty '' OR contains '{{'` guards (see [[Step Types Explained]]) catch these so an unresolved lookup doesn't get written to WeInfuse as garbage.

Related: [[04 — Patient Matching & Duplicate Search]], [[07 — Insurance Normalization & Change Emails]], [[11 — Final Routing Emails & Order Creation]].

---

<details>
<summary><b>🔧 Technical detail — table IDs</b></summary>

| Table ID | Used for |
|----------|----------|
| `3dd47fe3-b0eb-44a2-b42c-b73f38240d0c` | medication |
| `760ca115-0c2e-4365-8e48-0d7ce15f6261` | insurance payors |
| `65a9f5b3-c5be-463b-b4ec-06f97e5c3fd9` | referral providers |
| `cda1172d-0489-46c4-bc3b-c05eedfe519b` | home locations |
| `75f65162-c866-4053-b214-64e98f57ae78` | sex |
| `0d8edf91-1cb8-46db-be6c-79f7d568b59d` | J-code / drug code |

</details>
