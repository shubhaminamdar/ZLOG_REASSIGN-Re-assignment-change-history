# Technical Specification: Re-assignment Change History

| Field            | Value                                                                               |
|------------------|-------------------------------------------------------------------------------------|
| **Program**      | ZLOG_CHNGE_TRUCK_VEND                                                               |
| **Module**       | Logistics / Transportation Management                                               |
| **Version**      | 1.1                                                                                 |
| **Date**         | 21-Apr-2026                                                                         |
| **Status**       | Draft — Revised per Critical Review (21-Apr-2026)                                   |
| **Reference FS** | FS_Reassignment_Change_History v1.1                                                 |

---

> **CHANGE HISTORY**
>
> | Version | Date        | Author | Summary of Changes |
> |---------|-------------|--------|--------------------|
> | 1.0     | 20-Apr-2026 | —      | Initial draft |
> | 1.1     | 21-Apr-2026 | —      | Revised per Critical Review: refactored CH-H05 from procedural FORMs to new local class `lcl_shipment_history` (GAP-2.1); updated CH-H02 global declarations to reference class instance (GAP-2.1, GAP-5.1); added range input validation and container cleanup to CH-H06 (GAP-2.2); expanded Section 6 error handling with six additional scenarios (GAP-2.3); expanded Section 7 test scenarios with six negative/edge-case tests (GAP-7.1); marked OI-1 and OI-3 as BLOCKING in Section 8 (GAP-3.1); added Section 9 Performance & Data Retention guidance (GAP-4.2) |

---

> **⚠️ OPEN ITEMS — Must be resolved before build begins**
>
> | # | Item | Owner | Priority |
> |---|------|-------|----------|
> | OI-0 | **DOI Scope:** Confirm with Product Owner that `p_rb4` standalone implementation (not nested inside p_rb1/p_rb2) is the agreed scope. | Product Owner | 🔴 BLOCKING |
> | OI-1 | **Table Field Names:** Confirm physical field names and data types of all columns in `ZSCM_REASSIGN_CHANGE_LOGS` via SE11. The type definition in CH-H02 and the SELECT in the `select_data` method depend on this. All assumed field names in this TS (e.g., `CHANGE_DATE`, `CHANGE_TYPE`) must be replaced with confirmed names before any code is written. | Developer | 🔴 BLOCKING |
> | OI-2 | **Screen Number:** Confirm screen number for the new ALV display screen (suggested: 9010). Verify not already in use within `ZLOG_CHNGE_TRUCK_VEND`. | Developer | 🟠 HIGH |
> | OI-3 | **Change Type Format:** Confirm whether `CHANGE_TYPE` is stored as a code character ('D' / 'V' / 'C') or as free-form text. If coded, a conversion exit or description mapping must be added to the `select_data` method and the field catalogue. | Business | 🔴 BLOCKING |
> | OI-4 | **Table Population:** Confirm that `ZSCM_REASSIGN_CHANGE_LOGS` is actively written by the p_rb1/p_rb2/p_rb3 save logic. Execute a test save and query the table; document result before building the read path. | Developer | 🔴 BLOCKING |
> | OI-5 | **Rate Check Methods:** Confirm via SE38/SE24 that all nine rate-check methods listed in Section 3.1 are present in `lcl_change_truck_vend` in the target system. Document findings (all present / missing list). | Developer | 🔴 BLOCKING |

---

## 1. System Architecture

### 1.1 Program Structure — ZLOG_CHNGE_TRUCK_VEND

The program is an ABAP report structured across five includes:

```
ZLOG_CHNGE_TRUCK_VEND            (Main Report — INITIALIZATION, AT SELECTION-SCREEN, START-OF-SELECTION, screen modules)
 ├── ZLOG_CHNGE_TRUCK_VEND_TOP       (Global types, data declarations, constants)
 ├── ZLOG_CHNGE_TRUCK_VEND_SEL       (Selection screen definitions)
 ├── ZLOG_CHNGE_TRUCK_VEND_CLS       (Local class definitions and implementations: lcl_change_truck_vend, lcl_event_reciever, lcl_shipment_history; Bulk SLSD FORMs)
 └── ZLOG_CHNGE_TRUCK_VEND_MOD       (Screen 9005/9006 modules; lcl_main class)
```

### 1.2 Execution Paths (Current State)

```
INITIALIZATION
  └── CREATE OBJECT obj  (instance of lcl_main)

AT SELECTION-SCREEN OUTPUT
  └── Loop at SCREEN:
        BUL group active only when p_rb3 = 'X'
        S_TKNUM active only when p_rb3 ≠ 'X'

AT SELECTION-SCREEN ON VALUE-REQUEST FOR p_file
  └── KD_GET_FILENAME_ON_F4 (file picker)

AT SELECTION-SCREEN
  └── AUTHORITY-CHECK OBJECT 'ZLOG_AVAPS' ID 'ZACTN' FIELD '01'
      p_rb2 = 'X'  →  validate_include (obj)
      p_rb3 = 'X'  →  validate file path and file type

START-OF-SELECTION
  ├── p_rb1 = 'X'  →  go_assign->select_data( ) → CALL SCREEN 9000
  ├── p_rb2 = 'X'  →  ZSCM_GET_REASSIGN_DETAILS → CALL SCREEN 9005
  └── p_rb3 = 'X'  →  PERFORM main_controller  (Bulk SLSD)
```

### 1.3 Class Hierarchy (After This Feature)

