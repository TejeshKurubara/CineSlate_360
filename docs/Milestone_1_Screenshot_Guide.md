# CineSlate 360 – Milestone 1 Screenshot Checklist & Guide

> **Org Alias:** `CineSlateDev` | **Screenshot Capture Status:** **PENDING MANUAL USER CAPTURE** *(Zero fabricated screenshots)* | **Verified Deployments:** `0AfgL00000jUFSjSAO` (`168/168`), `0AfgL00000jUM9GSAW` (`2/2`), `0AfgL00000jUV1HSAW` (`5/5`), `0AfgL00000jUqDlSAK` (`16/16`), `0AfgL00000jUvq9SAC` (`4/4`)

Follow these exact navigation steps in `CineSlateDev` (`sf org open -o CineSlateDev`). Mark each checkbox `[x]` once captured.

---

## 1. CineSlate 360 Lightning Application (`[ ] Pending`)
1. Open the **App Launcher** (9-dot grid, top-left of Lightning Experience).
2. Enter `CineSlate 360` and select **CineSlate 360** (`CineSlate_360`).
3. **Verify & Capture:** `#1B2234` cinematic header branding and all 10 tabs in order: `Home`, `Productions`, `Shoot Days`, `Crew Members`, `Assignments`, `Locations`, `Location Bookings`, `Expenses`, `Reports`, `Dashboards`.
4. *(Optional App Setup Proof)* Navigate to **Gear Icon -> Setup -> Quick Find -> `App Manager`** and capture `CineSlate 360` (`Lightning`, `Standard Navigation`).

---

## 2. Object Manager (`[ ] Pending`)
1. Click the **Gear Icon (top-right) -> Setup**.
2. Click the **Object Manager** tab (top navigation bar in Setup).
3. In **Quick Find**, enter `CineSlate` or search objects one by one; capture the Object Manager list view showing our custom objects alongside their API names (`__c`).

---

## 3. All Seven Custom Objects (`[ ] Pending`)
In **Setup -> Object Manager**, open each object's **Details** tab and capture:
1. **`Production`** (`Production__c`) — confirm `Allow Reports`, `Allow Search`, `Track Activities`, `Track Field History`.
2. **`Location`** (`Location__c`) — confirm flags & API name.
3. **`Crew Member`** (`Crew_Member__c`) — confirm flags & API name.
4. **`Shoot Day`** (`Shoot_Day__c`) — confirm `Shoot Day Title` Text Name & flags.
5. **`Assignment`** (`Assignment__c`) — confirm `ASN-{00000}` AutoNumber & flags.
6. **`Expense`** (`Expense__c`) — confirm `EXP-{00000}` AutoNumber & flags.
7. **`Location Booking`** (`Location_Booking__c`) — confirm `BKG-{00000}` AutoNumber & flags.

---

## 4. Fields and Relationships (`[ ] Pending`)
In **Setup -> Object Manager -> `<Object>` -> Fields & Relationships**, capture the full custom field list and relationship targets for all 7 objects (`108` custom fields total):
1. `Production__c` (`17` custom fields — verify `4` Roll-Ups, `2` Formulas, `1` Lookup to `User`).
2. `Location__c` (`17` custom fields).
3. `Crew_Member__c` (`15` custom fields — verify `1` Lookup to `User`, `1` Roll-Up, unique CI `Email_Normalized__c`).
4. `Shoot_Day__c` (`14` custom fields — verify Master-Detail `Production__c`, Lookup `Primary_Location__c`, `1` Roll-Up).
5. `Assignment__c` (`12` custom fields — verify dual Master-Detail `Shoot_Day__c` + `Crew_Member__c`, `3` Formulas).
6. `Expense__c` (`18` custom fields — verify Master-Detail `Production__c`, `4` Lookups).
7. `Location_Booking__c` (`15` custom fields — verify dual Master-Detail `Production__c` + `Location__c`, `1` Lookup, `2` Formulas).

---

## 5. Schema Builder ER Diagram (`[ ] Pending`)
1. Go to **Setup -> Quick Find -> `Schema Builder`**.
2. Click **Clear All** on the left **Objects** tab.
3. Select **only** the `7` CineSlate objects (`Production`, `Location`, `Crew Member`, `Shoot Day`, `Assignment`, `Expense`, `Location Booking`).
4. Click **View Options** (top-right toolbar), enable **Display Element Names** and **Relationships**, click **Auto-Layout**, arrange cards cleanly (`Production` top-center; `Shoot Day`, `Expense`, `Location Booking` middle row; `Location` and `Crew Member` flanks; `Assignment` bridging `Shoot Day` and `Crew Member`), and capture the full ERD showing all `6` red Master-Detail connectors and Lookups.

---

