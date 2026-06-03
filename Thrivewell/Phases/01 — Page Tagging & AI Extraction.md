---
title: 01 — Page Tagging & AI Extraction
type: phase
phase: 1
tags: [referral-intake, phase, ai, extraction]
---

# Phase 1 — Page Tagging & AI Extraction

> [!summary] Plain English
> This is the "read the document" phase. First the workflow **classifies each page** of the referral into a known document type (prescription, insurance card, demographics sheet, lab results, etc.). Then it runs **AI extraction** to pull structured data out of the document — first the essentials (name, DOB, branch, scan dates), then a very large second pass that extracts **~70 fields**: full address, three tiers of insurance, emergency contact, allergies, SSN, race/ethnicity, referring provider + NPI, medication, and more.

## Flow

```mermaid
flowchart TD
    TP["🏷️ TAG_PAGES<br/>classify each page into a document type"] --> F1["🤖 Find Information #1<br/>name, DOB, middle name, branch<br/>+ scan dates (MRI/CT/Amyloid/DEXA/Colonoscopy/Rx)"]
    F1 --> F2["🤖 Find Information — Patient Demographics<br/>~70 fields extracted from the document"]
    F2 --> N["➡️ Phase 2: Test-Env & DOB"]
```

## Step 1 — Tag the pages (`TAG_PAGES`)

The document is split into pages and each is labeled with a tag. Active tag types include: **AOB, Carrier Proof of Delivery, CMN, Delivery Notification, Electronic Referral, Insurance Card/Eligibility, Patient Demographics, Prescription, Prior Authorization Request**. (Many other tag names exist but are mapped to `NONE` here.) The full list and how tags are grouped later lives in [[Tag Taxonomy]].

## Step 2 — Extract the essentials (`FIND_INFO_WITHIN` #1)

A first AI pass pulls the identity fields and scan dates:
- `first_name`, `last_name`, `dob`, `patient_middle_name`
- Scan/procedure dates: `mri_scan_date`, `amyloid_brain_scan_date`, `ct_scan_date`, `dexa_date`, `colonoscopy_date`, `presciption_date` *(spelling preserved from the workflow)*

## Step 3 — Extract everything else (`FIND_INFO_WITHIN` "Patient Demographics")

This is the workhorse: a single AI step with **~70 queries**. Grouped:

| Group | Examples of extracted fields |
|-------|------------------------------|
| **Address** | `patient_address_state/city/zip`, `address_line_1`, `address_line_2` |
| **Contact** | `sex`, `patient_mobile_phone`, `patient_home_phone_number`, `patient_email`, `patient_marital_status` |
| **Primary insurance** | provider, policy/member ID, group #, relationship, state, phone, subscriber name/DOB/sex/address |
| **Secondary insurance** | same set, `secondary_*` |
| **Tertiary insurance** | same set, `tertiary_*` / `ter_*` |
| **Emergency contact** | `ec_first_name`, `ec_last_name`, `ec_mobile`, `ec_phone`, `ec_relationship` |
| **Clinical** | `allergies`, `medication_raw`, `specialty_pharmacies` (CVS Caremark / OptumRx / Accredo / AllianceRx Walgreens), `date_of_visit`, `date_of_speciment_collection` |
| **Identity** | `social_security_number`, `ssn`, `race`, `ethnicity` |
| **Provider** | `hcp_npi`, `hcp_last_name`, `hcp_first_name` |

> [!tip] These prompts are highly specific
> Many queries embed detailed instructions — e.g. the SSN prompt asks for `XXX-XX-XXXX` format, phone prompts ask for a digit string `1234567890`, and the insurance-state prompt lists the keywords to look for. The `patient_address_state` query is constrained to a hard list of all 50 states + DC (a `customEnums` whitelist), so the AI can only return a valid state name.

> [!warning] Known quirks preserved from the source
> - `presciption` / `Presciption` is misspelled consistently throughout the workflow — the variable names match the source, so search for it as-is.
> - `ec_last_name` and `ec_phone` query text appears swapped (the "last name" query references "First Name") — a likely authoring slip in the original.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

- **`TAG_PAGES`** "Tag Pages": maps a fixed set of tag names to internal tag enums; the ones not set to `NONE`: `AOB`, `CARRIER_PROOF_OF_DELIVERY`, `CMN`, `DELIVERY_NOTIFICATION`, `ELECTRONIC_REFERRAL`, `INSURANCE_CARD`, `PATIENT_DEMOGRAPHICS`, `PRESCRIPTION`, `PRIOR_AUTH_REQ`. Output feeds `tagged_pages`.
- **`FIND_INFO_WITHIN` #1** "Find Information fn, ln ,dob, branch": queries use `queryType` like `PATIENT_FIRST_NAME`, `PATIENT_LAST_NAME`, `PATIENT_DOB`, `PATIENT_MIDDLE_NAME`, plus `OTHER` for the six scan dates.
- **`FIND_INFO_WITHIN` #2** "Find Information - Patient Demographics": ~70 queries. Uses `queryType`s `PATIENT_ADDRESS_STATE/CITY/ZIP`, `PATIENT_GENDER`, `PATIENT_PHONE`, `PATIENT_EMAIL`, `PATIENT_MARITAL_STATUS`, `PATIENT_SSN`, `INSURANCE_PROVIDER_NAME`, `INSURANCE_POLICY_NUMBER`, `INSURANCE_GROUP_NUMBER`, `INSURANCE_RELATIONSHIP_TO_SUBSCRIBER`, `REFERRING_DOCTOR`, and many `OTHER`. `useRaelm: true` (Tennr's document-reading engine).
- `patient_address_state` carries a `customEnums` whitelist of all states + DC.

**Next:** `FORMAT_TEXT` "Format curr date" → [[02 — Test-Env, DOB & First Validation]].

</details>

**← Previous:** [[00 — Triggers & Intake]] | **Next →** [[02 — Test-Env, DOB & First Validation]]