Four local classes will be defined inline (not in SE24):

- **`lcl_change_truck_vend`** (`_CLS`) — Enhanced path business logic
  - Instance methods: `select_data`, `refresh`, `exclude_delivery_uc`, `include_delv`, `exclude_delivery_display`, `exclude_delivery_process`, `fill_vendor_reason`, `validate_rate`, `get_reason_code`, `handle_same_rate_logic`, `perform_rate_validation`, `calculate_freight_rate`, `determine_interchange_vendor`, `handle_rate_error`, `update_shipment_header`, `apply_special_procedure`, `update_ship_flag_log`
  - Static event-handler methods: `create_button`, `handle_button`, `handle_hc`, `data_changed`
- **`lcl_event_reciever`** (`_CLS`) — ALV event handler
  - Static methods: `data_changed`, `data_changed_finished`
- **`lcl_main`** (`_MOD`) — Standard path (Screen 9005) and search help logic
- **`lcl_shipment_history`** (`_CLS`) ◄ **NEW** — Shipment Change History read-only report
  - Instance methods: `select_data`, `display_report`
  - Private method: `build_field_catalog`
  - Private data: `mo_container` (REF TO cl_gui_custom_container), `mo_grid` (REF TO cl_gui_alv_grid)

> **Architecture Rationale (GAP-2.1):** The v1.0 TS proposed implementing the new feature using standalone procedural FORMs. This contradicts the established class-based architecture of the program, where all business logic paths (`p_rb1`, `p_rb2`) are encapsulated in local classes. v1.1 introduces `lcl_shipment_history` to maintain consistency, improve maintainability, and align with the pattern of `lcl_change_truck_vend` and `lcl_main`. FORMs are only used in this program for Bulk Upload legacy logic (which pre-dates the class architecture) and must not be introduced for new features.

### 1.4 Change Summary for This Feature

| Change ID | Include / Artifact           | Description                                                        |
|-----------|------------------------------|--------------------------------------------------------------------|
| CH-H01    | `ZLOG_CHNGE_TRUCK_VEND_SEL`  | Add `p_rb4` radio button declaration and text element reference    |
| CH-H02    | `ZLOG_CHNGE_TRUCK_VEND_TOP`  | Add new type `gty_change_log` and global object reference `go_history` |
| CH-H03    | `ZLOG_CHNGE_TRUCK_VEND`      | Update `AT SELECTION-SCREEN OUTPUT` — analysis confirms no change needed |
| CH-H04    | `ZLOG_CHNGE_TRUCK_VEND`      | Add `p_rb4` branch in `START-OF-SELECTION` calling class methods   |
| CH-H05    | `ZLOG_CHNGE_TRUCK_VEND_CLS`  | New local class `lcl_shipment_history` (definition + implementation) |
| CH-H06    | `ZLOG_CHNGE_TRUCK_VEND`      | New screen 9010: PBO / PAI modules with range validation and memory cleanup |
| CH-RC01   | `ZLOG_CHNGE_TRUCK_VEND_CLS`  | Rate check modularisation — **confirmation only**, no new changes  |

---

## 2. Detailed Changes

### CH-H01 — ZLOG_CHNGE_TRUCK_VEND_SEL: New Radio Button

**Location:** Include `ZLOG_CHNGE_TRUCK_VEND_SEL`, within `SELECTION-SCREEN: BEGIN OF BLOCK b1`.

**Change:** Insert a new `SELECTION-SCREEN BEGIN OF LINE` block for `p_rb4` between the `p_rb2` block and the `p_rb3` block.

**Current state:**

```abap
SELECTION-SCREEN BEGIN OF LINE.
PARAMETERS : p_rb2 RADIOBUTTON GROUP g1.
SELECTION-SCREEN COMMENT 3(70) text-100.
SELECTION-SCREEN END OF LINE.

SELECTION-SCREEN BEGIN OF LINE.
PARAMETERS : p_rb3 RADIOBUTTON GROUP g1.
SELECTION-SCREEN COMMENT 3(70) text-101.
SELECTION-SCREEN END OF LINE.
SELECTION-SCREEN: END OF BLOCK b1.
```

**After change:**

```abap
SELECTION-SCREEN BEGIN OF LINE.
PARAMETERS : p_rb2 RADIOBUTTON GROUP g1.
SELECTION-SCREEN COMMENT 3(70) text-100.
SELECTION-SCREEN END OF LINE.

SELECTION-SCREEN BEGIN OF LINE.
PARAMETERS : p_rb4 RADIOBUTTON GROUP g1.
SELECTION-SCREEN COMMENT 3(70) text-103.
SELECTION-SCREEN END OF LINE.

SELECTION-SCREEN BEGIN OF LINE.
PARAMETERS : p_rb3 RADIOBUTTON GROUP g1.
SELECTION-SCREEN COMMENT 3(70) text-101.
SELECTION-SCREEN END OF LINE.
SELECTION-SCREEN: END OF BLOCK b1.
```

**Text element to create:**

| Text Element | Text                     |
|--------------|--------------------------|
| `text-103`   | `Shipment Change History` |

---

### CH-H02 — ZLOG_CHNGE_TRUCK_VEND_TOP: New Types and Data Declarations

**Location:** Include `ZLOG_CHNGE_TRUCK_VEND_TOP`, appended after the existing global declarations section.

**New type — Output structure for the change history ALV:**

