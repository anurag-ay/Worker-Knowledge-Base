---
title: FAQ — Common Questions
type: faq
tags: [referral-intake, faq]
---

# ❓ FAQ — Common Questions

Plain-English answers to the things people actually ask about the [[🏠 Home — Referral Intake Overview|Referral Intake workflow]]. Each answer links to the phase where the logic lives.

## Getting started

> [!question] How does a referral get into the workflow?
> Three ways: an **inbound email**, a **manual upload** (someone fills a form with the document, date received, and referral source), or the standard **confirm-input** entry. See [[00 — Triggers & Intake]].

> [!question] What information does the system pull off the document automatically?
> Almost everything: patient name, DOB, full address, phone/email, **primary/secondary/tertiary insurance** (payor, member ID, group, subscriber), emergency contact, allergies, SSN, race/ethnicity, referring provider + NPI, medication, specialty pharmacy mentions, and dates for various scans (MRI, CT, DEXA, etc.). This is done by AI extraction — see [[01 — Page Tagging & AI Extraction]].

## Patient matching

> [!question] How does it know if the patient already exists?
> It runs a **duplicate patient search** in WeInfuse by name + DOB + phone. If nothing comes back, it's treated as a **New Patient** (Create). If matches come back, a human picks the right one from a list. See [[04 — Patient Matching & Duplicate Search]] and [[Select Patient — New vs Existing]].

> [!question] What's the difference between Create, Update, and Upload?
> - **Create Patient** — patient is new; build their chart in WeInfuse from scratch.
> - **Update Patient and Upload Document** — patient exists; refresh their chart fields, add any new insurance, and attach the documents.
> - **Upload Document** — patient exists and is fine; just attach the documents.
> Full breakdown: [[Patient Option — Create vs Update vs Upload]].

## Insurance

> [!question] How many insurances can it handle?
> Up to **three** (primary, secondary, tertiary). It auto-detects how many are present and sets a "Number of Insurances" value of 0–3. See [[Number of Insurances Logic]].

> [!question] What happens if the insurance isn't in WeInfuse?
> A human flags **"Insurance Missing in WeInfuse? = YES"**, and the workflow emails **Qiara Wells, Rachel Covertino, and Peta Brown** to add it to the system. See [[07 — Insurance Normalization & Change Emails]].

> [!question] What if the insurance on the document is different from what's already on file?
> The workflow compares extracted vs. on-file insurance and, if they differ, emails **insurancechange@thrivewellinfusion.com** with the old and new details. See [[07 — Insurance Normalization & Change Emails]].

> [!question] Why does it copy patient info into the insurance subscriber?
> When the subscriber relationship is **"Self"**, the patient *is* the subscriber — so it copies their name, DOB, and address into the subscriber fields. See [[Self-Relationship Subscriber Copy]].

## Output & notifications

> [!question] Who gets notified when a referral comes in?
> The intake team gets a **referral notification email** (recipients in [[Email Notifications]]), and the patient is logged to a **tracking spreadsheet**. Specific document types (copay, McKesson, TOUCH, specialty pharmacy, prescriptions) trigger **additional routing emails** to specialized teams. See [[09 — Spreadsheet Logging & Referral Email]] and [[11 — Final Routing Emails & Order Creation]].

> [!question] What actually gets written into WeInfuse?
> Depending on the path: a **new patient record**, **updated patient fields**, **added insurance(s)**, and **uploaded documents** (each tagged with category, description, and date). See [[10 — WeInfuse Write-Back (Create-Update-Upload)]].

> [!question] What's a "continuity patient"?
> A patient continuing existing care. When flagged, and there's a clinical document, the workflow spawns a separate **Continuity Worker** workflow. See [[09 — Spreadsheet Logging & Referral Email]].

## Behind the scenes

> [!question] Why does it log into WeInfuse more than once?
> Sessions can expire between the long human-review pauses, so it re-runs the [[Local Functions|Login routine]] before each batch of EHR writes.

> [!question] What are those `{{...}}` things in the docs?
> Those are **Tennr variables** — placeholders filled in at runtime (e.g. `{{first_name}}`). If a variable never got a value, Tennr leaves the literal `{{...}}` text, which is why the workflow constantly checks `contains '{{'` to detect "missing." See [[Step Types Explained]] and [[Variable Glossary]].

> [!question] What's the "Test Env" branch about?
> A safety hatch: if the triggering user's email is a Tennr address, the patient is overridden to a fixed **Test Person (DOB 08/18/1958)** so test runs don't create real patients. See [[02 — Test-Env, DOB & First Validation]].
