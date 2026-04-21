# Functional Specification: Re-assignment Change History

| Field          | Value                                                                                 |
|----------------|---------------------------------------------------------------------------------------|
| **Program**    | ZLOG_CHNGE_TRUCK_VEND                                                                 |
| **Module**     | Logistics / Transportation Management                                                 |
| **Version**    | 1.1                                                                                   |
| **Date**       | 21-Apr-2026                                                                           |
| **Status**     | Draft — Revised per Critical Review (21-Apr-2026)                                     |
| **Reference**  | DOI: Re-assignment Change History — New Requirement                                   |
| **Related FS** | FS_Multiple_Vendor_Reassignment_Validation v1.1, FS_Same_Rate_Vendor_Change v1.2     |

---

> **CHANGE HISTORY**
>
> | Version | Date        | Author | Summary of Changes |
> |---------|-------------|--------|--------------------|
> | 1.0     | 20-Apr-2026 | —      | Initial draft      |
> | 1.1     | 21-Apr-2026 | —      | Revised per Critical Review: documented DOI vs. FS scope decision (GAP-1.1); added range input rejection requirement (FR-H06a); expanded error handling table with three additional scenarios (GAP-2.3); marked OI-1 and OI-3 as blocking in Open Items (GAP-3.1); expanded Acceptance Criteria with regression, authorization, negative test, and performance criteria (GAP-3.2, GAP-6.1, GAP-6.2, GAP-7.1); added Section 12 Negative Test Scenarios |

---

> **⚠️ CRITICAL NOTE — DOI vs. FS SCOPE DECISION (GAP-1.1)**
>
> The DOI states: *"New requirement is under Enhanced radio button (p_rb2) where user will be able to check shipment change history. New radio button as - 'Shipment Change history' to be added inside (p_rb2 radio button logic)."*
>
> This FS interprets the DOI intent as a **standalone new radio button `p_rb4`** at the same level as the existing three radio buttons, rather than a sub-mode or nested option inside an existing path. This decision is based on the functional requirement for an **independent, ad-hoc read-only lookup** divorced from any active editing workflow.
>
> **This interpretation MUST be confirmed with the Product Owner before development begins.** If the Product Owner confirms the feature must be nested inside the Enhanced (`p_rb1`) or Standard (`p_rb2`) path instead, this FS and the Technical Specification must be revised accordingly. The Open Items section (Section 10, OI-0) captures this decision point.

---

## 1. Purpose

This document describes the functional requirements for the **Re-assignment Change History** enhancement to the custom program `ZLOG_CHNGE_TRUCK_VEND`.

The objective is twofold:

1. **Shipment Change History View** — Provide logistics planners and supervisors with the ability to view a complete audit history of **Delivery**, **Vehicle**, and **Vendor** changes made against an input Shipment number, along with the date and time each change was recorded. The history is retrieved from the custom change-log table `ZSCM_REASSIGN_CHANGE_LOGS` and presented as a read-only ALV report.

2. **Rate Check Logic Modularisation** — Confirm that the rate-validation logic for the Enhanced path (`p_rb1`) of the program has been restructured into discrete, named functional modules, as aligned with the Multiple Vendor Re-Assignment Validation specification. No new business rules are introduced under this item.

---

## 2. Background and Context

### 2.1 Custom Program: ZLOG_CHNGE_TRUCK_VEND

`ZLOG_CHNGE_TRUCK_VEND` is the custom Truck Vendor Change report used by the Logistics team to manage reassignment of delivery, vehicle, and vendor against SAP shipments. It currently supports three execution modes selected via a radio button group on the selection screen:

| Radio Button | Label                | Description                                                                  |
|--------------|----------------------|------------------------------------------------------------------------------|
| `p_rb1`      | Enhanced             | Shipment-level vendor / truck reassignment with rate validation (Screen 9000) |
| `p_rb2`      | Standard             | Delivery-level reassignment via Screen 9005                                  |
| `p_rb3`      | Bulk Upload          | Mass reassignment via Excel file upload                                       |

### 2.2 Change-Log Table: ZSCM_REASSIGN_CHANGE_LOGS