> **OI-1 Dependency:** The field names and data types below are based on logical assumptions. Each field MUST be verified against the actual `ZSCM_REASSIGN_CHANGE_LOGS` table definition in SE11 before any code using this type is written. Replace every assumed field name with the confirmed physical column name.

```abap
TYPES: BEGIN OF gty_change_log,
         tknum       TYPE tknum,        " Shipment number  — confirm field name in SE11
         change_date TYPE dats,         " Change date      — confirm field name in SE11
         change_time TYPE tims,         " Change time      — confirm field name in SE11
         change_type TYPE char20,       " Change type      — confirm name, length, and format (OI-3)
         old_value   TYPE char50,       " Old value        — confirm field name and length in SE11
         new_value   TYPE char50,       " New value        — confirm field name and length in SE11
         changed_by  TYPE uname,        " Changed by       — confirm field name in SE11
       END OF gty_change_log.
```

**New global declarations:**

> **Naming note (GAP-5.1):** The global object reference follows the existing `go_*` convention. The global data table `gt_change_log` is named consistently with other output tables in the TOP include. No redundant feature-suffix is added to the table or work-area names (i.e., `gt_change_log` not `gt_change_log_hist`). The container and grid are managed as private attributes of `lcl_shipment_history` and are NOT declared globally.

```abap
DATA: gt_change_log  TYPE STANDARD TABLE OF gty_change_log,
      gw_change_log  TYPE gty_change_log,
      go_history     TYPE REF TO lcl_shipment_history.    " Class instance for Change History path
```

> **v1.0 → v1.1 change:** The v1.0 TS declared `go_cont_hist`, `go_grid_hist`, `gt_fcat_hist`, `gw_fcat_hist`, and `gw_lay_hist` as global variables. In v1.1 these are moved to private attributes and local variables of `lcl_shipment_history`, reducing global namespace pollution and preventing accidental access from other program paths.

---

### CH-H03 — ZLOG_CHNGE_TRUCK_VEND: AT SELECTION-SCREEN OUTPUT Update

**Location:** Main report `ZLOG_CHNGE_TRUCK_VEND`, within `AT SELECTION-SCREEN OUTPUT`.

**Analysis of existing logic:**

The current `AT SELECTION-SCREEN OUTPUT` LOOP controls two groups of fields:

1. **BUL group (p_file):** Active only when `p_rb3 = 'X'`. When `p_rb4 = 'X'`, `p_rb3` is `' '` and BUL remains inactive — **no change required**.
2. **S_TKNUM-LOW / S_TKNUM-HIGH:** Active when `p_rb3 ≠ 'X'`. When `p_rb4 = 'X'`, these remain active — **no change required**.

**Result:** No code changes needed in `AT SELECTION-SCREEN OUTPUT` for this feature.

---

### CH-H04 — ZLOG_CHNGE_TRUCK_VEND: START-OF-SELECTION New Branch

**Location:** Main report `ZLOG_CHNGE_TRUCK_VEND`, within `START-OF-SELECTION`, after the existing `p_rb2` block.

**Add the following block immediately after the `IF p_rb2 = 'X'` ... `ENDIF.` block:**

```abap
  IF p_rb4 = 'X'.
    CREATE OBJECT go_history.
    IF go_history->select_data( ) = abap_true.
      CALL SCREEN 9010.
    ENDIF.
    FREE go_history.   " Release object after screen is closed
  ENDIF.
```

> **Note on `FREE go_history`:** The object is created once per execution, used for the duration of Screen 9010, and then released. If the user clicks Back, control returns here and the FREE statement executes. On the next p_rb4 execution (within the same session), a fresh instance is created. This prevents stale grid/container references from a previous execution persisting in memory.

**Placement in context (after enhancement):**

```
START-OF-SELECTION
  ├── [existing rate-rectification SELECT for gw_exec_var]
  ├── IF p_rb1 = 'X'  ...  ENDIF.
  ├── IF p_rb3 = 'X'  ...  ENDIF.
  ├── IF p_rb2 = 'X'  ...  ENDIF.
  └── IF p_rb4 = 'X'  ...  ENDIF.   ◄── NEW
```

---

### CH-H05 — ZLOG_CHNGE_TRUCK_VEND_CLS: New Local Class `lcl_shipment_history`

**Location:** Include `ZLOG_CHNGE_TRUCK_VEND_CLS`, appended after the existing class definitions.

> **Architecture note (GAP-2.1, GAP-5.2):** v1.0 TS proposed three standalone FORM subroutines (`select_change_history`, `create_fcat_history`, `display_history_output`). v1.1 replaces these with a single local class following the established pattern of `lcl_change_truck_vend` and `lcl_main`. The field catalogue is built inline within `build_field_catalog` using `APPEND VALUE` syntax — consistent with modern OOP ABAP and more maintainable than a DEFINE macro. The DEFINE macro approach in v1.0 is not carried forward.

#### Class Definition

```abap
*&---------------------------------------------------------------------*
*& Class lcl_shipment_history — Definition
*&---------------------------------------------------------------------*
CLASS lcl_shipment_history DEFINITION.

  PUBLIC SECTION.
    METHODS:
      select_data
        RETURNING VALUE(rv_found) TYPE abap_bool,

      display_report.

  PRIVATE SECTION.
    METHODS:
      build_field_catalog
        EXPORTING et_fcat TYPE lvc_t_fcat.

    DATA:
      mo_container TYPE REF TO cl_gui_custom_container,
      mo_grid      TYPE REF TO cl_gui_alv_grid.

ENDCLASS.
```

