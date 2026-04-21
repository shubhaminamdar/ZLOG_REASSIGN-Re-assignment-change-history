# Functional Specification: Re-assignment Change History

| Field              | Value                                                        |
|--------------------|--------------------------------------------------------------|
| **Program**        | ZLOG_CHNGE_TRUCK_VEND                                        |
| **Module**         | Logistics / Transportation Management                        |
| **Version**        | 1.0                                                          |
| **Date**           | 20-Apr-2026                                                  |
| **Status**         | Draft                                                        |
| **Reference**      | Re-assignment Change History — New Requirement               |
| **Related FS**     | FS_Multiple_Vendor_Reassignment_Validation v1.1, FS_Same_Rate_Vendor_Change v1.2 |

---

> **CHANGE HISTORY**
>
> | Version | Date        | Author | Summary of Changes |
> |---------|-------------|--------|--------------------|
> | 1.0     | 20-Apr-2026 | —      | Initial draft      |

---

## 1. Purpose

This document describes the functional requirements for the **Re-assignment Change History** enhancement to the program `ZLOG_CHNGE_TRUCK_VEND`.

The objective is to provide logistics planners and supervisors with the ability to view a complete history of **Delivery**, **Vehicle**, and **Vendor** changes made against an input Shipment, along with the Date and Time each change was recorded. The history is retrieved from the custom change-log table **`ZSCM_REASSIGN_CHANGE_LOGS`** and displayed as an ALV report.

---

## 2. Background and Context

### 2.1 Custom Program: ZLOG_CHNGE_TRUCK_VEND

`ZLOG_CHNGE_TRUCK_VEND` is the custom Truck Vendor Change report. It currently supports three execution modes selectable via a radio-button group (group **G1**) on the selection screen:

| Radio Button | Label (Text)            | Description                                                             |
|--------------|-------------------------|-------------------------------------------------------------------------|
| `p_rb1`      | Enhanced                | Used by logistics planners to reassign vendor / truck at shipment level |
| `p_rb2`      | Standard                | Used for delivery-level re-assignment (Screen 9005)                     |
| `p_rb3`      | Bulk Upload             | Upload-based bulk reassignment via Excel file                           |

### 2.2 Change-Log Table: ZSCM_REASSIGN_CHANGE_LOGS

`ZSCM_REASSIGN_CHANGE_LOGS` is a custom SAP table that records all re-assignment change events processed through the program. Each record captures a single change event with at minimum the following relevant attributes:

| Field         | Description                                                 |
|---------------|-------------------------------------------------------------|
| Shipment No.  | SAP shipment number (VTTK-TKNUM) against which the change occurred |
| Change Type   | Type of change — Delivery, Vehicle, or Vendor               |
| Old Value     | Value before the change                                     |
| New Value     | Value after the change                                      |
| Changed By    | User ID (SY-UNAME) who performed the change                 |
| Change Date   | Date on which the change was recorded                       |
| Change Time   | Time at which the change was recorded                       |

> **Note:** The exact field names and data types for `ZSCM_REASSIGN_CHANGE_LOGS` must be confirmed from the table definition in the target SAP system (transaction SE11) before implementation begins. This document uses logical names; the Technical Specification will map them to the physical column names.

### 2.3 Gap — No Audit Trail Visibility in Program

Currently, a planner or supervisor who wants to audit changes made to a shipment (vendor, vehicle, or delivery reassignments) has no quick way to do so from within `ZLOG_CHNGE_TRUCK_VEND`. They would need to navigate to separate custom reports or SE16 / SE16N. The new **Shipment Change History** radio button path addresses this gap by surfacing the change log directly inside the existing program.

---

## 3. Scope

### 3.1 In Scope

- Addition of a new radio button **`p_rb4`** (label: **"Shipment Change History"**) to the existing radio button group **G1** on the selection screen.
- The new radio button is functionally grouped within the existing **p_rb2 (Standard Path)** area — it is positioned after `p_rb2` and before `p_rb3` in the selection screen block `B1`.
- When `p_rb4` is selected:
  - The existing **Shipment Number** select-option (`s_tknum`) remains active as the input field.
  - On **START-OF-SELECTION**, the program reads `ZSCM_REASSIGN_CHANGE_LOGS` for the input Shipment Number.
  - The report displays all change records — Delivery, Vehicle, and Vendor changes — with Shipment Number, Change Date, Change Time, Change Type, Old Value, New Value, and Changed By.
- Display is via a **standard ALV Grid** (read-only, no editing).

### 3.2 Out of Scope

