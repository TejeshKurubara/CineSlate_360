# CineSlate 360 – Milestone 1 Functional Test Report

> **Target Org Alias:** `CineSlateDev` | **API Version:** `68.0` (`Winter '27`) | **Executed By:** Authenticated Project Owner (`CineSlate_Production_Admin`) | **Date:** `2026-12-22`

---

## 1. Executive Summary
- **Lightning Application (`CineSlate_360`):** Deployed (`Deploy ID: 0AfgL00000jUV1HSAW`, `5/5` components) with `Standard` navigation, cinematic `#1B2234` header branding, and all 10 required tabs (`Home`, `Production__c`, `Shoot_Day__c`, `Crew_Member__c`, `Assignment__c`, `Location__c`, `Location_Booking__c`, `Expense__c`, `Reports`, `Dashboards`), plus visibility configured on all 4 `CineSlate_*` Permission Sets.
- **Formula Defect Detected & Resolved (`BlankAsBlank`):** Initial functional testing exposed `BlankAsZero` coercing null rate overrides (`Agreed_Day_Rate__c`, `Negotiated_Daily_Rate__c`) to `0` inside `BLANKVALUE(...)` on `Assignment__c.Estimated_Pay__c` and `Location_Booking__c.Estimated_Total_Cost__c`. Both formula fields were updated to `<formulaTreatBlanksAs>BlankAsBlank</formulaTreatBlanksAs>`, deployed (`Deploy ID: 0AfgL00000jUM9GSAW`, `2/2`), and re-verified with exact expected values.
- **Validation Rules (`23/23` Active & Verified):**
  - All `20` original Validation Rules are verified — including the negative branch of `Expense__c.Prevent_Unauthorized_Approval_Change` (tested on `Approved`, `Paid`, and `Rejected` for both insert and update under non-admin user mode `AccessLevel.USER_MODE` in dry-run `0AfgL00000jUyBJSA0`, rejecting with `StatusCode.FIELD_CUSTOM_VALIDATION_EXCEPTION`).
  - Additionally, `3` core-field Validation Rules (`Production__c.Require_Production_Core_Fields`, `Crew_Member__c.Require_Crew_Core_Fields`, `Location_Booking__c.Require_Booking_Core_Fields`) were deployed (`Deploy ID: 0AfgL00000jUqDlSAK`, `16/16`) during Phase 1D security hardening so those 9 fields could use `<required>false</required>` and remain Read-Only for `CineSlate_Finance_Controller`; all `3` new rules blocked missing required fields in post-deploy tests (`VR_CORE_P=PASS_BLOCKED`, `VR_CORE_C=PASS_BLOCKED`, `VR_CORE_B=PASS_BLOCKED`).
- **Train Booking Protection:** Confirmed unchanged (`Train__c`: `2` records, `21` total fields; `Passenger__c`: `1` record, `17` total fields, `Valid_Age` rule intact; `Booking__c`: `0` records, `19` total fields; `Train_Booking_Management` app, active `Passenger_Registration_Flow`, and `Fare_Editor` intact).

---

## 2. Synthetic Test Dataset (`CS360-TEST-*`, Fictional Data Only, Preserved in Org)

| Object | Count | Record Names / Codes / AutoNumbers | Key Purpose |
| :--- | :---: | :--- | :--- |
| `Production__c` | 2 | `CS360-TEST Midnight Horizon` (`CS360-T01`), `CS360-TEST Neon Alley` (`CS360-T02`) | Budget roll-ups, date bounds, zero-spend baseline |
| `Location__c` | 2 | `CS360-TEST Harbor Stage 4` (`CS360-LOC-01`), `CS360-TEST Pier 19 Exterior` (`CS360-LOC-02`) | Non-permit soundstage vs. permit-required exterior |
| `Crew_Member__c` | 3 | `CS360-TEST Elena Voss` (`CS360-CRW-01`), `CS360-TEST Liam Reyes` (`CS360-CRW-02`), `CS360-TEST Priya Nair` (`CS360-CRW-03`) | User lookup, default/OT rates, active vs. excluded counts |
| `Shoot_Day__c` | 3 | `CS360-TEST Day 01 - Stage Prep`, `CS360-TEST Day 02 - Pier Overnight`, `CS360-TEST Commercial Day 01` | `Wrapped` daytime, overnight (`18:00` -> `04:00` next day), `Draft` |
| `Assignment__c` | 5 | `ASN-00001` through `ASN-00005` | Default rate + OT, agreed override + OT, overnight shift, `Cancelled`, `No-Show` |
| `Expense__c` | 5 | `EXP-00001` through `EXP-00005` | `Approved`, `Paid`, `Submitted`, `Draft`, `Rejected` + Shoot Day, Crew, Location, Approver lookups |
| `Location_Booking__c` | 2 | `BKG-00001`, `BKG-00002` | `Negotiated_Daily_Rate__c` override (`3` days) vs. `Location__r.Daily_Rate__c` fallback (`2` days) + permit ref |

