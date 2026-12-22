# CineSlate 360 – Team Handover Guide

> **Repository:** `https://github.com/TejeshKurubara/CineSlate_360.git` | **Salesforce API Version:** `68.0` (`Winter '27`) | **Target Org Alias:** `CineSlateDev` | **Current Baseline:** `Milestone 1 Complete`

---

## 1. Project Overview & Repository Structure
**CineSlate 360** is a native Salesforce Film Production Scheduling & Crew Command Center built strictly with Salesforce Platform metadata, Flows, Apex, and Lightning Web Components.

```text
CineSlate360/
├── force-app/main/default/
│   ├── applications/         # CineSlate_360 Lightning App (Standard Navigation, 10 tabs)
│   ├── customPermissions/    # CineSlate_Approve_Expenses
│   ├── groups/               # 3 Public Groups (Finance, Scheduler, Crew)
│   ├── layouts/              # 7 Page Layouts
│   ├── objects/              # 7 Objects, 108 Custom Fields, 7 Compact Layouts, 23 Validation Rules
│   ├── permissionsets/       # 4 Persona Permission Sets
│   ├── sharingRules/         # 5 Sharing Criteria Rules (Production__c, Crew_Member__c, Location__c)
│   └── tabs/                 # 7 Custom Object Tabs
├── docs/                     # Milestone 1 Data Dictionary, Audit Reports, Screenshot Guide, Checklist
├── config/                   # Scratch org definition template
├── scripts/                  # Sample helper script stubs
├── sfdx-project.json         # SFDX project configuration (sourceApiVersion: 68.0)
├── README.md                 # Default Salesforce DX primer
└── TEAM_HANDOVER.md          # Team setup, branch workflow, governance & M2-M4 handoff guide
```

### Non-Conflicting Schema Decision (`Location_Booking__c`)
To preserve existing **Train Booking** components (`Booking__c`, `Train__c`, `Passenger__c`, `Train_Booking_Management`, `Passenger_Registration_Flow`, `Fare_Editor`), CineSlate location reservations use **`Location_Booking__c`** across all Milestone 1–4 development.

---

## 2. Project Setup & Git Clone Instructions

### Prerequisites
- **Git** (`>= 2.40`)
- **Salesforce CLI** (`sf` CLI v2+, Node LTS)
- **Visual Studio Code** + **Salesforce Extension Pack**
- *(Optional for LWC/Lint/Prettier checks in M3/M4)* **Node.js** + `npm install`

### Clone the Repository
```powershell
git clone https://github.com/TejeshKurubara/CineSlate_360.git
cd CineSlate_360
```

Checkout your active milestone branch (see Branch Workflow below):
```powershell
git fetch origin
git checkout milestone-2   # Example for Milestone 2 contributor
```

---

## 3. Git Branch Workflow

| Branch | Purpose & Ownership | Protection / Merge Rule |
| :--- | :--- | :--- |
| **`main`** | Clean, verified capstone integration branch (currently synced with verified Milestone 1). | Never commit untested metadata directly; integrate via reviewed PRs only. **Never force-push.** |
| **`milestone-1`** | Locked Milestone 1 baseline (Data Model, Relationships, Validations, Security, App, Audit Docs). | Frozen reference baseline; bugfixes only if critical to downstream milestones. |
| **`milestone-2`** | Record-Triggered Flows, Scheduled Call Sheet Reminders, Expense Approval Process & Email Templates, `Email_Normalized__c` Before-Save Flow. | Branch off `milestone-2` using `feat/m2-<short-topic>`; PR back to `milestone-2`, then integrate to `main`. |
| **`milestone-3`** | Bulkified Apex Triggers, Trigger Handlers, Service Classes & Positive/Negative Unit Tests (`>= 75%` coverage). | Branch off `milestone-3` using `feat/m3-<short-topic>`; PR back to `milestone-3` after `main` includes verified M2 dependencies. |
| **`milestone-4`** | Interactive Shoot Calendar LWC, Date Navigation, Filtering/Search, Executive/Budget/Crew Dashboards & Reports. | Branch off `milestone-4` using `feat/m4-<short-topic>`; PR back to `milestone-4`. |