## 6. Validation Rules (`[ ] Pending`)
In **Setup -> Object Manager -> `<Object>` -> Validation Rules**, capture all **`23` active rules**:
- `Production__c` (`4`): `Valid_End_Date`, `Valid_Actual_Wrap_Date`, `Positive_Budget`, `Require_Production_Core_Fields`
- `Location__c` (`1`): `Valid_Location_Rates_And_Cap`
- `Crew_Member__c` (`3`): `Require_Crew_Email`, `Valid_Crew_Rates`, `Require_Crew_Core_Fields`
- `Shoot_Day__c` (`5`): `Valid_Day_Number`, `Valid_Shoot_Date_Range`, `Valid_Shoot_DateTime_Window`, `Valid_Actual_End_Time`, `Non_Negative_Daily_Budget_Cap`
- `Assignment__c` (`2`): `Valid_Assignment_Time_Window`, `Non_Negative_Pay_And_Hours`
- `Expense__c` (`4`): `Require_Approval_Status`, `Positive_Expense_Amount`, `Receipt_Required_On_Submit`, `Prevent_Unauthorized_Approval_Change`
- `Location_Booking__c` (`4`): `Valid_Booking_Dates`, `Permit_Required_Before_Confirm`, `Non_Negative_Booking_Pricing`, `Require_Booking_Core_Fields`

---

## 7. Permission Sets (`[ ] Pending`)
1. Navigate to **Setup -> Quick Find -> `Permission Sets`**.
2. Capture the list view showing all 4 `CineSlate_*` Permission Sets:
   - `CineSlate_Production_Admin`
   - `CineSlate_Finance_Controller`
   - `CineSlate_Scheduler_Coordinator`
   - `CineSlate_Crew_Read_Only`
3. Open **`CineSlate_Production_Admin` -> Manage Assignments** and capture that only the authenticated Project Owner is assigned.
4. *(Optional)* Navigate to **Setup -> Quick Find -> `Custom Permissions`** and capture `CineSlate_Approve_Expenses`.

---

## 8. Sharing Settings (`[ ] Pending`)
1. Navigate to **Setup -> Quick Find -> `Sharing Settings`**.
2. Capture **Organization-Wide Defaults** showing `Production` (`Private`), `Location` (`Public Read Only`), `Crew Member` (`Public Read Only`), `Controlled by Parent` (`Shoot Day`, `Assignment`, `Expense`, `Location Booking`), alongside unchanged `Booking`, `Passenger`, and `Train`.
3. Scroll down on the same page and capture all **`5` CineSlate Sharing Criteria Rules**:
   - **Production Sharing Rules (`3`):** `Share_Productions_With_Finance`, `Share_Productions_With_Schedulers`, `Share_Productions_With_Crew`
   - **Crew Member Sharing Rules (`1`):** `Share_Crew_With_Finance`
   - **Location Sharing Rules (`1`):** `Share_Locations_With_Schedulers`

---

## 9. Public Groups (`[ ] Pending`)
1. Navigate to **Setup -> Quick Find -> `Public Groups`**.
2. Capture all `3` CineSlate Public Groups (`CineSlate_Finance_Team`, `CineSlate_Scheduler_Team`, `CineSlate_Crew_Viewers`).
3. Click any group to verify it holds `0` temporary test users post-cleanup.

---

## 10. Synthetic Demo Records (`[ ] Pending`)
Open **App Launcher -> CineSlate 360** and capture:
1. **Productions -> `CS360-TEST Midnight Horizon`:**
   - **Highlights Panel + Details:** `Total_Budget__c` (`$500,000.00`), `Total_Actual_Spend__c` (`$20,000.00`), `Pending_Expense_Amount__c` (`$3,000.00`), `Remaining_Budget__c` (`$480,000.00`), `Budget_Utilization_Pct__c` (`4.00%`), `Total_Shoot_Days__c` (`2`), `Completed_Shoot_Days__c` (`1`).
   - **Related Tab:** `Shoot Days` (`2`), `Location Bookings` (`2`), `Expenses` (`5`).
2. **Shoot Days -> `CS360-TEST Day 02 - Pier Overnight`:** Verify overnight `Start_Time__c` -> `End_Time__c` (`Dec 20 18:00` -> `Dec 21 04:00`) and `Assigned_Crew_Count__c` (`1`).
3. **Assignments -> `ASN-00001` (`$1,600.00`)** and **Location Bookings -> `BKG-00002` (`$5,000.00`)** showing accurate `BlankAsBlank` cross-object formula evaluation.

---

## 11. Train Booking Protection Evidence (`[ ] Pending`)
1. **Setup -> Object Manager:** Search `Booking` and capture `Booking__c` (`PNR`, `Train__c`, `Passenger__c`) untouched right alongside `Location_Booking__c`.
2. **Setup -> Quick Find -> `App Manager`:** Capture `Train Booking Management` untouched alongside `CineSlate 360`.
3. **Setup -> Quick Find -> `Flows`:** Capture `Passenger Registration Flow` (`Active`) with `0` premature CineSlate Flows.
4. *(Optional)* Capture existing record counts (`Train__c = 2`, `Passenger__c = 1`, `Booking__c = 0`) and `Fare_Editor` permission set untouched.