- Modification to the existing `p_rb1`, `p_rb2`, or `p_rb3` logic.
- Writing new records to `ZSCM_REASSIGN_CHANGE_LOGS` (logging itself is assumed to be handled elsewhere).
- Date-range or change-type filtering on the history report (may be considered in a future version).
- Export to Excel (standard ALV toolbar provides this).

---

## 4. Functional Requirements

### FR-H01 — New Radio Button: Shipment Change History

A fourth radio button **`p_rb4`** shall be added to radio button group **G1** on the selection screen (Include `ZLOG_CHNGE_TRUCK_VEND_SEL`).

- **Label**: `Shipment Change History`
- **Position**: After `p_rb2` (Standard) and before `p_rb3` (Bulk Upload).
- **Default**: Not selected (default remains `p_rb1`).

### FR-H02 — Selection Screen Behaviour

When `p_rb4` is selected:

- The **Shipment Number** select-option (`s_tknum`) in Block B2 shall remain visible and mandatory.
- The **Bulk Upload File** parameter (`p_file`) in Block B3 shall be hidden / inactive (as it already is for all non-bulk paths).
- No subscreen (Screen 100) interaction is required for this path.

### FR-H03 — Data Retrieval from ZSCM_REASSIGN_CHANGE_LOGS

On `START-OF-SELECTION` when `p_rb4 = 'X'`:

1. The program shall select all records from `ZSCM_REASSIGN_CHANGE_LOGS` where the Shipment Number matches the value entered in `s_tknum-low`.
2. The SELECT shall retrieve at minimum:
   - Shipment Number
   - Change Type (Delivery / Vehicle / Vendor)
   - Old Value
   - New Value
   - Changed By (User ID)
   - Change Date
   - Change Time
3. If no records are found, an informational message shall be displayed: _"No change history found for Shipment &1."_ (where &1 = input shipment number).

### FR-H04 — ALV Report Display

The retrieved records shall be displayed in a **read-only ALV Grid** report with the following columns:

| Column Sequence | Column Header     | Source Field                  |
|-----------------|-------------------|-------------------------------|
| 1               | Shipment No.      | ZSCM_REASSIGN_CHANGE_LOGS     |
| 2               | Change Date       | ZSCM_REASSIGN_CHANGE_LOGS     |
| 3               | Change Time       | ZSCM_REASSIGN_CHANGE_LOGS     |
| 4               | Change Type       | ZSCM_REASSIGN_CHANGE_LOGS     |
| 5               | Old Value         | ZSCM_REASSIGN_CHANGE_LOGS     |
| 6               | New Value         | ZSCM_REASSIGN_CHANGE_LOGS     |
| 7               | Changed By        | ZSCM_REASSIGN_CHANGE_LOGS     |

- Records shall be sorted by **Change Date (descending)** then **Change Time (descending)** — most recent changes first.
- Standard ALV toolbar shall be active (sort, filter, export, layout).
- No inline editing shall be allowed.

### FR-H05 — Authority Check

The existing authority check (`ZLOG_AVAPS` object, `ZACTN` field value `'01'`) at `AT SELECTION-SCREEN` already covers all radio button paths. No additional authority object is required for this path.

### FR-H06 — Shipment Number Validation

When `p_rb4 = 'X'`, the program shall validate that `s_tknum-low` is not initial before proceeding. If it is initial, the standard OBLIGATORY enforcement on `s_tknum` will handle the error automatically (no additional code required beyond the existing `OBLIGATORY` clause).

---

## 5. Process Flow

```
User selects p_rb4 "Shipment Change History"
       │
       ▼
Enters Shipment Number in s_tknum-low
       │
       ▼
Clicks Execute (F8)
       │
       ▼
AT SELECTION-SCREEN
  └── Authority check ZLOG_AVAPS (existing)
       │
       ▼
START-OF-SELECTION
  └── p_rb4 = 'X'
        ├── SELECT from ZSCM_REASSIGN_CHANGE_LOGS WHERE Shipment = s_tknum-low
        │
        ├── [No records found] ──► Message: "No change history found for Shipment &1."
        │                                    RETURN
        │
        └── [Records found] ──► Display ALV Grid (read-only)
                                  Columns: Shipment No. | Change Date | Change Time
                                           | Change Type | Old Value | New Value
                                           | Changed By
                                  Sorted: Change Date DESC, Change Time DESC
```

---

## 6. User Interface Changes

### 6.1 Selection Screen — Block B1 (Radio Buttons)

**Before (current state):**

