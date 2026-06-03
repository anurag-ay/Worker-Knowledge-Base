---
title: Referral Intake — Thrivewell
type: home
tags: [referral-intake, tennr, weinfuse, overview]
---

# 🏠 Referral Intake — Thrivewell

> [!abstract] What this workflow does, in one sentence
> When a referral document arrives (by email or manual upload), this Tennr workflow **reads it with AI, finds or creates the patient in WeInfuse, normalizes their insurance, writes everything back into the EHR, logs the referral to a tracking spreadsheet, and emails the right teams** — turning a faxed/emailed referral into a fully-set-up patient chart with minimal human touch.

This is the knowledge base for the **`Referral Intake Thrivewell`** workflow. It has **661 steps**. Rather than document each step, the logic is grouped into **12 phases** that run in order, plus deep-dives on the key decisions and reference pages for the moving parts.

New here? Start with the **[[❓ FAQ — Common Questions]]**.

---

## 🗺️ The big picture

```mermaid
flowchart TD
    T["📥 Trigger<br/>Email / Manual Upload / Confirm Input"] --> P0["Phase 0: Intake<br/>set up ~40 variables"]
    P0 --> P1["Phase 1: Tag pages + AI extraction<br/>(~70 fields pulled from the document)"]
    P1 --> P2["Phase 2: Test-env check, format DOB<br/>+ first human validation"]
    P2 --> P3["Phase 3: Log into WeInfuse"]
    P3 --> P4{"Phase 4: Patient match<br/>duplicate search"}
    P4 -->|No match found| NEW["New Patient<br/>→ Create Patient"]
    P4 -->|Match found| EX["Existing patient<br/>→ pick from results<br/>→ pull appointments/orders"]
    NEW --> P5
    EX --> P5["Phase 5: Pull existing chart<br/>(Get Patient) — only if existing"]
    P5 --> P6["Phase 6: Count insurances (0–3)<br/>+ big human validation form"]
    P6 --> P7["Phase 7: Normalize insurance<br/>self-relationship, missing-ins emails"]
    P7 --> P8["Phase 8: Tag document dates"]
    P8 --> P9["Phase 9: Build spreadsheet row<br/>+ referral notification email"]
    P9 --> P10{"Phase 10: Write back to WeInfuse"}
    P10 -->|Create| C["create_patient + upload docs"]
    P10 -->|Update| U["update_patient + add insurance + upload docs"]
    P10 -->|Upload| UP["upload docs only"]
    C --> P11
    U --> P11
    UP --> P11
    P11["Phase 11: Final routing emails<br/>+ create Tennr Order for Rx"] --> DONE["✅ Stage: Completed"]

    style T fill:#e1f5ff,stroke:#0288d1
    style DONE fill:#e8f5e9,stroke:#43a047
    style P4 fill:#fff3e0,stroke:#fb8c00
    style P10 fill:#fff3e0,stroke:#fb8c00
```

---

## 📚 Phases (read in order)

| # | Phase | What it accomplishes |
|---|-------|----------------------|
| 0 | [[00 — Triggers & Intake]] | How a referral enters the workflow; initial variable setup |
| 1 | [[01 — Page Tagging & AI Extraction]] | Classify document pages, AI-extract ~70 fields |
| 2 | [[02 — Test-Env, DOB & First Validation]] | Test-patient override, DOB formatting, first human check |
| 3 | [[03 — WeInfuse Login]] | Authenticate into the WeInfuse EHR |
| 4 | [[04 — Patient Matching & Duplicate Search]] | Find existing patient or decide to create new |
| 5 | [[05 — Existing-Chart Extraction (Get Patient)]] | Pull the current chart for existing patients |
| 6 | [[06 — Insurance Count & Human Validation]] | Count insurances; big human review forms |
| 7 | [[07 — Insurance Normalization & Change Emails]] | Resolve payors, handle "Self", flag missing insurance |
| 8 | [[08 — Document Date Tagging]] | Attach a date to each document by category |
| 9 | [[09 — Spreadsheet Logging & Referral Email]] | Log referral row + send the referral notification |
| 10 | [[10 — WeInfuse Write-Back (Create-Update-Upload)]] | Create/update patient, add insurance, upload docs |
| 11 | [[11 — Final Routing Emails & Order Creation]] | Route docs to teams; create the Rx Order |

## 🔀 Key decisions
- [[Select Patient — New vs Existing]]
- [[Patient Option — Create vs Update vs Upload]]
- [[Number of Insurances Logic]]
- [[Self-Relationship Subscriber Copy]]
- [[Missing Info & Missing Insurance Email Variants]]
- [[Document Category Routing]]

## 📖 Reference
- [[Design Rationale & Patterns]] — **the "why" behind everything** + recurring patterns
- [[Variable Map]] — **complete data dictionary** of all 323 variables with meanings
- [[Variable Glossary]] — the friendly subset of key variables
- [[WeInfuse Modules]] — the 9 EHR integrations
- [[Lookup Tables]] — insurance, medication, provider, location, sex, J-code
- [[Stages]] — the 8 progress stages a referral moves through
- [[Email Notifications]] — every email, who gets it, and why
- [[Local Functions]] — the reusable Login routine
- [[Step Types Explained]] — DETOUR, FORMAT_TEXT, VALIDATE, etc.
- [[Detour Index (All 100)]] — **every one of the 100 branches** with exact conditions
- [[Tag Taxonomy]] — all document tags and their groupings

---

> [!info] How this maps to the real system
> - **Platform:** Tennr (workflow builder). Base model: `ChatGPT`.
> - **EHR:** WeInfuse (an infusion-center practice management system).
> - **Entry stage → exit stage:** `Search for Patients` → `Completed`.
> - **9 imported WeInfuse modules** handle all EHR reads/writes — see [[WeInfuse Modules]].