`ZSCM_REASSIGN_CHANGE_LOGS` is a custom SAP table that records all re-assignment change events processed through the program. Each record captures a single change event with the following attributes:

| Logical Name  | Description                                                          |
|---------------|----------------------------------------------------------------------|
| Shipment No.  | SAP shipment number against which the change was made                |
| Change Type   | Category of the change — Delivery, Vehicle, or Vendor                |
| Old Value     | The value that existed before the change was applied                 |
| New Value     | The replacement value applied by the change                          |
| Changed By    | SAP User ID of the person who performed the change                   |
| Change Date   | Calendar date on which the change was recorded                       |
| Change Time   | Time at which the change was recorded                                |

> **Note:** The exact physical field names and data types in `ZSCM_REASSIGN_CHANGE_LOGS` must be confirmed from the table definition in the target SAP system (Transaction SE11) before implementation begins. This is a **blocking prerequisite** (see OI-1 in Section 10). This document uses logical names; the Technical Specification maps them to physical column names once confirmed.

### 2.3 Gap — No Audit Trail Visibility Within the Program

Currently, logistics planners or supervisors who need to audit changes made to a shipment — such as vendor, vehicle, or delivery reassignments — have no quick way to do so directly from within `ZLOG_CHNGE_TRUCK_VEND`. They must navigate to separate custom reports or use SE16 / SE16N to query the change-log table manually. This creates an operational inefficiency and increases the risk of oversight.

The new **Shipment Change History** mode addresses this gap by surfacing the change log directly within the existing program's selection screen, without requiring users to leave the program or have additional table-display authorisations.

### 2.4 Rate Check Modularisation — Prior Context

As part of the Multiple Vendor Re-Assignment Validation feature (refer to FS_Multiple_Vendor_Reassignment_Validation v1.1), the rate-validation logic within the Enhanced path (`p_rb1`) was restructured from a single large inline block into a set of discrete, named functional modules within the program's class structure. This restructuring (referred to as CH-04 in that specification) has been implemented in the codebase. This FS confirms that the modular structure remains the authoritative design and no further restructuring is required as part of this feature.

> **Prerequisite Verification:** Before development begins, the developer must confirm via code inspection (transaction SE24 or SE38) that the nine rate-check methods (`get_reason_code`, `handle_same_rate_logic`, `perform_rate_validation`, `calculate_freight_rate`, `determine_interchange_vendor`, `handle_rate_error`, `update_shipment_header`, `apply_special_procedure`, `update_ship_flag_log`) are present and intact in class `lcl_change_truck_vend`. If any method is absent, the rate-check modularisation work is incomplete and must be finished before this feature is delivered.

---

## 3. Scope

### 3.1 In Scope

- Addition of a new radio button **`p_rb4`** labelled **"Shipment Change History"** to the existing radio button group on the selection screen, positioned **after** the Standard (`p_rb2`) option and **before** the Bulk Upload (`p_rb3`) option.

  > **DOI Scope Confirmation Required:** See the critical note at the top of this document. The positioning as a standalone `p_rb4` must be confirmed with the Product Owner (OI-0).

- When `p_rb4` is selected:
  - The existing **Shipment Number** input field (`s_tknum`) remains visible and active as the primary input.
  - The Bulk Upload file path input is hidden (consistent with all non-Bulk paths).
  - Only a **single shipment number** is supported. If the user enters a range or multiple values in `s_tknum`, execution is blocked with an error message before any data retrieval (see FR-H06a).
  - Upon execution, the program validates that the shipment number exists in VTTK (see FR-H06b), then reads all change records from `ZSCM_REASSIGN_CHANGE_LOGS` for the entered Shipment Number.
  - The results are displayed as a read-only ALV Grid report showing: Shipment No., Change Date, Change Time, Change Type, Old Value, New Value, and Changed By.
  - Records are sorted by Change Date (most recent first), then Change Time (most recent first).
  - If no records exist for the input shipment, an informational message is displayed and no report screen is opened.
- Confirmation that the rate check modularisation for the Enhanced path is complete and intact.

### 3.2 Out of Scope