### Verified Relationships (`6` Master-Detail, `8` Lookup)
- **Master-Detail (`6`):** `Shoot_Day__c.Production__c`, `Assignment__c.Shoot_Day__c`, `Assignment__c.Crew_Member__c`, `Expense__c.Production__c`, `Location_Booking__c.Production__c`, `Location_Booking__c.Location__c` — all populated and queried cleanly.
- **Lookups (`8`):** `Production__c.Producer__c` (Authenticated Project Owner), `Crew_Member__c.User__c` (Authenticated Project Owner), `Shoot_Day__c.Primary_Location__c` (`Harbor Stage 4`, `Pier 19 Exterior`), `Expense__c.Shoot_Day__c` (`Day 01`, `Day 02`), `Expense__c.Crew_Member__c` (`Elena Voss`), `Expense__c.Location__c` (`Harbor Stage 4`), `Expense__c.Approved_By__c` (Authenticated Project Owner), `Location_Booking__c.Shoot_Day__c` (`Day 01`, `Day 02`).

---

## 3. Validation Rule Test Matrix (`23/23` Rules Passed)

| # | Object | Rule Name | Scenario Tested | Expected | Actual Result | Status |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| 1 | `Production__c` | `Valid_End_Date` | `End_Date__c (2026-12-05) < Start_Date__c (2026-12-10)` | Block | Blocked: *"End Date cannot be earlier than Start Date."* | **PASS** |
| 2 | `Production__c` | `Valid_Actual_Wrap_Date` | `Actual_Wrap_Date__c (2026-12-01) < Start_Date__c (2026-12-10)` | Block | Blocked: *"Actual Wrap Date cannot be earlier than Start Date."* | **PASS** |
| 3 | `Production__c` | `Positive_Budget` | `Total_Budget__c = 0`; separate check `Contingency_Reserve__c = -100` | Block | Both blocked: *"Total Budget is required and must be greater than zero..."* | **PASS** |
| 4 | `Production__c` | `Require_Production_Core_Fields` | Blank `Status__c` / `Start_Date__c` / `End_Date__c` (post-`0AfgL00000jUqDlSAK`) | Block | Blocked (`VR_CORE_P=PASS_BLOCKED`); preserves Finance Read-Only FLS | **PASS** |
| 5 | `Location__c` | `Valid_Location_Rates_And_Cap` | `Daily_Rate__c = -50`, `Max_Capacity__c = 0` | Block | Blocked: *"Daily Rate and Parking Capacity cannot be negative..."* | **PASS** |
| 6 | `Crew_Member__c` | `Require_Crew_Email` | `Email__c = null` | Block | Blocked: *"Email is required for every Crew Member."* | **PASS** |
| 7 | `Crew_Member__c` | `Valid_Crew_Rates` | `Day_Rate__c = 0` | Block | Blocked: *"Day Rate must be greater than zero..."* | **PASS** |
| 8 | `Crew_Member__c` | `Require_Crew_Core_Fields` | Blank `Department__c` / `Primary_Role__c` / `Availability_Status__c` (post-`0AfgL00000jUqDlSAK`) | Block | Blocked (`VR_CORE_C=PASS_BLOCKED`); preserves Finance Read-Only FLS | **PASS** |
| 9 | `Shoot_Day__c` | `Valid_Day_Number` | `Day_Number__c = 0` | Block | Blocked: *"Day Number must be at least 1."* | **PASS** |
| 10 | `Shoot_Day__c` | `Valid_Shoot_Date_Range` | `2026-11-25` (before start) & `2027-02-05` (after end) | Block | Both blocked: *"Shoot Date must fall within the parent Production Start Date and End Date."* | **PASS** |
| 11 | `Shoot_Day__c` | `Valid_Shoot_DateTime_Window` | Neg: `18:00` -> `08:00` same day; Pos: overnight `Dec 20 18:00` -> `Dec 21 04:00` | Block same-day inverse / Allow overnight | Neg blocked; Overnight `CS360-TEST Day 02` succeeded | **PASS** |
| 12 | `Shoot_Day__c` | `Valid_Actual_End_Time` | `Actual_End_Time__c (07:00) <= Start_Time__c (08:00)` | Block | Blocked: *"Actual End Time must be later than Start Time."* | **PASS** |
| 13 | `Shoot_Day__c` | `Non_Negative_Daily_Budget_Cap` | `Daily_Budget_Cap__c = -10` | Block | Blocked: *"Daily Budget Cap cannot be negative."* | **PASS** |
| 14 | `Assignment__c` | `Valid_Assignment_Time_Window` | Neg: `18:00` -> `09:00` same day; Pos: overnight `ASN-00003` (`Dec 20 18:00` -> `Dec 21 04:00`) | Block same-day inverse / Allow overnight | Neg blocked; Overnight `ASN-00003` succeeded | **PASS** |
| 15 | `Assignment__c` | `Non_Negative_Pay_And_Hours` | `Agreed_Day_Rate__c = -5`, `Overtime_Hours__c = -1` | Block | Blocked: *"Agreed Day Rate and Overtime Hours cannot be negative."* | **PASS** |
| 16 | `Expense__c` | `Require_Approval_Status` | `Approval_Status__c = null` | Block | Blocked: *"Approval Status cannot be blank."* | **PASS** |
| 17 | `Expense__c` | `Positive_Expense_Amount` | `Amount__c = 0` | Block | Blocked: *"Expense Amount must be greater than zero."* | **PASS** |
| 18 | `Expense__c` | `Receipt_Required_On_Submit` | Neg: `$150 Submitted` without receipt; Pos: `$75 Submitted` without receipt & `$3,000 Submitted` with receipt | Block `>= $100` / Allow `< $100` or receipted | Neg blocked; both positive cases allowed | **PASS** |
| 19 | `Expense__c` | `Prevent_Unauthorized_Approval_Change` | Pos: Admin & Finance (`CineSlate_Approve_Expenses`) create/set `Approved`/`Paid`/`Rejected`; Neg: Non-admin Scheduler without `CineSlate_Approve_Expenses` attempts `Approved`/`Paid`/`Rejected` on insert & update | Allow Admin/Finance / Block Non-Admin | Pos passed (`AccessLevel.USER_MODE`); Neg blocked all 6 attempts (`Approved`/`Paid`/`Rejected` insert + update) with `StatusCode.FIELD_CUSTOM_VALIDATION_EXCEPTION` (`0AfgL00000jUyBJSA0`) | **PASS** |
| 20 | `Location_Booking__c` | `Valid_Booking_Dates` | `End_Date__c (Dec 18) < Start_Date__c (Dec 20)` | Block | Blocked: *"End Date cannot be earlier than Start Date."* | **PASS** |
| 21 | `Location_Booking__c` | `Permit_Required_Before_Confirm` | Neg: `Pier 19` (`Permit_Required=true`) `Confirmed` with `Application Pending`; Pos: `Hold` with `Application Pending` & `Confirmed` with `Approved` | Block unpermitted `Confirmed` / Allow `Hold` or `Approved` | Neg blocked; both positive cases allowed | **PASS** |
| 22 | `Location_Booking__c` | `Non_Negative_Booking_Pricing` | `Negotiated_Daily_Rate__c = -100` | Block | Blocked: *"Negotiated Daily Rate and Security Deposit cannot be negative."* | **PASS** |
| 23 | `Location_Booking__c` | `Require_Booking_Core_Fields` | Blank `Booking_Status__c` / `Start_Date__c` / `End_Date__c` (post-`0AfgL00000jUqDlSAK`) | Block | Blocked (`VR_CORE_B=PASS_BLOCKED`); preserves Finance Read-Only FLS | **PASS** |

