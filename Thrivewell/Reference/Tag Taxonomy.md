---
title: Tag Taxonomy
type: reference
tags: [referral-intake, reference, documents, tags]
---

# Reference: Tag Taxonomy

> [!summary] Plain English
> Every page of a referral is classified with a **tag** (document type). Those tags drive three things: which flags get set, which spreadsheet bucket the page lands in, and which team gets emailed. This page lists the tags and the groupings the workflow applies.

## Tags assigned at intake (`TAG_PAGES`)
Tags actively recognized (mapped to a non-`NONE` enum) when pages are first classified:
**AOB · Carrier Proof of Delivery · CMN · Delivery Notification · Electronic Referral · Insurance Card/Eligibility · Patient Demographics · Prescription · Prior Authorization Request**

(Many more tag *names* exist in the config but are mapped to `NONE` at this step; they're still recognized later by the category detours.)

## Flag-setting tags (Phase 4 page loop)
| Tag | Sets flag |
|-----|-----------|
| Lab Results / Lab orders | `dosc_flag = TRUE` |
| Progress Notes | `dov_flag = TRUE` |
| MRI Scans (MRI Brain, Thoracic/Cervical Spine, …) | `MRI Scan Flag` |
| PET / CT Amyloid Brain Scan | `Amyloid Brain Scan Flag` |
| CT Scan | `CT Scan Flag` |
| DEXA | `DEXA Flag` |
| Colonoscopy | `Colonoscopy Flag` |
| Prescription | `Presciption Flag` *(sic)* |

## Spreadsheet buckets (Phase 8)
| Bucket | Tags |
|--------|------|
| **Clinical document** | Prescription, Letter of Medical Necessity (LOMN), Clearance Letter, CMS Reg #, Ok to Infuse Letter, Test not performed, Progress Notes, CAS, Vaccine Records, APOE Report, MRI/Amyloid/CT/DEXA/Colonoscopy, Lab Results, Lab orders, Medication List, Leqembi Screening, Consults/Outside Records, Pharmacy Notes, Referral Copy, Supporting Medical Documentation |
| **Patient demo** | Demographics, Insurance Card, Driver's License |
| **Copay assist** | PAD: Copay Program Approval, PATH Virtual Mastercard (PATH VMC), PAD: Foundation Program Approval, PAD: Claim Receipt, PAD: Payment Issued to Patient, PAD: Payment Confirmation, PAD: Unprocessed Copay Claim, PAD: Patient Enrollment Form (PEF), Signed ABN Form, EOB Receipt, Summary of Benefits, Rebate Request, Denied/Rejected Claim, Copay Program Withdrawal, Free Drug Enrollment |

## Date-extraction categories (Phase 8 "tag names" detour)
Each page's date is extracted under one of these groupings → appended to `tag_list_raw`:
**Financial · Others (Progress Notes / Prescription / misc) · Consults/Outside Records (+ sample: CAS, Vaccine Records, APOE Report) · Diagnostic/Imaging (MRI) · Labs · Medication List · Insurance card · Demographics · Amyloid (PET/CT) · CT Scan · DEXA · Colonoscopy · Other · Leqembi Screening · Pharmacy Notes · Referral Copy · Supporting Medical Documentation · McKesson Documents**

## Email-routing tags (Phase 11)
| Tag group | Routed to |
|-----------|-----------|
| Prescription | → builds a Tennr **Order** (no email) |
| Copay/financial (PAD set, PATH VMC, ABN, EOB, Summary of Benefits, rebate, denied claim, free drug…) | pbrown/jbrown/jcarrascal (+ aponce/aoakes if location 1424) |
| TOUCH Authorization / TOUCH Denial | neuro@ |
| McKesson Documents | ylisker/mstareshefsky |

> [!note] The same tag appears in several groupings
> "Prescription," for example, is a flag-setter, a Clinical-bucket member, and an Order-builder. A tag's *meaning* is fixed; what the workflow *does* with it depends on the phase. See [[Document Category Routing]].

Related: [[01 — Page Tagging & AI Extraction]], [[08 — Document Date Tagging]], [[11 — Final Routing Emails & Order Creation]].