### Standard Daily Git Workflow
```powershell
git checkout milestone-2
git pull origin milestone-2
git checkout -b feat/m2-expense-approval
# Make focused edits & test in Salesforce
git status
git add force-app docs
git commit -m "feat(m2): add Expense approval process and email alert"
git push -u origin feat/m2-expense-approval
```
- **Never commit** `.sf/`, `.sfdx/`, auth tokens, credentials, debug logs, CSV exports with PII, or temporary `mdapi/`/`retrieved/` folders.

---

## 4. Salesforce CLI Authentication Instructions

Each contributor authenticates locally with their own Salesforce Developer Edition session (never share tokens, session IDs, passwords, or `.sf`/`.sfdx` files):

```powershell
# Authenticate via browser OAuth (creates local auth cache outside Git tracking)
sf org login web --alias CineSlateDev --set-default

# Confirm authenticated connection (safe check — never commit org auth tokens/URLs)
sf org list
sf org display --target-org CineSlateDev
```

> **Windows PowerShell Note:** If Node 20+ hits intermittent IPv6 `fetch failed` on `sf` CLI network calls, run `$env:NODE_OPTIONS='--dns-result-order=ipv4first'` in your local PowerShell session before running `sf`.

> **Security Reminder:** Never run `sf org display --verbose` into tracked files or paste SFDX Auth URLs (`force://...`) into commits, PR descriptions, or documentation.

---

## 5. Data Dictionary & Reference Schema
All `7` Custom Objects, `108` Custom Fields, `6` Master-Detail relationships (`writeRequiresMasterRead=true`), `8` Lookups, `6` Roll-Up Summaries, `7` Formulas, `23` Validation Rules, `4` Permission Sets, `3` Public Groups, `5` Sharing Criteria Rules, and `1` Custom Permission are documented in:
- **[CineSlate360_Data_Dictionary.md](./docs/CineSlate360_Data_Dictionary.md)**

### Quick API Baseline for Downstream Developers
- `Production__c`: `Start_Date__c`, `End_Date__c` *(use `End_Date__c` for M3 date checks)*, `Actual_Wrap_Date__c`, `Total_Budget__c`, `Total_Actual_Spend__c`, `Pending_Expense_Amount__c`, `Remaining_Budget__c`, `Budget_Utilization_Pct__c`
- `Shoot_Day__c`: `Name` *(Text: Shoot Day Title)*, `Production__c` *(M-D)*, `Shoot_Date__c`, `Start_Time__c` (`DateTime`), `End_Time__c` (`DateTime`), `Status__c`, `Assigned_Crew_Count__c`, `Shoot_Notes__c`
- `Assignment__c`: `Shoot_Day__c` *(M-D)*, `Crew_Member__c` *(M-D)*, `Start_Time__c` (`DateTime`), `End_Time__c` (`DateTime`), `Status__c` (`Cancelled`, `No-Show`), `Estimated_Pay__c` (`BlankAsBlank`)
- `Crew_Member__c`: `Email__c`, `Email_Normalized__c` *(Unique CI Text(255) — populate in M2/M3 Before-Save)*, `Day_Rate__c`, `Overtime_Hourly_Rate__c`, `Active_Assignment_Count__c`
- `Location__c`: `Daily_Rate__c`, `Permit_Required__c`, `Status__c`
- `Location_Booking__c`: `Production__c` *(M-D)*, `Location__c` *(M-D)*, `Booking_Status__c`, `Start_Date__c`, `End_Date__c`, `Booking_Days__c`, `Estimated_Total_Cost__c` (`BlankAsBlank`), `Permit_Status__c`
- `Expense__c`: `Production__c` *(M-D)*, `Approval_Status__c` (`Draft`, `Submitted`, `Approved`, `Paid`, `Rejected`), `Amount__c`, `Receipt_Attached__c`, `Approved_By__c`, `Approved_Date__c`, `Rejection_Reason__c`

---

## 6. Deployment Safety Rules
1. **Validate First (`--dry-run`):** Always validate before real deployment:
   ```powershell
   sf project deploy start -o CineSlateDev --source-dir force-app/main/default --dry-run --wait 15
   ```
