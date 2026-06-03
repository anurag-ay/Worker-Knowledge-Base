---
title: Local Functions
type: reference
tags: [referral-intake, reference, function]
---

# Reference: Local Functions

> [!summary] Plain English
> A **local function** is a reusable block of steps defined once and called from multiple places — like a function in code. This workflow has two: **Call Login module** (the real one — handles WeInfuse authentication) and **Inline Documentation** (a no-op placeholder used as a label/marker).

## 1. Call Login module
The WeInfuse authentication routine. Called from [[02 — Test-Env, DOB & First Validation]]→[[03 — WeInfuse Login]], from the existing-patient path in [[04 — Patient Matching & Duplicate Search]], and again before write-back in [[10 — WeInfuse Write-Back (Create-Update-Upload)]] — re-authenticating each time so the session is fresh.

```mermaid
flowchart TD
    I["Function input"] --> P["is_prod = true"]
    P --> L["get_locations (connectivity, in try/catch)"]
    L --> E{"is_prod?"}
    E -->|false → Dev| DC["Credential block (dev)<br/>→ retryable → login (no OTP)"]
    E -->|true → Staging/Prod| PC["Credential block (prod)<br/>cred_otp = credential.OTP<br/>→ retryable → login (with OTP)"]
    DC --> O["Function output"]
    PC --> O
```

- Uses **two credential blocks** (dev vs prod), reads an **OTP** for production, and wraps the login `MODULE` in a **retryable block (≤5 retries)**.
- Full step list in [[03 — WeInfuse Login]] technical detail.

## 2. Inline Documentation
A two-step function (`FUNCTION_INPUT` → `FUNCTION_OUTPUT`) with no operations. It's invoked at a few points (e.g. before each `add_insurance_to_patient` call) purely as a **named marker / documentation anchor** in the flow — it does nothing functionally.

> [!info] How functions are linked
> A `LOCAL_FUNCTION` "call" step carries a `callFunctionId` pointing to the function's definition (a `FUNCTION_INPUT` whose `parentFunctionId` matches). Function-body steps have `workflowBlockType = LOCAL_FUNCTION`. This is how Tennr separates the reusable definition from its call sites.

---

<details>
<summary><b>🔧 Technical detail</b></summary>

| Function | id (`parentFunctionId`) | body steps |
|----------|--------------------------|-----------|
| Call Login module | `6a1d84dba28f64b9b85ee225` | 20 |
| Inline Documentation | `6a1d84dba28f64b9b85ee20f` | 2 |

**Call Login module** body: `CREATE_VARIABLES is_prod='true'` → `TRY_CATCH` → `MODULE get_locations(useProd←is_prod)` → `DETOUR "Detour : Login"` (`Dev Environment` is_prod=='false' / `Staging OR Production` is_prod=='true'):
- Dev: `CREDENTIAL_BLOCK 7fb51d4d-… (priority 2)` → `RETRYABLE_BLOCK(5)` → `MODULE login (wi_email←credential.Username, wi_password←credential.Password, one_time_password←'', useProd←is_prod)`.
- Prod: `CREDENTIAL_BLOCK 5a0c4ee3-… (priority 1)` → `FORMAT_TEXT cred_otp={{credential.OTP}}` → `RETRYABLE_BLOCK(5)` → `MODULE login (…, one_time_password←cred_otp)`.

**Inline Documentation** body: `FUNCTION_INPUT` (no inputs) → `FUNCTION_OUTPUT` (no outputs).

</details>

Related: [[WeInfuse Modules]], [[Step Types Explained]].