- Modification to the existing `p_rb1` (Enhanced), `p_rb2` (Standard), or `p_rb3` (Bulk Upload) execution paths.
- Writing new records to `ZSCM_REASSIGN_CHANGE_LOGS`; the logging of changes is handled separately and is not part of this feature.
- Date-range filtering or change-type filtering on the history report (may be considered in a future version).
- Excel export via a dedicated button (the standard ALV toolbar already provides this capability).
- Changes to VT02N or any other transaction.

---

## 4. Functional Requirements

### FR-H01 — New Radio Button: Shipment Change History

A fourth radio button labelled **"Shipment Change History"** shall be added to the radio button group on the selection screen.

- It shall be positioned after the Standard (`p_rb2`) option and before the Bulk Upload (`p_rb3`) option.
- It shall not be the default selection; the default remains the Enhanced (`p_rb1`) option.
- The radio button shall be part of the same exclusive group as the existing three radio buttons, ensuring only one mode is active at a time.

### FR-H02 — Selection Screen Behaviour When Shipment Change History Is Selected

When the Shipment Change History radio button is selected:

- The **Shipment Number** input field shall remain visible and active. The user is required to enter a valid shipment number before execution.
- The **Bulk Upload file path** input shall remain hidden and inactive, consistent with all non-Bulk paths.
- No subscreen or additional input panel (as used by the Standard path) is required for this mode.
- The existing authority check (see FR-H05) applies at the point of execution.

### FR-H03 — Data Retrieval from ZSCM_REASSIGN_CHANGE_LOGS

Upon execution when Shipment Change History is selected:

1. The program shall retrieve all records from `ZSCM_REASSIGN_CHANGE_LOGS` where the Shipment Number matches the value entered by the user.
2. The following data elements shall be retrieved for display:
   - Shipment Number
   - Change Type (Delivery / Vehicle / Vendor)
   - Old Value (the value before the change)
   - New Value (the value after the change)
   - Changed By (the SAP User ID of the person who made the change)
   - Change Date (the date of the change)
   - Change Time (the time of the change)
3. The data shall be sorted by Change Date descending, then Change Time descending — most recent changes appear at the top of the report.
4. If no records are found for the entered Shipment Number, an informational message shall be displayed to the user and the report screen shall not be opened.

### FR-H04 — ALV Report Display

The retrieved change records shall be displayed in a **read-only ALV Grid** report with the following columns, in the sequence listed:

| Column | Header       | Source                        |
|--------|--------------|-------------------------------|
| 1      | Shipment No. | ZSCM_REASSIGN_CHANGE_LOGS     |
| 2      | Change Date  | ZSCM_REASSIGN_CHANGE_LOGS     |
| 3      | Change Time  | ZSCM_REASSIGN_CHANGE_LOGS     |
| 4      | Change Type  | ZSCM_REASSIGN_CHANGE_LOGS     |
| 5      | Old Value    | ZSCM_REASSIGN_CHANGE_LOGS     |
| 6      | New Value    | ZSCM_REASSIGN_CHANGE_LOGS     |
| 7      | Changed By   | ZSCM_REASSIGN_CHANGE_LOGS     |

- The report shall be **read-only**; no inline editing of any field is permitted.
- The standard ALV toolbar shall be active, providing the user with sort, filter, layout management, and Excel export capabilities out of the box.
- No custom toolbar buttons are required for this report.

### FR-H05 — Authority Check

The existing authority check using object `ZLOG_AVAPS` (action field value `'01'`) that is applied at the point of selection-screen execution already covers all radio button paths, including the new Shipment Change History mode. No additional authority object or action value is required.

### FR-H06 — Shipment Number Validation

When the Shipment Change History mode is selected:

**FR-H06 (Mandatory Field):** The Shipment Number input is mandatory. The existing `OBLIGATORY` attribute on the Shipment Number select-option enforces this automatically. If the user attempts to execute without entering a shipment number, the standard SAP mandatory field error will be raised.

**FR-H06a (Range Input Rejection):** Only a single exact-match shipment number is supported. If the user enters a range (e.g., `0000001 to 0000005`), or more than one value in the select-option, execution shall be blocked and an error message shall be displayed: `"Only a single Shipment Number is supported for Change History. Please enter one exact value."` The program shall not proceed to data retrieval.