#### Class Implementation

```abap
*&---------------------------------------------------------------------*
*& Class lcl_shipment_history — Implementation
*&---------------------------------------------------------------------*
CLASS lcl_shipment_history IMPLEMENTATION.

  METHOD select_data.
*   Default: not found
    rv_found = abap_false.
    REFRESH gt_change_log.

*   ── Validate: reject range or multi-value input (FR-H06a) ───────────
    READ TABLE s_tknum[] INDEX 1 INTO DATA(ls_tknum).
    IF sy-subrc <> 0.
      RETURN.   " s_tknum is empty — OBLIGATORY check will have caught this upstream
    ENDIF.

    IF lines( s_tknum[] ) > 1 OR ls_tknum-option <> 'EQ' OR ls_tknum-sign <> 'I'.
      MESSAGE e000(zlog)                                    " << Confirm message class/number
        WITH 'Only a single Shipment Number is supported for Change History.'
             'Please enter one exact value.'.
      RETURN.
    ENDIF.

    DATA(lv_tknum) = ls_tknum-low.

*   ── Validate: shipment must exist in VTTK (FR-H06b) ─────────────────
    SELECT SINGLE tknum
      FROM vttk
      INTO @DATA(lv_check)
     WHERE tknum = @lv_tknum.

    IF sy-subrc <> 0.
      MESSAGE e000(zlog)                                    " << Confirm message class/number
        WITH 'Shipment' lv_tknum 'does not exist in the system.'.
      RETURN.
    ENDIF.

*   ── Read change history ──────────────────────────────────────────────
*   OI-1: Replace assumed field names below with confirmed physical names from SE11
    SELECT tknum
           change_date
           change_time
           change_type
           old_value
           new_value
           changed_by
      FROM zscm_reassign_change_logs
      INTO TABLE @gt_change_log
     WHERE tknum = @lv_tknum.

    IF gt_change_log IS INITIAL.
      MESSAGE i000(zlog)                                    " << Confirm message class/number
        WITH 'No change history found for Shipment' lv_tknum '.'.
      RETURN.
    ENDIF.

*   ── Warn on excessive record count ───────────────────────────────────
    DATA(lv_count) = lines( gt_change_log ).
    IF lv_count > 50000.
      MESSAGE w000(zlog)                                    " << Confirm message class/number
        WITH 'Large dataset:' lv_count 'records found. Display may be slow.'.
    ENDIF.

*   ── Sort: most recent first ──────────────────────────────────────────
    SORT gt_change_log BY change_date DESCENDING            " OI-1: confirm field name
                         change_time DESCENDING.            " OI-1: confirm field name

    rv_found = abap_true.
  ENDMETHOD.


  METHOD build_field_catalog.
*   OI-1: Confirm fieldname values match physical column names in gty_change_log / ZSCM_REASSIGN_CHANGE_LOGS
*   OI-3: If change_type is stored as a code, add a conversion exit or REPTEXT reference here
    CLEAR et_fcat.

    APPEND VALUE lvc_s_fcat(
      col_pos   = 1
      fieldname = 'TKNUM'
      tabname   = 'GT_CHANGE_LOG'
      scrtext_m = 'Shipment No.'
      outputlen = 10 ) TO et_fcat.

    APPEND VALUE lvc_s_fcat(
      col_pos   = 2
      fieldname = 'CHANGE_DATE'                             " OI-1: confirm
      tabname   = 'GT_CHANGE_LOG'
      scrtext_m = 'Change Date'
      outputlen = 10 ) TO et_fcat.

    APPEND VALUE lvc_s_fcat(
      col_pos   = 3
      fieldname = 'CHANGE_TIME'                             " OI-1: confirm
      tabname   = 'GT_CHANGE_LOG'
      scrtext_m = 'Change Time'
      outputlen = 8 ) TO et_fcat.

    APPEND VALUE lvc_s_fcat(
      col_pos   = 4
      fieldname = 'CHANGE_TYPE'                             " OI-1/OI-3: confirm name and display format
      tabname   = 'GT_CHANGE_LOG'
      scrtext_m = 'Change Type'
      outputlen = 20 ) TO et_fcat.

    APPEND VALUE lvc_s_fcat(
      col_pos   = 5
      fieldname = 'OLD_VALUE'                               " OI-1: confirm
      tabname   = 'GT_CHANGE_LOG'
      scrtext_m = 'Old Value'
      outputlen = 50 ) TO et_fcat.

    APPEND VALUE lvc_s_fcat(
      col_pos   = 6
      fieldname = 'NEW_VALUE'                               " OI-1: confirm
      tabname   = 'GT_CHANGE_LOG'
      scrtext_m = 'New Value'
      outputlen = 50 ) TO et_fcat.

    APPEND VALUE lvc_s_fcat(
      col_pos   = 7
      fieldname = 'CHANGED_BY'                              " OI-1: confirm
      tabname   = 'GT_CHANGE_LOG'
      scrtext_m = 'Changed By'
      outputlen = 12 ) TO et_fcat.
  ENDMETHOD.


  METHOD display_report.
    DATA: lt_fcat   TYPE lvc_t_fcat,
          lw_layout TYPE lvc_s_layo.

*   ── Free and recreate container/grid on each display call ────────────
*   This ensures that when the user goes Back and re-executes for a different
*   shipment, the grid is freshly initialised with the new data set.
    IF mo_container IS NOT INITIAL.
      CALL METHOD mo_container->free.
      FREE mo_container.
      FREE mo_grid.
    ENDIF.

    CREATE OBJECT mo_container
      EXPORTING
        container_name = 'GC_HIST_CONT'.

    CREATE OBJECT mo_grid
      EXPORTING
        i_parent = mo_container.

*   ── Build field catalogue ────────────────────────────────────────────
    build_field_catalog( IMPORTING et_fcat = lt_fcat ).

*   ── Set layout: read-only, zebra stripes, auto-column width ─────────
    lw_layout-zebra      = 'X'.
    lw_layout-col_opt    = 'X'.
    lw_layout-no_rowmark = abap_true.
    lw_layout-edit       = space.     " Read-only enforced at layout level

*   ── Display ──────────────────────────────────────────────────────────
    CALL METHOD mo_grid->set_table_for_first_display
      EXPORTING
        is_layout       = lw_layout
        i_save          = 'A'
      CHANGING
        it_outtab       = gt_change_log
        it_fieldcatalog = lt_fcat.
  ENDMETHOD.

ENDCLASS.
```