2. **Scoped Deployments Only:** Deploy only CineSlate components under `force-app/main/default`. Never run org-wide destructive deployments (`--purge-on-delete` or `sf project delete source`) without explicit team lead review.
3. **Zero Touch on Existing Org Assets:** Never retrieve, overwrite, or delete Train Booking objects (`Booking__c`, `Train__c`, `Passenger__c`), `Train_Booking_Management`, `Passenger_Registration_Flow`, `Fare_Editor`, `Booking Agent`, `Station Manager`, or unrelated existing records.
4. **Preserve Required-via-VR FLS Design:** Do **not** switch the `9` core operational fields (`Production__c`: `Status__c`, `Start_Date__c`, `End_Date__c`; `Crew_Member__c`: `Department__c`, `Primary_Role__c`, `Availability_Status__c`; `Location_Booking__c`: `Booking_Status__c`, `Start_Date__c`, `End_Date__c`) back to `<required>true</required>` — doing so re-breaks `CineSlate_Finance_Controller` Read-Only FLS and causes Salesforce to auto-grant profile FLS on `Standard Platform User`.
5. **Keep Demo Data Isolated:** Preserve `CS360-TEST-*` baseline records or create clearly prefixed test records with `.invalid` emails when validating Flows/Apex.

---

## 7. Milestone Ownership & Scope Boundaries

| Milestone | Scope Summary | Status | Branch |
| :--- | :--- | :--- | :--- |
| **Milestone 1** *(Owner: Tejesh Kurubara)* | 7 Objects, 108 Fields, 6 M-D, 8 Lookups, 6 Roll-Ups, 7 Formulas, 23 Validation Rules, 7 Layouts/Compact Layouts/Tabs, `CineSlate_360` App, 4 PermSets, 3 Groups, 5 Sharing Rules, `CineSlate_Approve_Expenses`, Test Reports | **Complete** *(Manual UI screenshots pending)* | `milestone-1` |
| **Milestone 2** | Record-Triggered Flows (`Email_Normalized__c`, crew clash, budget guard), Scheduled Call Sheet Reminder Flow, Expense Approval Process & Email Templates, Flow execution testing | Pending M2 Owner | `milestone-2` |
| **Milestone 3** | Bulk-safe Apex Triggers & Service Classes (`Shoot_Day__c`, `Assignment__c`, `Production__c`, `Crew_Member__c`, `Expense__c`), Positive/Negative Test Suite (`>= 75%` coverage) | Pending M3 Owner | `milestone-3` |
| **Milestone 4** | Interactive LWC Shoot Calendar, Date Navigation, Filtering/Search, Executive/Budget/Crew Dashboards & Reports Refresh | Pending M4 Owner | `milestone-4` |

---

## 8. Shared Salesforce Org Coordination (`CineSlateDev`)
1. **Sync Before Editing Shared Metadata:** If multiple developers deploy to `CineSlateDev`, run `git pull` AND inspect existing metadata via `sf project retrieve preview` before modifying shared `PermissionSets`, `Layouts`, `Production__c`, or `CineSlate_360.app-meta.xml`.
2. **Coordinate License Usage:** The org currently holds `6` free `Salesforce Platform` licenses (`0/6` in use after M1 cleanup). Any temporary test users created in M2/M3 security tests MUST use `.invalid` emails, `triggerUserEmail = false`, and be deactivated cleanly after testing.
3. **Zero Unreviewed Org Click-Edits:** Any declarative changes made in Setup UI (Flows, Approval Processes, Email Templates, Dashboards, Reports) during M2/M4 MUST be retrieved (`sf project retrieve start`), reviewed for clean diff (zero unrelated metadata), and committed to the corresponding `milestone-*` branch.

---

## 9. Milestone 2 & Milestone 3 Automation Conflict Prevention
1. **Before-Save Email Normalization (`Crew_Member__c.Email_Normalized__c`):**
   - `Email_Normalized__c` is a unique case-insensitive `Text(255)` field. Populate `LOWER(TRIM(Email__c))` in a **Before-Save Flow** (M2) or **`before insert` / `before update` Apex Trigger** (M3) so Salesforce evaluates duplicate prevention accurately.
   - Avoid having *both* an active M2 Flow and an M3 Apex Trigger execute redundant queries or contradictory updates on `Crew_Member__c` without an agreed ownership handoff.