**FR-H06b (Shipment Existence Check):** Before querying `ZSCM_REASSIGN_CHANGE_LOGS`, the program shall verify that the entered shipment number exists in the SAP standard table `VTTK`. If it does not exist, an error message shall be displayed: `"Shipment [number] does not exist in the system."` This distinguishes "shipment not found" from "shipment exists but has no logged changes," preventing user confusion.

### FR-RC01 — Rate Check Modularisation (Confirmation)

The rate-validation logic within the Enhanced path (`p_rb1`) has been modularised into discrete functional modules as defined in the Multiple Vendor Re-Assignment Validation specification (CH-04). This includes modules for: same-rate vendor logic, rate validation execution guard, freight rate calculation, interchange vendor determination, rate error handling, shipment header update, special procedure assignment, and flag log update. This FS confirms that the modular design is the current implementation and remains unchanged by this feature. No further restructuring of rate check logic is in scope for this delivery.

---

## 5. Process Flow

```
User selects "Shipment Change History" on the selection screen
         │
         ▼
User enters Shipment Number in the Shipment Number field
         │
         ▼
User clicks Execute (F8)
         │
         ▼
AT SELECTION-SCREEN
  └── Authority check (ZLOG_AVAPS, action '01') — existing check, no change
         │
         ▼
START-OF-SELECTION
  └── Shipment Change History mode is active
            │
            ▼
      Validate: Is s_tknum a single exact value? (FR-H06a)
            │
            ├── [Range or multi-value entered]
            │         │
            │         ▼
            │   Error: "Only a single Shipment Number is supported."
            │   Execution stops. Return to selection screen.
            │
            └── [Single value confirmed]
                      │
                      ▼
               Validate: Does shipment exist in VTTK? (FR-H06b)
                      │
                      ├── [Shipment not in VTTK]
                      │         │
                      │         ▼
                      │   Error: "Shipment [number] does not exist."
                      │   Execution stops. Return to selection screen.
                      │
                      └── [Shipment exists]
                                │
                                ▼
                         Read all records from ZSCM_REASSIGN_CHANGE_LOGS
                         for the entered Shipment Number
                                │
                                ├── [No records found]
                                │         │
                                │         ▼
                                │   Display informational message:
                                │   "No change history found for Shipment <number>."
                                │   Return to selection screen.
                                │
                                └── [Records found]
                                          │
                                          ▼
                                   Sort records: Change Date descending,
                                                 Change Time descending
                                          │
                                          ▼
                                   Display read-only ALV Grid report
                                   Columns: Shipment No. | Change Date | Change Time
                                            | Change Type | Old Value | New Value | Changed By
```

---

## 6. User Interface Changes

### 6.1 Selection Screen — Radio Button Group

**Current state (before enhancement):**

```
┌─ Mode ───────────────────────────────────────────────────────────────┐
│ (◉) Enhanced                                                         │
│ ( ) Standard                                                         │
│ ( ) Bulk Upload                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

**After enhancement:**

```
┌─ Mode ───────────────────────────────────────────────────────────────┐
│ (◉) Enhanced                                                         │
│ ( ) Standard                                                         │
│ ( ) Shipment Change History          ◄── NEW                        │
│ ( ) Bulk Upload                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

The Shipment Number input block remains visible for the Shipment Change History mode, exactly as it does for the Enhanced and Standard modes.

### 6.2 ALV Report Screen — Shipment Change History

When records are found, a new read-only report screen is displayed showing the change history in a grid format. The report:

- Presents one row per change event recorded in the log table.
- Is sorted with the most recent change at the top.
- Provides the standard ALV toolbar for filtering, sorting, column layout management, and export.
- Does not allow any data editing (cells are not clickable for input; no insert/delete row buttons).
- Can be navigated back to the selection screen using the Back / Exit / Cancel buttons on the GUI status bar.

---

## 7. Data and Source Information

### 7.1 Source Table: ZSCM_REASSIGN_CHANGE_LOGS

This custom table is the sole data source for the Shipment Change History report. It is populated by the re-assignment save logic (outside the scope of this feature). The table is read in a read-only, non-destructive manner.

