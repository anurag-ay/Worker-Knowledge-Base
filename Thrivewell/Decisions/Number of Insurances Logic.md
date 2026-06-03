---
title: Number of Insurances Logic
type: decision
tags: [referral-intake, decision, insurance]
---

# Decision: Number of Insurances Logic

> [!summary] Plain English
> The workflow supports up to three insurances (primary, secondary, tertiary). It auto-detects how many are actually present and stores the count in `# Insurances ?` (0–3). That count then controls which insurance fields are kept, which are blanked, and how the chart is set up.

## How it counts

```mermaid
flowchart TD
    D{"Detour for no of insurance<br/>(first match wins)"}
    D -->|"lookup_ter_ins present"| T["# Insurances ? = 3"]
    D -->|"lookup_sec_ins present"| S["# Insurances ? = 2"]
    D -->|"lookup_pri_ins present"| P["# Insurances ? = 1"]
    D -->|"none (1=1 default)"| Z["# Insurances ? = 0"]
```

"Present" means: **not empty AND does not contain `{{`** (i.e. the lookup actually resolved to a real payor). Because it's a **first-match** switch with conditions ordered tertiary → secondary → primary → default, the most-specific count wins.

## What the count drives
Later, `Detour for Insurance lookup based on number` reads `# Insurances ?` and normalizes the `lookup_*_ins` variables to their resolved **Insurance Name**:

| Count | pri | sec | ter |
|-------|-----|-----|-----|
| **3** | name | name | name |
| **2** | name | name | *(blank)* |
| **1** | name | *(blank)* | *(blank)* |
| **0** | *(blank)* | *(blank)* | *(blank)* |

This guarantees only the right number of insurances flow into the validation form ([[06 — Insurance Count & Human Validation]]) and the WeInfuse write-back.

> [!note] Quirk: the counting detour vs the normalizing detour
> Two separate detours are involved — one to *count* (`# Insurances ?`) and one to *normalize names by count*. They use the same insurance variables but at different points; if a count ever looks wrong, check that the `lookup_*_ins` searches in [[04 — Patient Matching & Duplicate Search]] actually resolved.

Related: [[07 — Insurance Normalization & Change Emails]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `DETOUR` "Detour for no of insurance" (`shouldExecuteAll=false`): `ter ins not empty` / `sec ins not empty` / `pri ins not empty` (`is not empty '' AND does not contain '{{'`), default `1=1` (`'' == ''`) → `# Insurances ?` = `3/2/1/0`.
- `DETOUR` "Detour for Insurance lookup based on number": branches `3 ins`/`2 ins`/`1 ins`/`0 ins` on `{{# Insurances ?}}` → overwrite `lookup_pri/sec/ter_ins` with `*.Insurance Name` or `''`.

</details>