---

## 4. Roll-Up Summary (`6`) and Formula (`7`) Verification

### Roll-Up Summaries (`6/6` Passed)
| Object | Field API Name | Expected Value | Actual Observed Value | Filter Verification |
| :--- | :--- | :--- | :--- | :--- |
| `Production__c` | `Total_Actual_Spend__c` | `$20,000.00` (`CS360-T01`), `$0.00` (`CS360-T02`) | `20000.00`, `0.00` | Included `Approved ($4,500)` + `Paid ($15,500)`; excluded `Submitted`, `Draft`, `Rejected` |
| `Production__c` | `Pending_Expense_Amount__c` | `$3,000.00` (`CS360-T01`), `$0.00` (`CS360-T02`) | `3000.00`, `0.00` | Included `Submitted ($3,000)` only |
| `Production__c` | `Total_Shoot_Days__c` | `2` (`CS360-T01`), `1` (`CS360-T02`) | `2`, `1` | Exact count of child `Shoot_Day__c` records |
| `Production__c` | `Completed_Shoot_Days__c` | `1` (`CS360-T01`), `0` (`CS360-T02`) | `1`, `0` | Filtered `Status__c = 'Wrapped'` |
| `Shoot_Day__c` | `Assigned_Crew_Count__c` | `2` (`Day 01`), `1` (`Day 02`), `0` (`Comm Day 01`) | `2`, `1`, `0` | Excluded `Cancelled` (`ASN-00004`) and `No-Show` (`ASN-00005`) |
| `Crew_Member__c` | `Active_Assignment_Count__c` | `2` (`Elena`), `1` (`Liam`), `0` (`Priya`) | `2`, `1`, `0` | Excluded `Cancelled` & `No-Show` on Priya Nair |