| Logical Name  | Type   | Description                                                               |
|---------------|--------|---------------------------------------------------------------------------|
| Shipment No.  | TKNUM  | SAP shipment number (links to VTTK-TKNUM)                                 |
| Change Date   | Date   | Calendar date on which the change event was recorded                      |
| Change Time   | Time   | Time at which the change event was recorded                               |
| Change Type   | Text   | Category of the change — Delivery, Vehicle, or Vendor                    |
| Old Value     | Text   | The value that was in place before the change was applied                 |
| New Value     | Text   | The replacement value applied by the change                               |
| Changed By    | UNAME  | SAP User ID of the person who performed the change                        |

> The physical field names must be confirmed from the table definition (SE11) before implementation. This is a **blocking prerequisite** (OI-1). The Technical Specification maps the logical names above to confirmed physical column names.

### 7.2 Pre-Condition: Table Must Be Actively Populated

This feature reads change log data written by the re-assignment save logic (p_rb1, p_rb2, p_rb3 paths). If those paths are not currently writing records to `ZSCM_REASSIGN_CHANGE_LOGS`, the new Shipment Change History report will always show empty results — even for shipments where changes were performed — with no error indication to the user.

**Verification required before UAT:**
- Execute a shipment reassignment via the Enhanced path (p_rb1).
- Query `ZSCM_REASSIGN_CHANGE_LOGS` directly (SE16N) for that shipment number.
- Confirm at least one record exists with correct timestamp, change type, and user ID.
- If no record exists, the logging mechanism is not operational and this feature must be deferred until it is fixed.

---

## 8. Error and Message Handling

| Situation                                     | Message Type      | Message Text                                                        |
|-----------------------------------------------|-------------------|---------------------------------------------------------------------|
| No change records found for the input shipment | Informational (I) | No change history found for Shipment &1.                           |
| Authority check fails                          | Error (E)         | Existing message via text-010 — no change required                  |
| Shipment Number not entered                    | Error (E)         | Standard SAP OBLIGATORY field enforcement                           |
| Range or multi-value entered in s_tknum (FR-H06a) | Error (E)      | Only a single Shipment Number is supported for Change History. Please enter one exact value. |
| Shipment number not found in VTTK (FR-H06b)   | Error (E)         | Shipment &1 does not exist in the system.                           |
| Result set exceeds 50,000 records              | Warning (W)       | Large dataset: &1 records found for Shipment &2. Display may be slow — proceed with caution. |

> **Note on message class and numbers:** The message texts above are functional definitions. The actual SAP message class and message number to be used for each new message must be confirmed during development. If a suitable message class (e.g., `ZLOG`) already exists, new message numbers should be created there. If the class does not exist, it must be created as part of the transport for this feature.

---

## 9. Assumptions

1. The table `ZSCM_REASSIGN_CHANGE_LOGS` already exists in the target SAP system and is actively populated by the re-assignment save logic. **Verification of this assumption is required before UAT** (see Section 7.2).
2. No date-range or change-type filter is required for the first version. All records for the input shipment number are displayed.
3. The existing Shipment Number select-option (`s_tknum`) on the selection screen is reused as the input for this mode — no additional input fields need to be added.
4. Single shipment number input is required for the first version. Multi-value or range selection on `s_tknum` is explicitly rejected (FR-H06a).
5. The new report screen follows the same ALV container / grid pattern as the existing Standard path (Screen 9005), using a dedicated screen with a custom container control.
6. The rate check modularisation (CH-04) is already implemented in the codebase and is not affected by the Shipment Change History addition.
7. The standard ALV toolbar provides copy-to-clipboard and Excel export functionality; no custom export button is needed.
8. Performance: The report is expected to display up to 10,000 records for typical production usage. Record counts above 50,000 will trigger a warning (see Section 8). If the table grows significantly over time, a database index on the shipment number column (see TS Section 5) will ensure SELECT performance remains acceptable.

---

## 10. Open Items

> **⚠️ Items marked 🔴 BLOCKING must be resolved before development starts. Items marked 🟠 HIGH must be resolved before code review. Items marked 🟡 MEDIUM should be resolved before UAT.**

