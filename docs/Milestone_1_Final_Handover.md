# CineSlate 360 – Milestone 1 Final Handover

> **Project:** CineSlate 360 – Film Production Scheduling & Crew Command Center | **Target Org Alias:** `CineSlateDev` | **API Version:** `68.0` (`Winter '27`) | **Handover Date:** `2026-12-22`

---

## 1. Milestone 1 Executive Sign-Off
Milestone 1 (**Salesforce Data Model, Security Foundation, Lightning App & Verified Test Evidence**) is **complete and audited** in `CineSlateDev` and local DX source (`force-app/main/default/`). All `7` custom objects, `108` custom fields, `6` Master-Detail and `8` Lookup relationships, `6` Roll-Up Summaries, `7` Formulas, `23` Validation Rules, `7` Custom Tabs, `7` Page Layouts, `7` Compact Layouts, `1` Lightning App (`CineSlate_360`), `4` Permission Sets, `3` Public Groups, `5` Sharing Criteria Rules (`3` files), and `1` Custom Permission are deployed, reflected identically in local metadata, and verified.

### Deployment Ledger (`CineSlateDev`)
1. **`0AfgL00000jUFSjSAO` (`168/168 Succeeded`):** Initial M1 schema, layouts, tabs, validation rules, permission sets, public groups, custom permission, and `Production__c` sharing rules.
2. **`0AfgL00000jUM9GSAW` (`2/2 Succeeded`):** Updated `Assignment__c.Estimated_Pay__c` and `Location_Booking__c.Estimated_Total_Cost__c` to `<formulaTreatBlanksAs>BlankAsBlank</formulaTreatBlanksAs>`.
3. **`0AfgL00000jUV1HSAW` (`5/5 Succeeded`):** Deployed `CineSlate_360` Lightning Application and added app visibility to all `4` `CineSlate_*` Permission Sets.
4. **`0AfgL00000jUqDlSAK` (`16/16 Succeeded`):** Converted `9` core fields from `<required>true</required>` to `<required>false</required>`, added `3` Validation Rules (`Require_Production_Core_Fields`, `Require_Crew_Core_Fields`, `Require_Booking_Core_Fields`), and updated all `4` Permission Sets to preserve Finance Read-Only FLS; purged all `9` auto-inserted `Standard Platform User` `FieldPermissions` rows (`0` remaining).
5. **`0AfgL00000jUvq9SAC` (`4/4 Succeeded`):** Deployed `Crew_Member__c.Share_Crew_With_Finance` and `Location__c.Share_Locations_With_Schedulers` Sharing Criteria Rules.
6. **`0AfgL00000jUyBJSA0` (`Dry-Run Validated, 4/4 Tests Passing, 0 Persisted`):** Verified all `4` personas using `System.runAs` + `WITH USER_MODE`, `AccessLevel.USER_MODE`, `Security.stripInaccessible`, `Schema` Describe, and negative `Prevent_Unauthorized_Approval_Change` assertions (`0` Apex classes persisted).

---

