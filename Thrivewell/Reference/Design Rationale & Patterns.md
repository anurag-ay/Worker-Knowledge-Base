---
title: Design Rationale & Patterns
type: reference
tags: [referral-intake, reference, why, patterns]
---

# Reference: Design Rationale & Patterns

> [!summary] Plain English
> The phase notes explain *what* happens. This note explains *why* the workflow is built the way it is — the recurring patterns, the defensive habits, and the business reasons behind the big design choices. If you ever think "why on earth does it do this?", the answer is probably here.

---

## The recurring patterns (learn these once)

### 1. The "missing value" guard: `is empty '' OR contains '{{'`
**What:** Almost every conditional includes this double test.
**Why:** Tennr substitutes `{{variable}}` at runtime, but when a variable has **no value it leaves the literal text** `{{variable}}` in place. So a field can "look filled" while actually being a broken placeholder. The first clause (`is empty ''`) catches truly empty values; the second (`contains '{{'`) catches unresolved placeholders. Together they mean **"this value didn't actually come through."** This single pattern explains roughly half of the ~100 detours.

### 2. The "guard cascade" (read → check → blank)
**What:** In [[05 — Existing-Chart Extraction (Get Patient)]] and [[08 — Document Date Tagging]], each field is read, tested with pattern #1, and **blanked to `''`** if missing.
**Why:** Downstream logic compares and writes these values to WeInfuse. Normalizing "missing" to a clean empty string prevents the workflow from ever writing `"{{...attributes.email}}"` into a real patient chart. It trades verbosity for safety.