| # | Item                                                                                          | Owner      | Status | Priority |
|---|-----------------------------------------------------------------------------------------------|------------|--------|----------|
| 0 | **DOI Scope Confirmation:** Confirm with Product Owner that the feature is a standalone `p_rb4` (as specified in this FS) and not a sub-mode nested inside the Enhanced (`p_rb1`) or Standard (`p_rb2`) path. Update DOI or FS to document the agreed scope before development. | Product Owner | Open | 🔴 BLOCKING |
| 1 | **Table Field Names:** Confirm the exact physical field names and data types of all relevant columns in `ZSCM_REASSIGN_CHANGE_LOGS` via SE11 in the target system. The SELECT statement and type definition in the TS depend entirely on this. | Developer  | Open   | 🔴 BLOCKING |
| 2 | Confirm the screen number to be used for the new ALV display (suggested: 9010). Verify the number is not already used within `ZLOG_CHNGE_TRUCK_VEND`. | Developer  | Open   | 🟠 HIGH |
| 3 | **Change Type Format:** Confirm whether the Change Type is stored as a single-character code (e.g., 'D' / 'V' / 'C') or as a descriptive text string. If coded, provide the mapping table (code → display label) so the ALV report shows meaningful text to end users. | Business   | Open   | 🔴 BLOCKING |
| 4 | Confirm whether multi-shipment or range-based selection on the Shipment Number field is a requirement for a future version of this feature. Document the decision — if it is a future requirement, note it in the backlog. | Business   | Open   | 🟡 MEDIUM |
| 5 | **Table Population Verification:** Execute a test in the development system to confirm `ZSCM_REASSIGN_CHANGE_LOGS` is actively populated when a save is performed via p_rb1 or p_rb2. Document the result (records found / not found) before beginning development of the read path. | Developer  | Open   | 🔴 BLOCKING |
| 6 | **Rate Check Verification:** Confirm via code inspection (SE38 / SE24) that all nine rate-check methods are present in `lcl_change_truck_vend`. Document the finding (all present / missing: [list]). | Developer  | Open   | 🔴 BLOCKING |

---

## 11. Acceptance Criteria

> **How to read this table:** Each criterion must be independently verifiable. Steps marked "Positive" test that the feature works correctly. Steps marked "Negative" test that the feature rejects or handles invalid input correctly. Steps marked "Regression" verify that existing functionality is unaffected.