## 2. Reconciled Architecture Decisions (For Milestone 2–4 Teammates)
1. **Non-Conflicting Booking Object (`Location_Booking__c`):** Approved and used instead of `Booking__c` to completely preserve existing Train Booking (`Booking__c`, `Train__c`, `Passenger__c`). All M2–M4 Flows, Apex, and LWCs targeting venue reservations must use `Location_Booking__c`.
2. **Production End Date (`Production__c.End_Date__c`):** Standardized on `End_Date__c` (alongside `Start_Date__c` and optional `Actual_Wrap_Date__c`). `Shoot_Day__c.Valid_Shoot_Date_Range` validates `Shoot_Date__c` against `[Start_Date__c, End_Date__c]`.
3. **Overnight Shoot Support (`DateTime` Windows):** `Shoot_Day__c` (`Name` = Text `Shoot Day Title`) and `Assignment__c` both use explicit `Start_Time__c` (`DateTime`) and `End_Time__c` (`DateTime`), validated via `End_Time__c > Start_Time__c`.
4. **Security-Compatible Expense Approvals:** `Expense__c.Approval_Status__c` defaults to `Draft` (`required=false`), is Read-Only (`editable=false`) on `CineSlate_Scheduler_Coordinator`, and is guarded by `Prevent_Unauthorized_Approval_Change` (`!$Permission.CineSlate_Approve_Expenses && $Profile.Name != "System Administrator"`).
5. **Email Normalization Hook (`Crew_Member__c.Email_Normalized__c`):** Unique case-insensitive `Text(255)` field is deployed; Milestone 2/3 Before-Save automation must populate `LOWER(TRIM(Email__c))` before uniqueness evaluation.
6. **Cross-Object Formula FLS Alignment:** Financial formulas (`Estimated_Pay__c`, `Estimated_Total_Cost__c`, `Remaining_Budget__c`, `Budget_Utilization_Pct__c`) are restricted consistently in Permission Set FLS on `CineSlate_Scheduler_Coordinator` and `CineSlate_Crew_Read_Only`.

---

## 3. Security, Licensing & Cleanliness Verification
- **Active CineSlate Assignee:** Only the authenticated Project Owner holds `CineSlate_Production_Admin`.
- **Temporary Test Users Cleaned Up:** All `3` temporary `Standard Platform User` test accounts (`CineSlate Test Finance`, `CineSlate Test Scheduler`, `CineSlate Test Crew`) are deactivated (`IsActive = false`), removed from all Permission Sets (`3 -> 0`) and Public Groups (`3 -> 0`), and `0` leftover `Standard Platform User` `FieldPermissions` remain (`9 -> 0`).
- **Premature M2/M3 Check:** `0` CineSlate Flows and `0` custom Apex classes/triggers/LWCs exist locally or in `CineSlateDev`.
- **Licenses:** `Salesforce` (`4/4` used — existing org accounts preserved); `Salesforce Platform` (`0/6` used — `6` free).
- **Synthetic Demo Dataset (`CS360-TEST-*`):** Preserved cleanly (`2` `Production__c`, `2` `Location__c`, `3` `Crew_Member__c`, `3` `Shoot_Day__c`, `5` `Assignment__c`, `5` `Expense__c`, `2` `Location_Booking__c`).
- **Train Booking Protection Verified:** `Train__c` (`2` records, `21` fields), `Passenger__c` (`1` record, `17` fields, `Valid_Age`), `Booking__c` (`0` records, `19` fields), `Train_Booking_Management`, active `Passenger_Registration_Flow`, `Fare_Editor`, and existing Train Booking users/profiles remain untouched.

---

## 4. Handover Artifacts Index
- [TEAM_HANDOVER.md](../TEAM_HANDOVER.md) — Git clone, branching (`main`, `milestone-1`–`milestone-4`), CLI auth, safety rules, shared org coordination, M2/M3 conflict prevention, and integration plan.
- [CineSlate360_Data_Dictionary.md](./CineSlate360_Data_Dictionary.md) — Complete API names, field types, formulas, roll-ups, validation rules, and sharing specs.
- [Milestone_1_Functional_Test_Report.md](./Milestone_1_Functional_Test_Report.md) — Results for `23/23` validation rules, `6/6` roll-ups, `7/7` formulas, and synthetic relationships.
- [Milestone_1_Security_Test_Report.md](./Milestone_1_Security_Test_Report.md) — Non-admin user-mode security verification (`4/4` test methods, live `UserRecordAccess`, and defect remediations).
- [Milestone_1_Screenshot_Guide.md](./Milestone_1_Screenshot_Guide.md) — Step-by-step Salesforce UI capture checklist (`Pending Manual Capture`).
- [Milestone_1_Completion_Checklist.md](./Milestone_1_Completion_Checklist.md) — Milestone 1 traceability and sign-off.
