# CineSlate 360 – Milestone 1 Completion Checklist

> **Target Org Alias:** `CineSlateDev` | **API Version:** `68.0` | **Status:** `Audited & Technically Complete (Manual UI Screenshots Pending)`

---

## 1. Milestone 1 Traceability Matrix (`6` Workstreams)

> **Official Subtask Reference Note:** The workspace `requirements/` folder contains `0` files, and only the reconciled requirements summary from Phase 1A was provided externally without verbatim PDF subtask numbering/titles. Accordingly, the table below maps all verified deliverables to the `6` Milestone 1 logical workstreams tracked across this project rather than claiming unverified verbatim PDF headings.

| Workstream (Reconciled M1 Scope) | Deliverable Scope | Verified Evidence in `CineSlateDev` & `force-app/main/default/` | Status |
| :--- | :--- | :--- | :---: |
| **1.1 Environment & Conflict Audit** | Inspect org, resolve `Booking__c` conflict without altering Train Booking, verify API `68.0`. | Reconciled `Location_Booking__c` as non-conflicting API name; `Train__c` (`2`), `Passenger__c` (`1`), `Booking__c` (`0`), `Train_Booking_Management`, `Passenger_Registration_Flow`, `Fare_Editor` verified untouched; API `68.0` active in [sfdx-project.json](../sfdx-project.json). | **DONE** |
| **1.2 Custom Objects & Core UI Metadata** | Generate & deploy `7` objects, fields, page/compact layouts, and custom tabs. | `7` Custom Objects (`enableReports/Search/Activities/History=true`), `108` Custom Fields (`17+17+15+14+12+18+15`), `7` Page Layouts, `7` Compact Layouts, `7` Tabs synced locally and deployed (`0AfgL00000jUFSjSAO`). | **DONE** |
| **1.3 Relationships, Formulas, Roll-Ups & Validations** | Configure M-D/Lookup links, summary calculations, and data integrity rules. | `6` Master-Detail (`writeRequiresMasterRead=true`), `8` Lookups, `6/6` Roll-Ups verified, `7/7` Formulas verified (`BlankAsBlank` fix via `0AfgL00000jUM9GSAW`), `23/23` active Validation Rules verified (core-field rules via `0AfgL00000jUqDlSAK`; negative `Prevent_Unauthorized_Approval_Change` via `0AfgL00000jUyBJSA0`). | **DONE** |
| **1.4 Security, Sharing & Runtime Verification** | Implement OWD, Permission Sets, Groups, Sharing Rules, Custom Permission, profile FLS cleanup, and user-mode verification. | `4` Permission Sets, `3` Public Groups, `5` Sharing Criteria Rules across `3` XML files (`0AfgL00000jUvq9SAC`), `1` Custom Permission (`CineSlate_Approve_Expenses`), `9` auto-inserted `Standard Platform User` `FieldPermissions` purged (`0` remaining). `4/4` user-mode test methods passed (`0AfgL00000jUyBJSA0`); temp users deactivated (`IsActive = false`). | **DONE** |
| **1.5 Lightning App & Admin Enablement** | Create `CineSlate 360` Standard App, configure tabs/theme, assign Admin PermSet. | `CineSlate_360` (`Standard`, `#1B2234`, `10` tabs) & app visibility across all `4` Permission Sets deployed (`0AfgL00000jUV1HSAW`). `CineSlate_Production_Admin` assigned solely to the authenticated Project Owner. | **DONE** |
| **1.6 Documentation, Git Setup & Handover** | Produce sanitized Data Dictionary, Test Reports, Screenshot Guide, Checklist, `TEAM_HANDOVER.md`, and push branches. | All `6` `docs/*.md` files & root [TEAM_HANDOVER.md](../TEAM_HANDOVER.md) sanitized (zero org/user IDs, emails, URLs, or personal OS paths); `.gitignore` hardened; `0` CineSlate Flows & `0` Apex classes confirmed locally and in org. | **DONE** |

---

## 2. Final Audit Verification Checklist
- [x] `7` Objects, `108` Fields, `23` Validation Rules, `4` Permission Sets, `3` Public Groups, `5` Sharing Criteria Rules (`3` files), `7` Page/Compact Layouts, `7` Tabs, `1` Custom Permission, and `1` Lightning App verified identically in local source (`171` files) and `CineSlateDev`
- [x] Security fixes (`required=false` + `3` Core-Field VRs + PermSet updates + `Crew_Member__c`/`Location__c` Sharing Rules) reflected in local metadata
- [x] `Standard Platform User` `FieldPermissions` cleanup (`9 -> 0` remaining rows) verified & documented
- [x] Zero premature CineSlate Flows or Apex classes locally or in `CineSlateDev` (`0` Flows, `0` custom Apex)
- [x] Train Booking components (`Booking__c`, `Train__c`, `Passenger__c`, `Train_Booking_Management`, `Passenger_Registration_Flow`, `Fare_Editor`, `Valid_Age`, existing profiles/records) verified untouched
- [x] All `6` docs + `TEAM_HANDOVER.md` audited and sanitized of org/user IDs, emails, URLs, and personal filesystem paths
- [ ] **Manual Task Remaining:** Capture Salesforce UI screenshots following [Milestone_1_Screenshot_Guide.md](./Milestone_1_Screenshot_Guide.md)
