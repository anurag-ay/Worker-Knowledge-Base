---
title: 07 — Insurance Normalization & Change Emails
type: phase
phase: 7
tags: [referral-intake, phase, insurance, email]
---

# Phase 7 — Insurance Normalization & Change Emails

> [!summary] Plain English
> With insurances counted and validated, the workflow **cleans up and reconciles** them. It resolves payor names, handles the case where the patient **is** their own insurance subscriber ("Self"), emails the right people if an insurance **isn't in WeInfuse yet**, resolves the home location and referring provider, and — for existing patients — **detects insurance changes** and emails the insurance team with the before/after.

## Flow

```mermaid
flowchart TD
    NUM["Resolve insurance names by count<br/>(0/1/2/3 → set lookup_pri/sec/ter_ins)"] --> SELF{"Subscriber = Self?"}
    SELF -->|Self on a tier| COPY["Copy patient name/DOB/address<br/>into that tier's subscriber fields"]
    SELF --> MISS{"Insurance Not in WeInfuse = YES?"}
    COPY --> MISS
    MISS -->|Yes| EMAIL1["✉️ Email Qiara/Rachel/Peta:<br/>'Add Insurance to WeInfuse'"]
    MISS -->|No| LOC["Resolve home_location + referral provider"]
    EMAIL1 --> LOC
    LOC --> CHG{"Update path + insurance differs<br/>from what's on file?"}
    CHG -->|differs| EMAIL2["✉️ Email insurancechange@:<br/>old vs new insurance (pri/sec/ter)"]
    CHG -->|same / new patient| N["➡️ Phase 8"]
    EMAIL2 --> N
```

## Resolve insurance names by count
`Detour for Insurance lookup based on number` reads `# Insurances ?` and sets `lookup_pri_ins` / `lookup_sec_ins` / `lookup_ter_ins` to the resolved **Insurance Name** (or blanks the unused tiers). E.g. count=1 keeps primary only; count=0 blanks all three.

## Self-relationship copy
`Detour condition for self relationship` (runs **all** matching conditions, not just first). For any tier whose subscriber relationship is **"Self"**, it copies the patient's `first_name`, `last_name`, `dob`, address, city, state, zip into that tier's subscriber fields. Details: [[Self-Relationship Subscriber Copy]].

## Missing-insurance escalation
`Detour to send email for adding insurance` → if **`Insurance Not in Weinfuse? == "YES"`**, sends:
- **To:** `qwells@thrivewellinfusion.com`, `rcovertino@thrivewell.com`, `pbrown@thrivewell.com`
- **Subject:** "Add Insurance to WeInfuse"
- **Body:** patient + the manually-entered Insurance Provider / ID / phone, asking them to add it.

## Home location & provider
`Detour for Home location` (runs all matching): if `home_location` resolved → set `home_location_state = home_location.state` and `home_location = home_location.id`. If `lookup_provider` resolved → set `referral_provider_name` and `referral_provider_npi`.

## Insurance-change detection (existing patients)
`Detour To check if we need to add new insurance` runs **only on the Update path** for each tier where the looked-up insurance is present. For each tier it then checks the extracted (on-file) insurance:
- If there **was** an on-file insurance and it **differs** from the new one → set `*_ins_check = TRUE` and email **`insurancechange@thrivewellinfusion.com`** with **Old Insurance** vs **New Insurance** (name + ID), attaching the document.
- The same change email is sent in the "extracted insurance empty → treat as change (`1=1`)" branch.

Three near-identical email variants exist (Primary / Secondary / Tertiary). See [[Email Notifications]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- `DETOUR` "Detour for Insurance lookup based on number" (first-match on `{{# Insurances ?}}` = `0/1/2/3`): each branch overwrites `lookup_pri/sec/ter_ins` with `*.Insurance Name` or `''`.
- `UPDATE_STAGE` → `Create/Update Patient`.
- `DETOUR` "Detour condition for self relationship" (`shouldExecuteAll=true`): `Self Primary/Secondary/Ter Ins` = relationship `== 'Self'` → copy patient fields into `insurer_*` / `sec_insurer_*` / `ter_insurer_*`.
- `DETOUR` "Detour to send email for adding insurance": `Insurance missing in weinfuse` = `{{Insurance Not in Weinfuse?}} == 'YES'` → `SEND_EMAIL` (Qiara/Rachel/Peta).
- `DETOUR` "Detour for Home location" (`shouldExecuteAll=true`): `home location` / `referral provider` conditions.
- `DETOUR` "Detour To check if we need to add new insurance" (`shouldExecuteAll=true`): `Pri/sec/ter insurance` each require `lookup_*_ins` present **AND** `Patient_Option == 'Update Patient and Upload Document'`. Nested `Detour to see if ins matches` + `Detour to check if update ins needed` (`lookup_*_ins != extracted_*_ins_name`) → `SEND_EMAIL` to `insurancechange@thrivewellinfusion.com` with `document` attached; sets `*_ins_check = TRUE`.

**Next:** [[08 — Document Date Tagging]].

</details>

**← Previous:** [[06 — Insurance Count & Human Validation]] | **Next →** [[08 — Document Date Tagging]]
**See also:** [[Self-Relationship Subscriber Copy]], [[Email Notifications]]
