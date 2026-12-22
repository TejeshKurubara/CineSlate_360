# CineSlate 360 – Milestone 1 Security Test Report

> **Target Org Alias:** `CineSlateDev` | **API Version:** `68.0` (`Winter '27`) | **Completion Date:** `2026-12-22`

---

## 1. Executive Security Summary
- **Overall Automated & Runtime Security Verification:** **PASSED (`6/6` Security Scenarios; `4/4` User-Mode Test Methods in `CineSlate_M1_SecurityVerificationTest`, `0` Failures, `0` Pending Automated Checks).**
- **Genuine Non-Admin Test Isolation:** Approved creation of **3 isolated `Standard Platform User` test users** using non-routable `.invalid` emails, `UserPermissionsSFContentUser = false`, and `triggerUserEmail = false`. All 4 personas (`CineSlate_Production_Admin`, `CineSlate_Finance_Controller`, `CineSlate_Scheduler_Coordinator`, `CineSlate_Crew_Read_Only`) were exercised using **user-mode enforcement** (`WITH USER_MODE`, `AccessLevel.USER_MODE`, `Security.stripInaccessible`, `Schema` Describe checks, and live `UserRecordAccess` queries) — never relying on `System.runAs` + System Mode alone.
- **Zero Persisted Test Code in Org:** The user-mode Apex verification class executed via `--dry-run` (`RunSpecifiedTests`, Deploy ID `0AfgL00000jUyBJSA0`, `4/4` Passing in `3.82s`). Live org verification confirmed **`0` custom/CineSlate Apex classes** (`ApexClass` list shows only managed `devedapp__*` classes) and **`0` CineSlate Flows**.
- **Two Security Defects + Profile FLS Leak Remediated Cleanly:** Both a Permission Set FLS leakage vector on `9` universally required fields (`9` auto-inserted `FieldPermissions` rows on `Standard Platform User` purged down to `0`) and missing Edit Sharing Rules on `Crew_Member__c` (`Read` OWD) and `Location__c` (`Read` OWD) were resolved in local metadata and org (`0AfgL00000jUqDlSAK`, `0AfgL00000jUvq9SAC`), then re-verified without weakening any restriction.
- **Cleanup Completed:** All 3 temporary test users were deactivated (`IsActive = false`), their 3 `PermissionSetAssignment` and 3 `GroupMember` rows were removed, all `6` `Salesforce Platform` licenses returned to `0 Used / 6 Available`, only the authenticated Project Owner retains `CineSlate_Production_Admin`, `CS360-TEST-*` demo records remain preserved (`2, 2, 3, 3, 5, 5, 2`), and Train Booking remains untouched.

---

## 2. Isolated Test User & License Audit (`CineSlateDev`)

| Persona / Label | Profile | Email Pattern | Permission Set & Group Assigned During Test | Post-Test Cleanup State |
| :--- | :--- | :--- | :--- | :--- |
| `Authenticated Project Owner` | `System Administrator` (`Salesforce` license) | Org Owner | `CineSlate_Production_Admin` | **Active Owner Retained** (`CineSlate_Production_Admin` retained) |
| `CineSlate Test Finance` | `Standard Platform User` | Fictional `.invalid` | `CineSlate_Finance_Controller` + `CineSlate_Finance_Team` | **`IsActive = false`**, PermSet & Group removed |
| `CineSlate Test Scheduler` | `Standard Platform User` | Fictional `.invalid` | `CineSlate_Scheduler_Coordinator` + `CineSlate_Scheduler_Team` | **`IsActive = false`**, PermSet & Group removed |
| `CineSlate Test Crew` | `Standard Platform User` | Fictional `.invalid` | `CineSlate_Crew_Read_Only` + `CineSlate_Crew_Viewers` | **`IsActive = false`**, PermSet & Group removed |

### Post-Cleanup Org License Verification
- **`Salesforce`:** `Total = 4`, `Used = 4`, `Available = 0` (existing org accounts preserved untouched).
- **`Salesforce Platform`:** `Total = 6`, `Used = 0`, `Available = 6` (all `3` temporary test licenses cleanly released).

---

## 3. Organization-Wide Defaults, Sharing Rules & Live `UserRecordAccess` Matrix

### OWD & Sharing Rules (`5` Active CineSlate Sharing Criteria Rules Across `3` Files)
- **`Production__c` (`Private` / `Private`):**
  1. `Share_Productions_With_Finance` -> `CineSlate_Finance_Team` (`Edit`)
  2. `Share_Productions_With_Schedulers` -> `CineSlate_Scheduler_Team` (`Edit` — enables `writeRequiresMasterRead=true` child CRUD)
  3. `Share_Productions_With_Crew` -> `CineSlate_Crew_Viewers` (`Read`)