| # | Type | Criterion | Verification Steps |
|---|------|-----------|-------------------|
| 1 | Positive | A new radio button labelled **"Shipment Change History"** appears on the selection screen of `ZLOG_CHNGE_TRUCK_VEND`, positioned after the Standard option and before the Bulk Upload option. | Open the program; verify the button is visible in the correct position; verify only one radio button can be selected at a time. |
| 2 | Positive | Selecting the new radio button, entering a valid single shipment number that has change records, and executing the report displays a read-only ALV report showing all change records from `ZSCM_REASSIGN_CHANGE_LOGS` for that shipment. | Enter a shipment number known to have change log records; execute; verify ALV opens on a new screen with records displayed. |
| 3 | Positive | The ALV report contains the following columns in order: Shipment No., Change Date, Change Time, Change Type, Old Value, New Value, Changed By. | Count and verify all 7 column headers in the displayed ALV grid. |
| 4 | Positive | Records in the ALV report are sorted by Change Date descending and then Change Time descending (most recent change appears at the top). | Use a shipment with at least 3 change records on different dates/times; verify the top row has the most recent date and time. |
| 5 | Negative | If no change records exist for the entered shipment number (but the shipment exists in VTTK), an informational message is displayed and no ALV report screen is opened. | Enter a valid shipment number with no records in `ZSCM_REASSIGN_CHANGE_LOGS`; execute; verify message appears and no new screen opens. |
| 6 | Negative | If the user enters a range of shipment numbers (e.g., `0000001 to 0000005`) or multiple values, execution is blocked with an error message before any data retrieval. | Open s_tknum in range mode; enter a from/to range; click Execute; verify error message appears and no data is retrieved. |
| 7 | Negative | If the user enters a shipment number that does not exist in VTTK, a specific error message is displayed distinguishing this from "no change history found." | Enter a shipment number that does not exist in the system; execute; verify error message references the shipment number and states it does not exist. |
| 8 | Regression | The existing **Enhanced** (`p_rb1`) path is not affected by this change: select p_rb1, enter a valid shipment, execute, perform a vendor change, and save; verify Screen 9000 displays correctly, rate check fires, and SAVE completes without errors. | Execute full p_rb1 workflow on a test shipment; compare output with pre-change baseline. |
| 9 | Regression | The existing **Standard** (`p_rb2`) path is not affected: select p_rb2, enter a valid shipment, execute; verify Screen 9005 displays correctly with the same delivery list output as before. | Execute p_rb2 on a test shipment; compare ALV grid data with pre-change baseline. |
| 10 | Regression | The existing **Bulk Upload** (`p_rb3`) path is not affected: select p_rb3, provide a valid Excel file path, execute; verify the upload processes with the same success/error messages as before. | Execute p_rb3 with a test file; verify result messages match pre-change expected output. |
| 11 | Authorization (Negative) | A user without the `ZLOG_AVAPS` / `'01'` authority object cannot execute any path, including the new Shipment Change History mode. | Log in as a user profile excluded from `ZLOG_AVAPS`; select p_rb4; enter shipment; click Execute; verify authority error message is displayed and execution stops before data is shown. |
| 12 | Authorization (Positive) | A user with the `ZLOG_AVAPS` / `'01'` authority object can successfully execute the Shipment Change History path and view the report. | Log in as an authorized user; execute p_rb4 with a valid shipment; verify report displays without authority error. |
| 13 | Positive | The Bulk Upload file path input field is not visible or active when the Shipment Change History mode is selected. | Select p_rb4 on the selection screen; verify the file path input field is hidden. |
| 14 | Positive | The ALV report does not permit any inline editing or data modification. Clicking on a cell does not open it for input; no Insert Row or Delete Row buttons are present. | Open the change history ALV; attempt to click on individual cell values; attempt to type; verify no cell becomes editable. |
| 15 | Regression | The rate check methods within the Enhanced path (`p_rb1`) continue to function correctly and are not disrupted by the addition of the new radio button or the new execution path. Specifically: after deploying this feature, execute p_rb1 with a shipment that triggers rate validation; verify the rate check message or result matches expected pre-change behaviour. | Document expected rate check outcome before deployment; re-verify after deployment. |

---

## 12. Negative Test Scenarios

The following scenarios represent edge cases and error conditions that must be tested during development and UAT. They are not covered by the Acceptance Criteria above.

| # | Scenario | Input | Expected Behaviour |
|---|----------|-------|--------------------|
| N1 | Shipment number with leading/trailing spaces | Enter `" 0000001 "` (with spaces) in s_tknum-low | SAP should trim leading/trailing spaces automatically via standard select-option handling; if not, the VTTK check will return "does not exist" for the padded value — verify behaviour and document. |
| N2 | Shipment number with special characters | Enter `"ABC!@#"` in s_tknum-low | VTTK existence check should return "does not exist"; no runtime dump should occur. |
| N3 | Multiple values in select-option (not a range) | Use the select-option multiple-value button to enter two individual shipment numbers | FR-H06a rejects the request; error message displayed. |
| N4 | Large record set (stress test) | Use a test shipment with 1,000+ change records (insert test data if needed) | Report loads within an acceptable time; ALV grid remains responsive; no timeout or dump. |
| N5 | Screen re-entry (back and re-execute) | Execute p_rb4 for shipment A → click Back → enter shipment B → execute again | Second report displays data for shipment B, not shipment A; no stale data shown. |
| N6 | Blank s_tknum-low after bypassing OBLIGATORY | Attempt to submit with s_tknum empty (if OBLIGATORY can be bypassed programmatically) | Standard SAP mandatory field error prevents execution. |
| N7 | Change Type column content | Execute with a shipment that has at least one record of each change type (Delivery, Vehicle, Vendor) | Verify that the Change Type column displays meaningful text (not just raw codes); if coded, confirm mapping is applied per OI-3 resolution. |
| N8 | ALV back navigation state | Execute p_rb4 → view report → click Back → verify s_tknum field on selection screen still shows the shipment number entered | Selection screen state is preserved after returning from report. |