2. **Crew Clash & Overnight Shift Validation (`Assignment__c` & `Shoot_Day__c`):**
   - Always check exact `DateTime` overlap windows (`Start_Time__c` < candidate `End_Time__c` AND `End_Time__c` > candidate `Start_Time__c`) — never assume `Start_Time__c` and `End_Time__c` fall on the same date, because overnight shoots span midnight.
   - Exclude `Cancelled` and `No-Show` records from overlap checks (`Status__c` not `Cancelled`/`No-Show`), matching `Assigned_Crew_Count__c` and `Active_Assignment_Count__c`.
   - When Milestone 3 introduces bulkified Apex overlap enforcement (`addError`), disable/consolidate any overlapping M2 Record-Triggered clash Flow so duplicate error messages or unnecessary SOQL queries are avoided.
3. **Expense Approval Process & Validation Compatibility (`Expense__c`):**
   - `Expense__c.Prevent_Unauthorized_Approval_Change` enforces:
     `(ISNEW() || ISCHANGED(Approval_Status__c)) && (ISPICKVAL(Approval_Status__c, "Approved") || ISPICKVAL(Approval_Status__c, "Paid") || ISPICKVAL(Approval_Status__c, "Rejected")) && NOT($Permission.CineSlate_Approve_Expenses) && $Profile.Name != "System Administrator"`.
   - Configure Milestone 2 Approval Processes using designated Finance/Admin approvers (`CineSlate_Approve_Expenses`), ensuring `Submitted_Date__c`, `Approved_By__c`, `Approved_Date__c`, and `Rejection_Reason__c` update cleanly without disabling the validation rule.
4. **Budget Guard Triggers / Flows:**
   - Note that `Production__c.Total_Actual_Spend__c` sums `Approved` and `Paid` expenses, while `Pending_Expense_Amount__c` sums `Submitted` expenses. Budget over-limit controls should evaluate `Total_Actual_Spend__c` (and optionally committed/pending amounts as designed in M2/M3) bulk-safely using aggregate/map queries per `Production__c`.

---

## 10. Integration Strategy (`M1 -> M2 -> M3 -> M4 -> main`)
1. **Sequential Milestone Integration:**
   - **Step 1:** `milestone-2` builds on `main` (`milestone-1` baseline), validates in `CineSlateDev`, and merges to `main` via PR.
   - **Step 2:** `milestone-3` pulls updated `main` (receiving M2 Flows/Approval metadata), implements bulkified Apex triggers/services + tests (`>= 75%` coverage), consolidates any Flow/Apex overlap cleanly, and merges to `main`.
   - **Step 3:** `milestone-4` pulls updated `main`, implements `@AuraEnabled(cacheable=true)` Apex controllers (respecting `WITH USER_MODE` / `Security.stripInaccessible` per M1 security matrix!) + LWC Calendar + Dashboards/Reports, and merges to `main`.
2. **Release Gate Before Every PR to `main`:**
   - `sf project deploy start --dry-run` passes with `0` errors.
   - All existing `23` M1 validation rules, `7` formulas, `6` roll-ups, and FLS/Sharing restrictions pass regression checks.
   - Zero Train Booking files or unrelated org components appear in `git diff`.
   - Documentation in `docs/` is updated alongside new metadata.

---

### Milestone 1 Reference Documents
- [CineSlate360_Data_Dictionary.md](./docs/CineSlate360_Data_Dictionary.md)
- [Milestone_1_Functional_Test_Report.md](./docs/Milestone_1_Functional_Test_Report.md)
- [Milestone_1_Security_Test_Report.md](./docs/Milestone_1_Security_Test_Report.md)
- [Milestone_1_Screenshot_Guide.md](./docs/Milestone_1_Screenshot_Guide.md)
- [Milestone_1_Final_Handover.md](./docs/Milestone_1_Final_Handover.md)
- [Milestone_1_Completion_Checklist.md](./docs/Milestone_1_Completion_Checklist.md)