### Formula Fields (`7/7` Passed after `BlankAsBlank` Fix)
| Object | Field API Name | Observed Test Output |
| :--- | :--- | :--- |
| `Production__c` | `Remaining_Budget__c` | `CS360-T01`: `480000.00` (`500000 - 20000`); `CS360-T02`: `100000.00` |
| `Production__c` | `Budget_Utilization_Pct__c` | `CS360-T01`: `4.00` (`4.00%`); `CS360-T02`: `0.00` (`0.00%`) |
| `Assignment__c` | `Department__c` | `Camera`, `Lighting & Grip`, `Direction` derived from `Crew_Member__r.Department__c` |
| `Assignment__c` | `Shoot_Date__c` | `2026-12-15`, `2026-12-20`, `2026-12-28` derived from `Shoot_Day__r.Shoot_Date__c` |
| `Assignment__c` | `Estimated_Pay__c` | `ASN-00001`: `1600.00` (`$1200 + 2*$200`); `ASN-00002`: `925.00` (`$800 + 1*$125`); `ASN-00003`: `1200.00`; `ASN-00004`/`00005`: `950.00` |
| `Location_Booking__c` | `Booking_Days__c` | `BKG-00001` (`Dec 14-16`): `3`; `BKG-00002` (`Dec 20-21`): `2` |
| `Location_Booking__c` | `Estimated_Total_Cost__c` | `BKG-00001` (negotiated `$4,000 * 3`): `12000.00`; `BKG-00002` (catalog fallback `$2,500 * 2`): `5000.00` |

---

## 5. Milestone 1 Subtask Mapping Note & Deferred Boundaries
> **Note on Official PDF Titles:** Local `requirements/` contains `0` files, and only the reconciled requirements summary from Phase 1A was available externally; exact verbatim subtask headings from the Milestone 1 PDF cannot be verified locally, so items below map to the `6` logical Milestone 1 workstreams.

- **Workstream 1.1 – Environment & Conflict Audit:** Completed (`Location_Booking__c` resolved; API `68.0` verified; Train Booking protected).
- **Workstream 1.2 – Core Schema & UI Components:** Completed (`7` objects, `108` fields, `7` tabs, `7` page layouts, `7` compact layouts).
- **Workstream 1.3 – Relationships, Calculations & Validations:** Completed (`6` M-D, `8` Lookups, `6` Roll-Ups, `7` Formulas, `23/23` Validation Rules passed).
- **Workstream 1.4 – Security & Sharing Foundation:** Completed (`4` Permission Sets, `3` Public Groups, `5` Sharing Criteria Rules, `1` Custom Permission; all `4` personas verified in user mode — see [Milestone_1_Security_Test_Report.md](./Milestone_1_Security_Test_Report.md)).
- **Workstream 1.5 – Lightning Application & Admin Access:** Completed (`CineSlate_360` deployed; app visibility added to all 4 Permission Sets; `CineSlate_Production_Admin` assigned solely to the authenticated Project Owner).
- **Workstream 1.6 – Documentation, Audit & Handover:** Completed ([CineSlate360_Data_Dictionary.md](./CineSlate360_Data_Dictionary.md), [Milestone_1_Functional_Test_Report.md](./Milestone_1_Functional_Test_Report.md), [Milestone_1_Security_Test_Report.md](./Milestone_1_Security_Test_Report.md), [Milestone_1_Screenshot_Guide.md](./Milestone_1_Screenshot_Guide.md), [Milestone_1_Final_Handover.md](./Milestone_1_Final_Handover.md), [Milestone_1_Completion_Checklist.md](./Milestone_1_Completion_Checklist.md), [TEAM_HANDOVER.md](../TEAM_HANDOVER.md)).
- **Explicitly Deferred to Milestones 2–4 (Not Implemented Here):** Automatic `Crew_Member__c.Email_Normalized__c` Before-Save population, crew scheduling clash prevention Flow/Apex, budget enforcement automation, scheduled call-sheet reminders, Expense Approval Process & Email Templates, Apex triggers/services (`0` custom Apex classes, `0` CineSlate Flows), and LWC calendar/dashboards.