### 3. Snapshot copies (`copy_*`, `continuity_copy`, `saved_text_*`)
**What:** Values are copied into parallel variables before loops or validations.
**Why:** Loop iterations and validation steps can overwrite working variables. Snapshots **freeze a value** so it survives into a later step (e.g. the scan flags need to appear in the validation form *after* the page loop that set them has ended). See the `copy_*` flags in [[Variable Map#07 · Flags (17)|Variable Map]].

### 4. `DETOUR` with `shouldExecuteAll`
**What:** Some detours are first-match (switch); others run *every* matching branch.
**Why:** When outcomes are mutually exclusive (which patient option? how many insurances?) it's a **switch** (`shouldExecuteAll: false`). When several things can be true at once (a patient can be "Self" on primary *and* secondary; a packet can contain clinical *and* copay documents) it runs **all matches** (`shouldExecuteAll: true`). Recognizing which is which tells you whether branches are alternatives or parallel actions.

### 5. The empty/placeholder default branch
**What:** Many detours have a branch whose condition is literally `'' is equal to ''` or `1 is equal to '1'`.
**Why:** These are **always-true sentinels** used to force a default path or to keep a branch "always on." Conversely `1 is equal to '0'` is an **always-false kill-switch** used to disable a block without deleting it (see the insurance-add block in [[10 — WeInfuse Write-Back (Create-Update-Upload)]]).

---

## Why the big architectural choices

### Why log into WeInfuse multiple times
The login routine ([[Local Functions]]) is called before patient search, before chart extraction, and again before write-back. **Why:** the workflow pauses for **human validation** at several points (potentially minutes or hours). A WeInfuse session can expire during those pauses, so the workflow **re-authenticates immediately before each batch of EHR calls** rather than assuming the early session is still alive.

### Why so many human-in-the-loop `VALIDATE` steps
There are validations after extraction, at patient selection, and a large one before write-back. **Why:** referrals are messy faxes/PDFs and AI extraction is imperfect. Mistakes here create **wrong patient charts** — a serious clinical/billing error. The workflow pre-fills everything it can, then puts a human gate exactly where an error would be expensive: confirming identity, choosing the right existing patient, and approving the data before it hits the EHR.

### Why "duplicate search → human picks" instead of auto-match
The duplicate search can return several plausible matches (same name, near-identical DOB). **Why:** auto-merging the wrong patient is far worse than asking. So the workflow surfaces candidates via `DYNAMIC_LOOKUP` and lets staff choose — only the unambiguous "no matches at all" case is auto-routed to Create. See [[Select Patient — New vs Existing]].

### Why insurance is added separately from patient creation
`create_patient` is called **without** insurance, then insurance is added via `add_insurance_to_patient`. **Why:** WeInfuse runs **eligibility checks** when insurance is attached; decoupling lets the patient record exist first and insurance be added (and re-checked) independently, and lets the workflow add 1–3 tiers in a loop.

### Why insurance-add is currently disabled (and TN-only)
On the Update path the add-insurance block sits behind an always-false `1 == '0'` guard, and even inside it requires the patient's location state to be `TN`. **Why (inferred):** the team **deliberately turned off automatic insurance changes on existing charts** (likely to avoid disrupting active benefits/eligibility), keeping it as a documented-but-dormant block. The TN gate suggests it was first piloted only for the Tennessee location. Treat re-enabling as a business decision, not a bug.

### Why the case is logged to a spreadsheet *and* WeInfuse
The referral is written to WeInfuse (the clinical system of record) **and** spawned to a tracking spreadsheet. **Why:** the spreadsheet is the team's **operational worklist** — it tracks referral status (`Open`), routing, and follow-ups in a familiar tool, separate from the EHR. The split-by-bucket (clinical / demo / copay) routes each document type to the right sheet/owner.

### Why a separate Tennr **Order** for prescriptions
Uploading the prescription as a document makes it *visible*; creating an **Order** entity makes it *actionable*. **Why:** an Order at the `Intake` stage becomes a tracked medication order in the system (with a J-code and an `externalId`), feeding downstream scheduling/fulfillment — a PDF alone wouldn't. See [[11 — Final Routing Emails & Order Creation]].

### Why the "Test Env" override exists
If a Tennr employee triggers the workflow, the patient is forced to a fixed **Test Person**. **Why:** so internal test runs never create or mutate real patient charts in WeInfuse. (In the live config the trigger string is annotated "NO LONGER TESTING," so it's effectively dormant in production — a safety hatch left in place.)

### Why three different boolean conventions
You'll see `TRUE/FALSE` (text flags), `true/false` (module arguments), and `True_Boolean/False_Boolean` (patient-API calls) all created as constants. **Why:** different consumers expect different literal forms — Tennr conditionals compare text flags, while the WeInfuse modules expect lowercase JSON-style booleans. Rather than convert inline, the workflow keeps a constant of each form. It's a portability seam: if a module's expected format changes, the constant is the one place to fix it.

### Why the 5-second `DELAY` before write-back
Each write path waits 5 seconds after login. **Why:** to let the freshly-established WeInfuse session/credentials settle before firing create/update calls, reducing transient auth failures (which are also wrapped in [[Local Functions|retryable blocks]]).

---

## Known quirks & gotchas (carried from the source)
- **Misspellings are load-bearing:** `paitient_list`, `Presciption Flag`, `presciption_date`, `date_of_speciment_collection`, `dosc_flag` — these are the real variable names; search/edit them as-is.
- **Inconsistent insurance naming:** primary subscriber uses `insurer_first_name`/`insurer_last_name` (no `pri_`), while secondary/tertiary use `sec_insurer_fname`/`ter_insurer_fname`. The Self-copy branches write slightly different field sets per tier — see [[Self-Relationship Subscriber Copy]].
- **Mixed email domains:** recipients span `@thrivewellinfusion.com` and `@thrivewell.com` — see [[Email Notifications]].
- **Swapped extraction prompts:** `ec_last_name` / `ec_phone` query text appears mismatched in [[01 — Page Tagging & AI Extraction]].
- **Declared-but-unused variables:** `ICD10_codes`, `pivot_items`, `update_ins_trigger`, `referring_type`, `patient_key`, `otp` exist but aren't consumed — likely remnants of earlier iterations.

**See also:** [[Step Types Explained]], [[Variable Map]], [[🏠 Home — Referral Intake Overview]]
