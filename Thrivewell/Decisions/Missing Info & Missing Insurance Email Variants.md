---
title: Missing Info & Missing Insurance Email Variants
type: decision
tags: [referral-intake, decision, email]
---

# Decision: Missing Info & Missing Insurance Email Variants

> [!summary] Plain English
> The referral notification email isn't one fixed template — it has **four variants** depending on whether the patient is missing contact info, missing insurance (not in WeInfuse), both, or neither. The workflow picks the right wording so the intake team immediately sees what still needs attention.

## The two signals
- **`missing Info`** — set during the WeInfuse create step ([[10 — WeInfuse Write-Back (Create-Update-Upload)]]) to `"Email"`, `"Phone Number"`, or `"Email and Phone Number"` when those fields are blank.
- **`Insurance Not in Weinfuse?`** — set to `YES` by a human in validation when the insurance isn't a selectable WeInfuse option.

## The four variants

```mermaid
flowchart TD
    Q{"missing Info?  /  Insurance missing?"}
    Q -->|neither| V1["✅ Standard referral summary"]
    Q -->|missing info only| V2["⚠️ + 'Missing Information: ...'"]
    Q -->|missing insurance only| V3["⚠️ + 'Missing Insurance!' block<br/>(Qiara/Rachel/Peta notified)"]
    Q -->|both| V4["⚠️ + Missing Info AND Missing Insurance"]
```

| Variant | `body` source | Subject suffix |
|---------|---------------|----------------|
| No missing info | `formatted_text_20` | `… | Primary Insurance: … | Secondary Insurance: …` |
| Missing info | `formatted_text_21` | same |
| Missing insurance | `formatted_text_22` | `… | Missing Insurance` |
| Missing info + insurance | `formatted_text_23` | `… | Missing Insurance` |

All variants share the same core summary: patient name, state, medication, referring provider + NPI, referral source, received date, and insurance info. The chosen text is written into `body`, and `subject` is built from `home_location_state | medication | patient | IV{Patient ID} | …`.

> [!note] This is the "🌲 SEND EMAIL 🌲" detour
> The selection happens in the distinctively-named `🌲 SEND EMAIL 🌲` detour in [[09 — Spreadsheet Logging & Referral Email]]. The actual send (with the document attached) goes to the intake team — see [[Email Notifications]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

`DETOUR` "🌲 SEND EMAIL 🌲" → `DETOUR` (`shouldExecuteAll=true`) with `No missing info` (`missing Info == ''`), `Missing info exist` (`missing Info != ''`), `Missing Insurance in Weinfuse` (`Insurance Not in Weinfuse? == 'YES'`). The missing-insurance branch nests another detour on `missing Info == ''` vs `!= ''` to pick variant 3 vs 4. Each sets `body = formatted_text_2X` and the matching `subject`.

`missing Info` set by `Detour for missing info` in the Create path: combinations of `patient_email` empty and `patient_mobile_phone` empty → `Email` / `Phone Number` / `Email and Phone Number`.

</details>
