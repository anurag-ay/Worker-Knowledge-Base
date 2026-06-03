---
title: 03 — WeInfuse Login
type: phase
phase: 3
tags: [referral-intake, phase, weinfuse, auth]
---

# Phase 3 — WeInfuse Login

> [!summary] Plain English
> Before the workflow can read or write anything in the WeInfuse EHR, it has to **log in**. This is handled by a reusable sub-routine (a "local function") called **Call Login module**. It fetches credentials, handles a **one-time password (OTP)** for production, and establishes a session. Because human-review pauses can last long enough for a session to expire, this same login routine is **called again** later before each batch of EHR writes (in [[10 — WeInfuse Write-Back (Create-Update-Upload)]]).

## What the login routine does

```mermaid
flowchart TD
    S["Call Login module"] --> P["is_prod = true"]
    P --> TC["Try/Catch: get_locations<br/>(verifies connectivity)"]
    TC --> E{"Environment?"}
    E -->|Dev| DEV["Credential block (dev)<br/>→ login module (no OTP)"]
    E -->|Staging / Production| PROD["Credential block (prod)<br/>read OTP from credential<br/>→ Retryable login (≤5 retries)<br/>→ login module WITH OTP"]
    DEV --> O["Function Output"]
    PROD --> O
```

- **Credential blocks** securely supply the WeInfuse username/password (and OTP). Two credential sets exist — one for **dev**, one for **staging/production**.
- **OTP handling:** in production the routine reads `credential.OTP` into `cred_otp` and passes it to the login module. Dev login skips OTP.
- **Retryable block (≤5 attempts):** login is wrapped so a transient failure (e.g. OTP timing) is retried up to 5 times.

> [!info] Why "login" appears multiple times in the workflow
> This is a **`LOCAL_FUNCTION`** — defined once, called from several places. You'll see "Call Login module" invoked in Phase 2→3, again before patient extraction, and again in Phase 10. Each call re-authenticates so the session is fresh for the EHR calls that follow. Full definition: [[Local Functions]].

---

<details>
<summary><b>🔧 Technical detail</b></summary>

**Function id:** `6a1d84dba28f64b9b85ee225` ("Call Login module"), 20 steps, `workflowBlockType: LOCAL_FUNCTION`.

Sequence inside the function:
1. `CREATE_VARIABLES` `is_prod = "true"` (Option).
2. `TRY_CATCH_BLOCK` → `MODULE` `/ehr/weinfuse/get_locations` (input `useProd ← is_prod`). Connectivity check.
3. `DETOUR` "Detour : Login":
   - **Dev Environment** (`is_prod == 'false'`): `CREDENTIAL_BLOCK` (credentialId `7fb51d4d-...`, priority 2) → `RETRYABLE_BLOCK` (max 5) → `MODULE` `/ehr/weinfuse/login` with `wi_email ← credential.Username`, `wi_password ← credential.Password`, `one_time_password ← (empty)`, `useProd ← is_prod`.
   - **Staging/Production** (`is_prod == 'true'`): `CREDENTIAL_BLOCK` (credentialId `5a0c4ee3-...`, priority 1) → `FORMAT_TEXT` `cred_otp = {{credential.OTP}}` → `RETRYABLE_BLOCK` (max 5) → `MODULE` `/ehr/weinfuse/login` with `one_time_password ← cred_otp`.
4. `FUNCTION_OUTPUT`.

Related module: [[WeInfuse Modules#login|/ehr/weinfuse/login]], [[WeInfuse Modules#get_locations|/ehr/weinfuse/get_locations]].

</details>

**← Previous:** [[02 — Test-Env, DOB & First Validation]] | **Next →** [[04 — Patient Matching & Duplicate Search]]