- **`Crew_Member__c` (`Read` / `Private`):**
  4. `Share_Crew_With_Finance` -> `CineSlate_Finance_Team` (`Edit`) *(added in Defect #2 remediation via `0AfgL00000jUvq9SAC`)*
- **`Location__c` (`Read` / `Private`):**
  5. `Share_Locations_With_Schedulers` -> `CineSlate_Scheduler_Team` (`Edit`) *(added in Defect #2 remediation via `0AfgL00000jUvq9SAC`)*
- **`Shoot_Day__c`, `Assignment__c`, `Expense__c`, `Location_Booking__c`:** `ControlledByParent` with `writeRequiresMasterRead = true` on all `6` Master-Detail fields.

### Live Org `UserRecordAccess` Matrix (Owner-Created `CS360-TEST Midnight Horizon` Records)

| Object (Sample Record) | Admin (Owner) | Finance Test User | Scheduler Test User | Crew Read-Only Test User |
| :--- | :--- | :--- | :--- | :--- |
| `Production__c` (`CS360-TEST Midnight Horizon`) | `R=true, E=true, D=true` | `R=true, E=true, D=false` | `R=true, E=false, D=false` | `R=true, E=false, D=false` |
| `Location__c` (`CS360-TEST Harbor Stage 4`) | `R=true, E=true, D=true` | `R=true, E=false, D=false` | `R=true, E=true, D=false` | `R=true, E=false, D=false` |
| `Crew_Member__c` (`CS360-TEST Elena Voss`) | `R=true, E=true, D=true` | `R=true, E=true, D=false` | `R=true, E=false, D=false` | `R=true, E=false, D=false` |
| `Shoot_Day__c` (`CS360-TEST Day 01 - Stage Prep`) | `R=true, E=true, D=true` | `R=true, E=false, D=false` | `R=true, E=true, D=false` | `R=true, E=false, D=false` |
| `Assignment__c` (`ASN-00001`) | `R=true, E=true, D=true` | `R=true, E=false, D=false` | `R=true, E=true, D=false` | `R=true, E=false, D=false` |
| `Location_Booking__c` (`BKG-00001`) | `R=true, E=true, D=true` | `R=true, E=true, D=false` | `R=true, E=true, D=false` | `R=true, E=false, D=false` |
| `Expense__c` (`EXP-00001`) | `R=true, E=true, D=true` | `R=true, E=true, D=false` | `R=true, E=true, D=false` | **`R=false, E=false, D=false`** |

---

## 4. Security Defects Identified & Fixed (+ Profile FLS Cleanup)

1. **Defect #1 – Universal Required Field Metadata Bypassed Finance Read-Only FLS + Profile `FieldPermissions` Cleanup:**
   - **Root Cause:** On `Production__c` (`Status__c`, `Start_Date__c`, `End_Date__c`), `Crew_Member__c` (`Department__c`, `Primary_Role__c`, `Availability_Status__c`), and `Location_Booking__c` (`Booking_Status__c`, `Start_Date__c`, `End_Date__c`), `<required>true</required>` forced Edit access org-wide, allowing `CineSlate_Finance_Controller` to update `Production__c.Status__c`.
   - **Metadata Fix (`0AfgL00000jUqDlSAK`, `16/16`):** Converted all `9` fields in local & org metadata to `<required>false</required>`, deployed `3` Validation Rules (`Require_Production_Core_Fields`, `Require_Crew_Core_Fields`, `Require_Booking_Core_Fields`), updated all `4` Permission Sets (`editable=false` for Finance; `editable=true` retained where authorized), and verified blank-field blocking (`VR_CORE_P/C/B=PASS_BLOCKED`).
   - **`Standard Platform User` `FieldPermissions` Cleanup:** Changing an already-deployed field from `required=true` to `required=false` caused Salesforce to auto-insert `9` `FieldPermissions` rows (`PermissionsRead=true`, `PermissionsEdit=true`) on the `Standard Platform User` profile. All `9` CineSlate-specific profile `FieldPermissions` rows were deleted cleanly (`FOUND_LEFTOVER_FPS=9` -> `REMAINING_LEFTOVER_FPS=0`, re-confirmed `POST_STD_PLAT_LEFTOVER_FP=0` post-cleanup). Unrelated org profiles and Train Booking components were never altered.
2. **Defect #2 – Cross-Owner Record Edit Blocked Under `Public Read Only` (`Read`) OWD:**
   - **Root Cause:** `Crew_Member__c` and `Location__c` have OWD `Read`, so Admin-owned records could not be edited by Finance (`Crew_Member__c.Day_Rate__c`) or Scheduler (`Location__c`) despite Permission Set Object Edit grants.
   - **Fix (`0AfgL00000jUvq9SAC`, `4/4`):** Added `Crew_Member__c.Share_Crew_With_Finance` (`Edit` -> `CineSlate_Finance_Team`) and `Location__c.Share_Locations_With_Schedulers` (`Edit` -> `CineSlate_Scheduler_Team`), confirmed in local `force-app/main/default/sharingRules/`, live `UserRecordAccess`, and user-mode DML tests.

---

## 5. Runtime Verification Matrix (`CineSlate_M1_SecurityVerificationTest` – Dry-Run `0AfgL00000jUyBJSA0`)

| Test ID | Scenario & Personas Verified | Genuine User-Mode Mechanisms Used | Result |
| :--- | :--- | :--- | :---: |
| `SEC-01` | **Admin Full Access (`testProductionAdminUserMode`):** Project Owner reads Production budgets/formulas & all Crew PII, creates & approves `Expense__c`, holds `isCreateable`/`isDeletable`. | `System.runAs(adminU)` + `WITH USER_MODE` + `AccessLevel.USER_MODE` + `Schema` Describe | **PASS** |
| `SEC-02` | **Pre-Assignment & Base Profile Isolation:** Confirmed Project Owner prior to PermSet assignment only saw universal fields (`3,2,3,6,6,5,5`), and `Standard Platform User` has `0` CineSlate `ObjectPermissions` and `0` leftover `FieldPermissions`. | Live `sf sobject describe` + `ObjectPermissions`/`FieldPermissions` queries | **PASS** |
| `SEC-03` | **Finance Controller (`testFinanceControllerUserMode`):** Reads shared `Production__c` & financial formulas; edits `Contingency_Reserve__c` & `Crew_Member__c.Day_Rate__c`; creates/approves `Expense__c` (`CineSlate_Approve_Expenses`); **blocked** from `Production__c.Status__c`, `Crew_Member__c.Primary_Role__c`, `Location_Booking__c.Booking_Status__c` edits, `Production__c` insert, `Expense__c` delete, and all 6 Crew PII fields (`Email__c`, `Email_Normalized__c`, `Phone__c`, `Union_Affiliation__c`, `Emergency_Contact_Name__c`, `Emergency_Contact_Phone__c`). | `System.runAs(finU)` + `WITH USER_MODE` (`QueryException` on all 6 PII fields) + `AccessLevel.USER_MODE` + `Security.stripInaccessible(UPDATABLE)` + `Schema` Describe + `UserRecordAccess` | **PASS** |
| `SEC-04` | **Scheduler Coordinator & Approval VR (`testSchedulerCoordinatorUserModeAndValidation`):** Edits shared `Location__c`; creates child `Shoot_Day__c`, `Assignment__c`, and `Draft` `Expense__c`; reads non-financial formulas (`Department__c`, `Shoot_Date__c`); **blocked** on all 6 `Production__c` financial fields, `Daily_Budget_Cap__c`, Crew rates/PII, and `Assignment__c` financial/cross-object formula (`Agreed_Day_Rate__c`, `Overtime_Hours__c`, `Estimated_Pay__c`). Two-layer approval guard proved: **Layer 1** Scheduler `Approval_Status__c` `isUpdateable() == false` + `USER_MODE` update rejected; **Layer 2** temporary FLS-only PermSet without `CineSlate_Approve_Expenses` rejected `Approved`/`Paid`/`Rejected` on insert & update via `Prevent_Unauthorized_Approval_Change` (`StatusCode.FIELD_CUSTOM_VALIDATION_EXCEPTION`). | `System.runAs(schedU)` + `WITH USER_MODE` + `AccessLevel.USER_MODE` + `Schema` Describe + `UserRecordAccess` | **PASS** |
| `SEC-05` | **Crew Read-Only (`testCrewReadOnlyUserMode`):** Reads shared `Production__c` schedules/roll-ups (`Total_Shoot_Days__c`, `Completed_Shoot_Days__c`) and non-financial formulas (`Department__c`, `Shoot_Date__c`, `Booking_Days__c`); `Expense__c` completely denied (`isAccessible=false`, `WITH USER_MODE` blocked); **blocked** on all budget/rate/pay/deposit/cross-object financial formulas (`Remaining_Budget__c`, `Budget_Utilization_Pct__c`, `Estimated_Pay__c`, `Estimated_Total_Cost__c`, `Daily_Rate__c`, `Daily_Budget_Cap__c`), all Crew PII/rates, and all writes (`AccessLevel.USER_MODE`); `Security.stripInaccessible(READABLE)` strips financial fields while preserving `Name`. | `System.runAs(crewU)` + `WITH USER_MODE` + `AccessLevel.USER_MODE` + `Security.stripInaccessible(READABLE)` + `Schema` Describe + `UserRecordAccess` | **PASS** |
| `SEC-06` | **Train Booking Protection (`Org-wide Audit`):** `Booking__c` (`0` recs, `19` fields), `Train__c` (`2` recs, `21` fields), `Passenger__c` (`1` rec, `17` fields, `Valid_Age`), `Train_Booking_Management`, active `Passenger_Registration_Flow`, `Fare_Editor`, and existing Train Booking users/profiles confirmed unchanged post-cleanup. | SOQL counts, `Schema` Describe, `FlowDefinitionView`, `AppDefinition`, `PermissionSet`, `User` queries | **PASS** |

---

## 6. Final Check Summary
- **Passed:** `4/4` Apex user-mode security test methods (`0AfgL00000jUyBJSA0`), `6/6` security scenarios (`SEC-01` – `SEC-06`), `23/23` CineSlate validation rules, `7/7` formulas, `6/6` roll-ups.
- **Failed:** `0`.
- **Pending:** `0` automated checks; manual UI screenshot capture remains pending user execution per [Milestone_1_Screenshot_Guide.md](./Milestone_1_Screenshot_Guide.md).