```
┌─ Mode ───────────────────────────────────────────────────────────┐
│ (◉) Enhanced                                                     │
│ ( ) Standard                                                      │
│ ( ) Bulk Upload                                                   │
└──────────────────────────────────────────────────────────────────┘
```

**After (with new radio button):**

```
┌─ Mode ───────────────────────────────────────────────────────────┐
│ (◉) Enhanced                                                     │
│ ( ) Standard                                                      │
│ ( ) Shipment Change History          ◄── NEW                     │
│ ( ) Bulk Upload                                                   │
└──────────────────────────────────────────────────────────────────┘
```

### 6.2 ALV Report Screen

A new read-only ALV report screen will be called via `CALL SCREEN` when `p_rb4 = 'X'` and change records are found. The screen design follows the same pattern as Screen 9005 (used by `p_rb2`).

---

## 7. Data Dictionary

### 7.1 Source Table: ZSCM_REASSIGN_CHANGE_LOGS

> The physical field names below are assumed. They must be verified against the actual table definition (SE11) before implementation.

| Logical Name   | Assumed Field Name   | Type    | Description                        |
|----------------|----------------------|---------|------------------------------------|
| Shipment No.   | TKNUM / SHNUMBER     | TKNUM   | Shipment Number                    |
| Change Date    | CHANGE_DATE          | DATS    | Date of the change event           |
| Change Time    | CHANGE_TIME          | TIMS    | Time of the change event           |
| Change Type    | CHANGE_TYPE          | CHAR    | 'D' = Delivery, 'V' = Vehicle, 'C' = Vendor/Carrier |
| Old Value      | OLD_VALUE            | CHAR    | Value before the change            |
| New Value      | NEW_VALUE            | CHAR    | Value after the change             |
| Changed By     | CHANGED_BY           | UNAME   | SAP User ID of the person who changed |

---

## 8. Error and Message Handling

| Situation                          | Message Type | Message Text                                        |
|------------------------------------|--------------|-----------------------------------------------------|
| No records found in change log     | Information (I) | No change history found for Shipment &1.         |
| Authority check fails              | Error (E)    | Existing message via text-010 (no change)            |

---

## 9. Assumptions

1. The table `ZSCM_REASSIGN_CHANGE_LOGS` already exists in the system and is populated by the existing re-assignment save logic. This feature adds only a READ path.
2. No date-range filter is required for the first version. All history for the input shipment is displayed.
3. The existing `s_tknum` select-option (Shipment Number, Block B2) is reused as input for this path — no additional input fields are required.
4. The ALV report for this path is a new screen (e.g., Screen 9010) following the same container/grid pattern as Screen 9005.
5. The radio button is renumbered as `p_rb4`; `p_rb3` continues to refer to Bulk Upload. The existing `p_rb3` modif ID `BUL` logic remains unchanged.

---

## 10. Open Items

| # | Item                                                                                   | Owner      | Status  |
|---|----------------------------------------------------------------------------------------|------------|---------|
| 1 | Confirm exact physical field names and data types in `ZSCM_REASSIGN_CHANGE_LOGS` (SE11) | Developer  | Open    |
| 2 | Confirm the screen number to be used for the new ALV display (e.g., 9010)              | Developer  | Open    |
| 3 | Confirm whether Change Type is stored as a code ('D'/'V'/'C') or as a description text | Business   | Open    |
| 4 | Confirm whether multi-shipment selection (`s_tknum` range) is required or single only  | Business   | Open    |

---

## 11. Acceptance Criteria

| # | Criterion                                                                                          |
|---|-----------------------------------------------------------------------------------------------------|
| 1 | A new radio button labelled **"Shipment Change History"** appears on the selection screen of `ZLOG_CHNGE_TRUCK_VEND` after the Standard (p_rb2) option. |
| 2 | Selecting the new radio button and entering a valid shipment number, then executing, displays an ALV report showing all change records from `ZSCM_REASSIGN_CHANGE_LOGS` for that shipment. |
| 3 | The ALV report contains columns: Shipment No., Change Date, Change Time, Change Type, Old Value, New Value, Changed By. |
| 4 | Records are sorted by Change Date descending, then Change Time descending. |
| 5 | If no change records exist for the input shipment, an informational message is shown and no ALV screen is called. |
| 6 | The existing `p_rb1`, `p_rb2`, and `p_rb3` paths are **not affected** by this change. |
| 7 | The existing authority check (`ZLOG_AVAPS`) still applies to the new path. |
| 8 | The Bulk Upload file input (p_file) is not visible/active when `p_rb4` is selected. |