---

### CH-H06 — Screen 9010: New ALV Report Screen

**Location:** A new dynpro screen must be created within the program `ZLOG_CHNGE_TRUCK_VEND` using SE51 (or the program's screen painter) in the target system.

> **OI-2 Dependency:** Confirm screen number with the development team. 9010 is the suggested value.

#### Screen Properties

| Property       | Value                                    |
|----------------|------------------------------------------|
| Screen Number  | 9010 *(confirm — see OI-2)*              |
| Screen Type    | Normal                                   |
| Short Text     | Shipment Change History                  |
| Next Screen    | 0 (return to selection screen on LEAVE)  |

#### Custom Container Control

A custom container control must be placed on the screen layout:

| Attribute      | Value          |
|----------------|----------------|
| Name           | `GC_HIST_CONT` |
| Type           | Custom Control  |

The container fills the usable screen area.

#### PBO (Process Before Output) Modules

```abap
*&---------------------------------------------------------------------*
*& Module STATUS_9010 OUTPUT
*&---------------------------------------------------------------------*
MODULE status_9010 OUTPUT.
  SET PF-STATUS 'ZHIST'.   " New GUI status — must be created in SE41 (see below)
  SET TITLEBAR  'ZHIS'.    " New title bar  — must be created in SE41 (see below)
ENDMODULE.

*&---------------------------------------------------------------------*
*& Module DISPLAY_HISTORY OUTPUT
*&---------------------------------------------------------------------*
MODULE display_history OUTPUT.
* go_history is set in START-OF-SELECTION before CALL SCREEN 9010.
* It is guaranteed to be bound at this point.
  CHECK go_history IS BOUND.
  go_history->display_report( ).
ENDMODULE.
```

> **Note on `CHECK go_history IS BOUND`:** This guard prevents a runtime exception if the screen is ever called outside the normal p_rb4 flow (e.g., via debugging or direct screen call). In normal operation this check always passes.

#### PAI (Process After Input) Module

```abap
*&---------------------------------------------------------------------*
*& Module USER_COMMAND_9010 INPUT
*&---------------------------------------------------------------------*
MODULE user_command_9010 INPUT.
  CASE sy-ucomm.
    WHEN 'BACK' OR 'EXIT' OR 'CANCEL'.
      LEAVE TO SCREEN 0.   " Returns to selection screen; go_history is freed in START-OF-SELECTION
  ENDCASE.
ENDMODULE.
```

> **Screen exit flow (GAP-2.2):**
> 1. User clicks Back / Exit / Cancel on Screen 9010.
> 2. PAI executes `LEAVE TO SCREEN 0` — control returns immediately to `START-OF-SELECTION` after the `CALL SCREEN 9010` statement.
> 3. The `FREE go_history` statement in `START-OF-SELECTION` (CH-H04) releases the class instance, which in turn allows garbage collection of `mo_container` and `mo_grid`.
> 4. Control then falls to the end of `START-OF-SELECTION` and the program returns to the selection screen. The `s_tknum` field retains the user's input.

#### GUI Status: ZHIST

Create a new GUI Status `ZHIST` in the program using SE41. Recommended approach: copy an existing read-only status (e.g., `ZCHANGE` if present) and remove all editing-related function codes. The status must include at minimum:

| Function Code | Description | Key Assignment |
|---------------|-------------|----------------|
| BACK          | Back        | F3             |
| EXIT          | Exit        | Shift+F3       |
| CANCEL        | Cancel      | F12            |

Standard ALV toolbar functions (sort, filter, export, layout) are provided automatically by `cl_gui_alv_grid` and do not need to be defined in the GUI status.

#### Title Bar: ZHIS

| Title Bar | Text                      |
|-----------|---------------------------|
| ZHIS      | Shipment Change History    |

> **Transport Note:** `ZHIST` GUI Status and `ZHIS` Title Bar are program-level objects. They must be created in the development system and will be included in the workbench transport automatically when the program is activated.

---

## 3. Rate Check Modularisation — CH-RC01 (Confirmation)

### 3.1 Status

The rate check logic modularisation for the Enhanced path (`p_rb1`) was specified in the **Multiple Vendor Re-Assignment Validation TS v1.1** (change item CH-04) and has been implemented in `ZLOG_CHNGE_TRUCK_VEND_CLS`. The following methods are confirmed as present in the class `lcl_change_truck_vend`:

| Method                       | Purpose                                                                         |
|------------------------------|---------------------------------------------------------------------------------|
| `get_reason_code`            | Extracts the 3-character reason code from the vendor-change reason description  |
| `handle_same_rate_logic`     | Sets original vendor for R13/R16; sets premium flag for R15/R18                |
| `perform_rate_validation`    | Guards single rate-check execution per save cycle                               |
| `calculate_freight_rate`     | Entry point for freight rate calculation; delegates to `validate_rate`          |
| `determine_interchange_vendor` | Interchange detection resolved within `validate_rate`                         |
| `handle_rate_error`          | Rate error handling — PNC email and error message                               |
| `update_shipment_header`     | Writes condition record or preserves old vendor values for interchange scenario |
| `apply_special_procedure`    | Assigns PTPK / PREM special procedure for R15/R18 only                         |
| `update_ship_flag_log`       | Writes TFN flag status for R13; skipped for R16                                 |

> **OI-5 — Verification Required:** The developer MUST confirm that all nine methods above are present in the class definition section of `ZLOG_CHNGE_TRUCK_VEND_CLS` in the **target SAP system** before this feature is delivered. If any method is missing, rate-check modularisation is incomplete and both features (rate-check and change history) must be remediated before deployment. The confirmation must be documented (e.g., a screenshot of SE24 or a checklist signed by the developer).

### 3.2 Impact of This Feature on Rate Check

The new `p_rb4` (Shipment Change History) path is a **read-only** execution path. It does not trigger any vendor change, save operation, or BAPI call. The rate check methods are called exclusively from the Enhanced path save handler (`USER_COMMAND_9000 → WHEN 'SAVE'`), which is not modified by this feature. **No changes to the rate check methods are required.**

---

## 4. Affected SAP Objects and Transport

| Object Type    | Object Name / Description                              | Change Type  |
|----------------|--------------------------------------------------------|--------------|
| Program        | `ZLOG_CHNGE_TRUCK_VEND`                                | Changed      |
| Include        | `ZLOG_CHNGE_TRUCK_VEND_SEL`                            | Changed      |
| Include        | `ZLOG_CHNGE_TRUCK_VEND_TOP`                            | Changed      |
| Include        | `ZLOG_CHNGE_TRUCK_VEND_CLS`                            | Changed (new class `lcl_shipment_history` appended) |
| Screen         | `ZLOG_CHNGE_TRUCK_VEND` — Screen 9010                  | New          |
| GUI Status     | `ZHIST` (in `ZLOG_CHNGE_TRUCK_VEND`)                   | New          |
| Title Bar      | `ZHIS` (in `ZLOG_CHNGE_TRUCK_VEND`)                    | New          |
| Text Elements  | `text-103` in `ZLOG_CHNGE_TRUCK_VEND`                  | New          |
| Custom Table   | `ZSCM_REASSIGN_CHANGE_LOGS`                            | Read-only use (no structural change) |
| Message Class  | To be confirmed — new messages for FR-H06a, FR-H06b, row-limit warning | New (if messages do not exist) |

All changed and new objects must be collected into a single transport request (Workbench Request) in the development system.

---

## 5. Data Dictionary Reference

### 5.1 Source Table: ZSCM_REASSIGN_CHANGE_LOGS

> **OI-1 — BLOCKING:** The field names below are **assumed** based on functional requirements. They MUST be verified in SE11 before any code referencing these names is written. Incorrect field names will cause runtime dumps.

| Assumed Field Name   | Logical Name  | Assumed Type | Notes                                                  |
|----------------------|---------------|--------------|--------------------------------------------------------|
| `TKNUM` / `SHNUMBER` | Shipment No.  | `TKNUM`      | Primary key candidate — confirm exact name in SE11     |
| `CHANGE_DATE`        | Change Date   | `DATS`       | Date of the change event — confirm                     |
| `CHANGE_TIME`        | Change Time   | `TIMS`       | Time of the change event — confirm                     |
| `CHANGE_TYPE`        | Change Type   | `CHAR`       | See OI-3: code ('D'/'V'/'C') or descriptive text?      |
| `OLD_VALUE`          | Old Value     | `CHAR`       | Value before the change — confirm length               |
| `NEW_VALUE`          | New Value     | `CHAR`       | Value after the change — confirm length                |
| `CHANGED_BY`         | Changed By    | `UNAME`      | SAP User ID — confirm field name                       |

### 5.2 OI-3 Resolution: Change Type Display

If OI-3 confirms that `CHANGE_TYPE` is stored as a single-character code, the `build_field_catalog` method must be updated to add a conversion:

**Option A — Use a DDIC conversion exit** (if a suitable exit exists for this domain):
```abap
" In build_field_catalog, for the CHANGE_TYPE entry:
APPEND VALUE lvc_s_fcat(
  col_pos    = 4
  fieldname  = 'CHANGE_TYPE'
  tabname    = 'GT_CHANGE_LOG'
  scrtext_m  = 'Change Type'
  convexit   = 'XXXXX'      " << Replace with confirmed conversion exit name
  outputlen  = 20 ) TO et_fcat.
```

**Option B — Translate codes in `select_data` after SELECT:**
```abap
LOOP AT gt_change_log ASSIGNING FIELD-SYMBOL(<ls>).
  CASE <ls>-change_type.
    WHEN 'D'. <ls>-change_type = 'Delivery'.
    WHEN 'V'. <ls>-change_type = 'Vehicle'.
    WHEN 'C'. <ls>-change_type = 'Vendor'.
  ENDCASE.
ENDLOOP.
```

The approach (A or B) must be decided once OI-3 is resolved. If `CHANGE_TYPE` is already stored as descriptive text, no conversion is needed.

---

## 6. Error and Message Handling

| # | Situation | ABAP Handling | Message Class / Text |
|---|-----------|---------------|----------------------|
| 1 | No records found in ZSCM_REASSIGN_CHANGE_LOGS | `MESSAGE i000(zlog) WITH '...' lv_tknum '.'` in `select_data` — method returns `rv_found = abap_false`; caller does NOT call CALL SCREEN 9010 | ZLOG / 000 — confirm or create message |
| 2 | Authority check fails (any path) | `MESSAGE e000(zlog) WITH text-010.` (existing — no change) | ZLOG / 000 (existing) |
| 3 | S_TKNUM-LOW is initial | Handled by `OBLIGATORY` on `s_tknum` (existing — no change) | Standard SAP |
| 4 | Range or multi-value in s_tknum (FR-H06a) | `MESSAGE e000(zlog) WITH '...'` in `select_data` before SELECT — method returns `rv_found = abap_false` | ZLOG / new message — confirm |
| 5 | Shipment number not found in VTTK (FR-H06b) | `MESSAGE e000(zlog) WITH 'Shipment' lv_tknum 'does not exist.'` in `select_data` — method returns `rv_found = abap_false` | ZLOG / new message — confirm |
| 6 | Result set exceeds 50,000 records | `MESSAGE w000(zlog) WITH 'Large dataset:' lv_count '...'` in `select_data` — execution continues (warning only); ALV displays all records | ZLOG / new message — confirm |
| 7 | Container or grid creation fails (object instantiation exception) | Wrap `CREATE OBJECT mo_container` and `CREATE OBJECT mo_grid` in `TRY...CATCH cx_sy_create_object_error` in `display_report`. On catch: `MESSAGE e000(zlog) WITH 'Failed to create ALV display. Contact support.'` | ZLOG / new message — confirm |
| 8 | ALV `set_table_for_first_display` fails | Wrap the `CALL METHOD go_grid_hist->set_table_for_first_display` call in `TRY...CATCH cx_salv_error` (or catch the superclass exception). On catch: log error and display informational message. | ZLOG / new message — confirm |
| 9 | ZSCM_REASSIGN_CHANGE_LOGS does not exist in the target system | Wrap SELECT in `TRY...CATCH cx_sy_open_sql_db_error`. On catch: `MESSAGE e000(zlog) WITH 'Change log table is unavailable. Contact Basis team.'` | ZLOG / new message — confirm |

> **Note on message numbers:** All references to `e000(zlog)`, `i000(zlog)`, `w000(zlog)` above are placeholders indicating message type and a possible class. The developer must confirm the exact message class name and assign specific message numbers for each new message text during implementation. Using message number `000` for multiple messages is not valid in production — each distinct message requires its own number.

---

## 7. Test Scenarios

| # | Type | Scenario | Steps | Expected Result |
|---|------|----------|-------|-----------------|
| 1 | Positive | Valid shipment with change history | Select "Shipment Change History"; enter a shipment number that has records in ZSCM_REASSIGN_CHANGE_LOGS; execute | ALV report opens on Screen 9010 showing all change records sorted by date/time descending |
| 2 | Negative | Valid shipment, no change history | Select "Shipment Change History"; enter a shipment number that exists in VTTK but has no records in the log table; execute | Informational message "No change history found for Shipment &1." — no screen opens |
| 3 | Negative | Shipment number not entered | Select "Shipment Change History"; leave s_tknum-low blank; execute | Standard SAP mandatory field error — cannot execute |
| 4 | Negative | Authority check — unauthorized user | Attempt to execute (any radio button) as a user lacking ZLOG_AVAPS / '01' authority | Error message from text-010; execution stops before any data is shown |
| 5 | Negative | Range input rejected | Select "Shipment Change History"; enter s_tknum as a range (FROM / TO); execute | Error message: "Only a single Shipment Number is supported..."; execution stops; no data retrieved |
| 6 | Negative | Shipment does not exist in VTTK | Select "Shipment Change History"; enter a shipment number that is not present in VTTK; execute | Error message: "Shipment [number] does not exist in the system."; execution stops |
| 7 | Regression | Enhanced path (p_rb1) unchanged | Select Enhanced; enter valid shipment; execute; perform vendor change and save | Existing Enhanced path behaviour (Screen 9000) unchanged; rate check methods fire as before deployment; SAVE completes without errors |
| 8 | Regression | Standard path (p_rb2) unchanged | Select Standard; enter valid shipment; execute | Existing Standard path (Screen 9005) behaviour unchanged; ALV grid shows same data as pre-deployment baseline |
| 9 | Regression | Bulk Upload path (p_rb3) unchanged | Select Bulk Upload; enter valid Excel file path; execute | Existing Bulk Upload (main_controller) behaviour unchanged; success/error messages match pre-deployment baseline |
| 10 | Positive | BUL field visibility when p_rb4 selected | Select "Shipment Change History" on selection screen; observe field group | Bulk Upload file path field is hidden / inactive |
| 11 | Positive | ALV report — sort order | Execute with a shipment that has multiple change records on different dates and times | Most recent change date/time appears at the top row |
| 12 | Positive | ALV report — no editing | Open the change history ALV; click on a cell; attempt to type; look for Insert/Delete row buttons | No cell becomes editable; no data modification is possible |
| 13 | Positive | Screen back navigation | Execute p_rb4 → view report → click Back | Selection screen reappears; s_tknum field still shows the shipment number entered; no dump |
| 14 | Positive | Screen re-entry with different shipment | Execute p_rb4 for shipment A → click Back → clear s_tknum → enter shipment B → execute | Report for shipment B is displayed with correct records; no residual data from shipment A |
| 15 | Authorization (Positive) | Authorized user can execute p_rb4 | Log in as a user with ZLOG_AVAPS / '01'; select p_rb4; enter valid shipment; execute | Report displays without authority error |
| 16 | Negative | Multi-value input (not a range) | Use the select-option multi-value button to enter two individual shipment numbers; execute | Error message: range/multi-value not supported; execution stops |

---

## 8. Open Items

> **⚠️ Items marked 🔴 BLOCKING must be resolved and documented before the first line of feature code is written. Do NOT begin implementation until all BLOCKING items are closed.**

| # | Item | Owner | Status | Priority |
|---|------|-------|--------|----------|
| 1 | **Confirm physical field names and data types** in `ZSCM_REASSIGN_CHANGE_LOGS` via SE11 in the target system. Update the `gty_change_log` type definition (CH-H02) and the SELECT statement in `select_data` with confirmed names. | Developer | Open | 🔴 BLOCKING |
| 2 | **Confirm screen number** for the new history ALV screen (suggested: 9010). Verify it is not already used within `ZLOG_CHNGE_TRUCK_VEND`. | Developer | Open | 🟠 HIGH |
| 3 | **Confirm `CHANGE_TYPE` storage format** — code character or descriptive text. If coded, confirm mapping ('D'→Delivery, 'V'→Vehicle, 'C'→Vendor) and update `build_field_catalog` / `select_data` per Section 5.2. | Business | Open | 🔴 BLOCKING |
| 4 | **Confirm `s_tknum` range requirement** for a future version. Document as backlog item if needed. | Business | Open | 🟡 MEDIUM |
| 5 | **Confirm `ZSCM_REASSIGN_CHANGE_LOGS` is actively populated** by existing save logic. Execute a test save via p_rb1 or p_rb2 and query the table. Document result: records found (✓ proceed) / not found (✗ logging mechanism broken — defer feature). | Developer | Open | 🔴 BLOCKING |
| 6 | **Confirm rate-check methods** are all present in `lcl_change_truck_vend`. Check SE38/SE24. Document: all present (✓ proceed) / missing list (✗ must remediate first). | Developer | Open | 🔴 BLOCKING |
| 7 | **Confirm SAP message class** to be used for new messages (FR-H06a error, FR-H06b error, row-limit warning, ALV creation failure, table unavailable). Assign specific message numbers for each. Update Section 6 with confirmed class/numbers. | Developer | Open | 🟠 HIGH |
| 8 | **Create GUI Status `ZHIST` and Title Bar `ZHIS`** in the development system before Screen 9010 can be activated. Confirm these names are not already taken in the program. | Developer | Open | 🟠 HIGH |

---

## 9. Performance and Data Retention

> **New section in v1.1 (GAP-4.2)**

### 9.1 Database Index

The SELECT in `select_data` filters on the shipment number column of `ZSCM_REASSIGN_CHANGE_LOGS`. If this column is not part of the table's primary key or an existing secondary index, the SELECT will perform a full table scan, which becomes unacceptably slow as the table grows.

**Action required before UAT:**
- Open `ZSCM_REASSIGN_CHANGE_LOGS` in SE11.
- Check existing primary key and secondary indexes.
- If the shipment number column is not indexed, create a secondary index on that column (e.g., index `Z01` with field `TKNUM` / confirmed name).
- Transport the index as part of this feature's workbench request.

### 9.2 Row Count Guard

The `select_data` method issues a warning if the result set exceeds 50,000 rows. This is a soft limit — execution continues. If business analysis determines that individual shipments could routinely have very large change histories (unlikely in a normal logistics environment), the row limit should be reduced or a hard stop introduced.

### 9.3 Data Retention Policy

The FS and this TS do not define a retention policy for `ZSCM_REASSIGN_CHANGE_LOGS`. Before go-live, the business must define:

| Parameter | Decision Needed |
|-----------|----------------|
| Retention period | How many months of change history to keep (recommended: 12–24 months) |
| Archiving approach | SAP Data Archiving (archiving object) or a custom deletion job? |
| Archive access | Should archived records be accessible via a separate report? |

Absent a retention policy, the table will grow unboundedly. With high-volume reassignment activity, it could reach millions of rows within 12–18 months, degrading performance even with an index.

### 9.4 Performance Benchmark Target

| Record Count | Expected ALV Load Time | Acceptability |
|---|---|---|
| Up to 1,000 records  | < 2 seconds  | ✅ Normal |
| 1,000 – 10,000 records | < 5 seconds  | ✅ Acceptable |
| 10,000 – 50,000 records | < 15 seconds | ⚠️ Warn user |
| > 50,000 records | Unpredictable | ⚠️ Warning issued; index is mandatory |

Performance must be tested with realistic data volumes (insert test records if needed) before UAT sign-off.
