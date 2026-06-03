---
title: Step Types Explained
type: reference
tags: [referral-intake, reference, tennr, primer]
---

# Reference: Step Types Explained

> [!summary] Plain English
> This workflow is built from ~35 distinct **step types**. You don't need to know all of them, but understanding the handful that appear constantly (DETOUR, FORMAT_TEXT, UPDATE_VARIABLES, VALIDATE, MODULE, LOOP) makes the rest of the vault readable. This page is a primer.

## How the workflow is wired
Steps form a **graph**. Each step points back to its predecessor via `incomingId`, so "what runs next" = whatever step points back to the current one. A **DETOUR** is the only step that branches to multiple next-steps.

```mermaid
flowchart LR
    A["Step A"] --> B["Step B"]
    B --> D{"DETOUR"}
    D -->|condition 1| C["Branch 1 → PATH_END"]
    D -->|condition 2| E["Branch 2 → PATH_END"]
    D -->|else (null)| F["Default branch"]
```

## The constant pattern: `{{...}}` guards
Tennr fills `{{variable}}` placeholders at runtime. If a variable has **no value**, Tennr leaves the literal text `{{variable}}`. So almost every conditional includes:

> `{{x}} is empty '' OR {{x}} contains '{{'`

This means **"x is missing"** — either truly empty, or an unresolved placeholder. Recognizing this pattern explains ~half the detours in the workflow.

## Step type glossary

| Type | Count | What it does |
|------|------:|--------------|
| **PATH_END** | 189 | Ends a branch (no-op terminator) |
| **UPDATE_VARIABLES** | 130 | Set / overwrite / append a variable |
| **FORMAT_TEXT** | 111 | Build a string from variables, or run a format transform (dates, state abbreviations) |
| **DETOUR** | 100 | **Branch** — a switch/if-else (see below) |
| **CREATE_VARIABLES** | 18 | Declare new variables with initial values |
| **SEND_EMAIL** | 14 | Send an email (Outlook integration) |
| **MODULE** | 14 | Call an imported [[WeInfuse Modules\|module]] |
| **UPDATE_STAGE** | 10 | Move the case to a new [[Stages\|stage]] |
| **LOOP** | 9 | Iterate over a list (e.g. tagged pages) |
| **LOCAL_FUNCTION** | 6 | Call a [[Local Functions\|local function]] |
| **VALIDATE** | 5 | **Human-in-the-loop** review/edit checkpoint |
| **SEARCH_FOR_MATCH** | 5 | Match text against a [[Lookup Tables\|lookup table]] |
| **SPAWN_WORKFLOW** | 5 | Launch a separate workflow |
| **CREATE_OBJECT** | 5 | Build a structured object (Patient/Order/etc.) |
| **TRY_CATCH_BLOCK** | 4 | Catch errors into a variable |
| **PARSE_NUMBER / PARSE_ARRAY** | 3 + 3 | Convert text → number / JSON → list |
| **MATH** | 3 | Arithmetic (e.g. loop index + 1) |
| **CREATE_TENNR_OBJECT** | 3 | Materialize a Tennr entity (PATIENT/ORDER/DOCUMENT) |
| **DELAY** | 3 | Wait N seconds (used after login, =5s) |
| **RETRYABLE_BLOCK** | 2 | Retry the contained step up to N times |
| **SAVE_STATE** | 2 | Persist workflow state |
| **FIND_INFO_WITHIN** | 2 | **AI extraction** from the document |
| **CREDENTIAL_BLOCK** | 2 | Supply secure credentials |
| **FILL_FORM / CONFIRM_INPUT / RECEIVE_EMAIL** | 1 each | Entry points / triggers |
| **TAG_PAGES** | 1 | Classify document pages |
| **DYNAMIC_LOOKUP** | 1 | Build a selectable list for human choice |
| **EHR_STEP** | 1 | Direct EHR action (GET_PATIENT_ORDERS) |
| **CODE_BLOCK** | 1 | Run TypeScript (generates random order id) |
| **PATIENT_STEP** | 1 | Native patient match (MATCH_GIVEN) |
| **FUNCTION_INPUT / FUNCTION_OUTPUT / OUTPUT** | — | Function & workflow I/O |

## DETOUR in depth
A `DETOUR` holds `splitConditions` — each a named condition with an `expressionGroup` (one or more `variable / operand / value` tests joined by **AND/OR**). Each branch child step is tagged with the matching condition's id; a child tagged `null` is the **default/else** path.
- **`shouldExecuteAll: false`** → switch (first match wins).
- **`shouldExecuteAll: true`** → run **every** matching branch (used when multiple things can be true at once, e.g. multiple "Self" insurances or multiple document categories).

## FORMAT_TEXT in depth
- **mode `Text`**: outputs a string template, e.g. `'[{{PatientsOutputList}}]'` or a full email body.
- **mode `Variable`**: runs a **transform** via `formatVariableConfigs`, e.g. `MDY Slashes` (date → `MM/DD/YYYY`) or `State Abbreviated` (`Tennessee` → `TN`).

Related: [[🏠 Home — Referral Intake Overview]], [[Variable Glossary]].
