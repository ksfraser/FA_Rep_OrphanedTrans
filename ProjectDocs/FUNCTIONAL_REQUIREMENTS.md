# Functional Requirements: Orphaned GL Transactions Report

**Module:** FA_REP_ORPHANED_TRANS  
**Version:** 1.0.0  
**Date:** 2026-03-26

---

## 1. Overview

This document specifies the functional requirements for the Orphaned GL Transactions Report module, which detects and reports GL entries without matching bank transaction records.

---

## 2. Feature Requirements

### FR-1: Query and Data Retrieval

**ID:** FR-1.1 - Execute Diagnostic Query  
**Priority:** CRITICAL  
**Description:** System shall execute a diagnostic SQL query to identify all GL entries without matching bank_trans entries.

**Requirements:**
- FR-1.1.1: Query shall JOIN `gl_trans` LEFT to `bank_trans` on `bt.trans_no = gt.type_no`
- FR-1.1.2: Query shall filter for transaction types: `BT_BANK_PAYMENT (1)`, `BT_BANK_DEPOSIT (2)`, `BT_BANK_TRANSFER (3)`
- FR-1.1.3: Query shall include journal entries where `account_type LIKE 'BANK%'` in `chart_master`
- FR-1.1.4: Query shall return: type_no, type, tran_date, reference, count(*) as gl_line_count, SUM(amount)
- FR-1.1.5: Query shall return orphan_status: 'NO_BANK_TRANS' when bt.id IS NULL
- FR-1.1.6: Use table prefix parameterization `{TB_PREF}` for multi-tenant support

**Acceptance Criteria:**
- ✅ Query executes without syntax errors
- ✅ Results include all orphaned GL entries
- ✅ No false positives (entries with bank_trans not included)
- ✅ Performance: < 5 seconds for 10,000 transactions

---

**ID:** FR-1.2 - Calculate Summary Statistics  
**Priority:** HIGH  
**Description:** System shall calculate and cache summary statistics for the report.

**Requirements:**
- FR-1.2.1: Count total orphaned transactions
- FR-1.2.2: Sum total GL lines across all orphaned transactions
- FR-1.2.3: Sum total amount of all orphaned transactions
- FR-1.2.4: Count distinct transaction types represented

**Acceptance Criteria:**
- ✅ Summary stats match query results
- ✅ Stats recalculated when data changes
- ✅ Null handling for empty result sets

---

### FR-2: Filter and Search

**ID:** FR-2.1 - Date Range Filter  
**Priority:** HIGH  
**Description:** System shall provide optional date range filtering on transaction dates.

**Requirements:**
- FR-2.1.1: Provide "Date From" input (optional)
- FR-2.1.2: Provide "Date To" input (optional)
- FR-2.1.3: Both dates optional (show all if not specified)
- FR-2.1.4: Filter applied to `gt.tran_date` column
- FR-2.1.5: Support YYYY-MM-DD format

**Acceptance Criteria:**
- ✅ Date filters work independently or together
- ✅ Date validation prevents invalid input
- ✅ Filtering accurate (boundary inclusive: DATE >= from AND DATE <= to)

---

**ID:** FR-2.2 - Transaction Type Filter  
**Priority:** MEDIUM  
**Description:** System shall provide dropdown filter for transaction type.

**Requirements:**
- FR-2.2.1: Dropdown shows: "All Types", "Journal (0)", "Bank Payment (1)", "Bank Deposit (2)", "Bank Transfer (3)"
- FR-2.2.2: Default selection: "All Types"
- FR-2.2.3: Filter applied to `gt.type` column (equality match)

**Acceptance Criteria:**
- ✅ All transaction types selectable
- ✅ Filter works correctly
- ✅ Default behavior shows all types

---

**ID:** FR-2.3 - Amount Range Filter  
**Priority:** MEDIUM  
**Description:** System shall provide optional amount range filtering.

**Requirements:**
- FR-2.3.1: Provide "Minimum Amount" input (optional, numeric, 2 decimals)
- FR-2.3.2: Provide "Maximum Amount" input (optional, numeric, 2 decimals)
- FR-2.3.3: Filter applied to `ABS(SUM(gt.amount))`
- FR-2.3.4: Support currency formatting (decimal separator)

**Acceptance Criteria:**
- ✅ Amount filters numeric validation
- ✅ Filters applied to absolute values
- ✅ Range logic correct (MIN <= amount <= MAX)

---

**ID:** FR-2.4 - Apply/Reset Filters  
**Priority:** HIGH  
**Description:** System shall provide buttons to apply or reset all filters.

**Requirements:**
- FR-2.4.1: "Apply Filters" button submits query with all filter values
- FR-2.4.2: "Clear" button resets all filter inputs to defaults
- FR-2.4.3: Page reloads with new filter applied

**Acceptance Criteria:**
- ✅ Buttons functional and responsive
- ✅ Filters persist in URL/session
- ✅ Results update immediately

---

### FR-3: Display and Rendering

**ID:** FR-3.1 - Results Table  
**Priority:** CRITICAL  
**Description:** System shall display query results in an HTML table with specified columns.

**Requirements:**
- FR-3.1.1: Display columns: Type#, Type, Date, Reference, GL Lines, Amount, Status, Actions
- FR-3.1.2: Status column shows badge "NO_BANK_TRANS" (red/danger)
- FR-3.1.3: Amount column formatted: number_format(amount, 2)
- FR-3.1.4: Date column formatted: YYYY-MM-DD
- FR-3.1.5: Type column shows human-readable name (Journal, Bank Payment, etc.)
- FR-3.1.6: Rows sortable by clicking column headers (future enhancement)

**Acceptance Criteria:**
- ✅ All columns display correctly
- ✅ Formatting consistent across rows
- ✅ Table renders with sample data

---

**ID:** FR-3.2 - Summary Panel  
**Priority:** HIGH  
**Description:** System shall display summary statistics above results table.

**Requirements:**
- FR-3.2.1: Render table with keys: "Total Orphaned Transactions", "Total GL Lines", "Total Amount", "Transaction Types"
- FR-3.2.2: Values bold and right-aligned
- FR-3.2.3: Amount formatted as currency
- FR-3.2.4: Show "No orphaned transactions found" message if empty

**Acceptance Criteria:**
- ✅ Summary panel visible and readable
- ✅ Stats match query results
- ✅ Empty state handled gracefully

---

**ID:** FR-3.3 - Action Buttons  
**Priority:** HIGH  
**Description:** System shall display action buttons for each transaction row.

**Requirements:**
- FR-3.3.1: "Inspect" button opens detailed view (INSPECT action)
- FR-3.3.2: "Correct" button opens correction dialog (CORRECT action)
- FR-3.3.3: Buttons styled as secondary/tertiary buttons
- FR-3.3.4: Buttons pass trans_id via URL parameter

**Acceptance Criteria:**
- ✅ Buttons functional and clickable
- ✅ URLs correct (transaction ID passed)
- ✅ Actions trigger next workflow step

---

### FR-4: Corrections and Actions

**ID:** FR-4.1 - Insert Missing bank_trans  
**Priority:** CRITICAL  
**Description:** System shall create missing bank_trans entry from GL data.

**Requirements:**
- FR-4.1.1: Derive bank_trans.trans_no = gl_trans.type_no
- FR-4.1.2: Derive bank_trans.type = gl_trans.type
- FR-4.1.3: Derive bank_trans.tran_date = gl_trans.tran_date
- FR-4.1.4: Derive bank_trans.amount = SUM(gl_trans.amount)
- FR-4.1.5: Derive bank_trans.reference from gl_trans.reference
- FR-4.1.6: Wrap in SQL transaction (BEGIN/COMMIT/ROLLBACK)
- FR-4.1.7: Log correction with before/after snapshot
- FR-4.1.8: Return success/error message to user

**Acceptance Criteria:**
- ✅ bank_trans entry created with correct values
- ✅ FK relationship established (bt.trans_no matches gt.type_no)
- ✅ Correction logged with timestamp, user, reason
- ✅ Rollback on failure (no partial update)

---

**ID:** FR-4.2 - Void Transaction  
**Priority:** HIGH  
**Description:** System shall delete GL entries for orphaned transaction.

**Requirements:**
- FR-4.2.1: Delete all gl_trans rows matching type_no
- FR-4.2.2: Log void action with before snapshot (all GL entries)
- FR-4.2.3: Capture user reason for void
- FR-4.2.4: Store correction record in bank_import_corrections table

**Acceptance Criteria:**
- ✅ GL entries deleted
- ✅ Correction recorded with reason
- ✅ Audit trail complete

---

**ID:** FR-4.3 - Correction Logging  
**Priority:** CRITICAL  
**Description:** System shall log all corrections with audit trail.

**Requirements:**
- FR-4.3.1: Store in `bank_import_corrections` table
- FR-4.3.2: Fields: trans_id, correction_type, before_snapshot (JSON), after_snapshot (JSON), reason, created_by, created_at
- FR-4.3.3: Snapshots capture all affected data before/after
- FR-4.3.4: User ID captured from session
- FR-4.3.5: Timestamp automatically set to NOW()

**Acceptance Criteria:**
- ✅ Correction records created
- ✅ JSON snapshots valid and complete
- ✅ Correction history retrievable per transaction

---

### FR-5: Export and Reporting

**ID:** FR-5.1 - Export to PDF  
**Priority:** HIGH  
**Description:** System shall export visible report data to PDF file.

**Requirements:**
- FR-5.1.1: Generate TCPDF with current filtered results
- FR-5.1.2: Include report header: title, report date, company info
- FR-5.1.3: Include summary section with statistics
- FR-5.1.4: Include results table with all columns
- FR-5.1.5: Include footer: page numbers, notes
- FR-5.1.6: Filename: `orphaned_transactions_YYYYMMDD_HHMMSS.pdf`
- FR-5.1.7: Download to browser (not save to server)

**Acceptance Criteria:**
- ✅ PDF generated without errors
- ✅ Contains all visible data
- ✅ Professional formatting and readability
- ✅ File downloads to user machine

---

**ID:** FR-5.2 - Export to CSV  
**Priority:** MEDIUM  
**Description:** System shall export results to CSV format.

**Requirements:**
- FR-5.2.1: Generate CSV with same columns as table
- FR-5.2.2: Include header row
- FR-5.2.3: Use comma delimiter
- FR-5.2.4: Quote text fields
- FR-5.2.5: Filename: `orphaned_transactions_YYYYMMDD_HHMMSS.csv`

**Acceptance Criteria:**
- ✅ CSV generated correctly
- ✅ Opens in Excel/Sheets without import dialogs
- ✅ All data intact

---

### FR-6: User Interface

**ID:** FR-6.1 - Responsive Design  
**Priority:** MEDIUM  
**Description:** Interface shall work on desktop and tablet viewports.

**Requirements:**
- FR-6.1.1: CSS responsive layout for screens 768px+
- FR-6.1.2: Table scrollable horizontally on small screens
- FR-6.1.3: Buttons stack vertically on mobile

**Acceptance Criteria:**
- ✅ Layouts render correctly at 1024px, 768px
- ✅ No broken elements

---

**ID:** FR-6.2 - Error Handling  
**Priority:** HIGH  
**Description:** System shall display clear error messages.

**Requirements:**
- FR-6.2.1: Form validation errors shown inline
- FR-6.2.2: Database errors shown with user-friendly message
- FR-6.2.3: Correction failures show rollback confirmation
- FR-6.2.4: Messages include actionable guidance

**Acceptance Criteria:**
- ✅ All error cases handled
- ✅ Messages clear and helpful

---

## 3. Non-Functional Requirements

| Requirement | Specification |
|-------------|---------------|
| **Performance** | Report loads < 5 seconds for 10K+ rows |
| **Scalability** | Query uses indexed columns (type_no, tran_date, type) |
| **Security** | SQL injection prevention via parameterized queries, user privilege checks |
| **Availability** | 99% uptime during business hours |
| **Maintainability** | Code documented, modular, testable classes |
| **Compliance** | Audit trail capture for all corrections, no data deletion without logging |

---

## 4. Constraints

- Must use FrontAccounting database schema (FA 2.4.19)
- Must support multi-tenant (TB_PREF variable)
- Must not modify existing FA modules or tables (except bank_import_corrections table)
- TCPDF library must be available in FA installation

---

## 5. Dependencies

- FrontAccounting 2.4.19+
- PHP 7.3+
- MySQL 5.0+
- TCPDF library (FA includes)
- Database table: `bank_import_corrections` (to be created)

---

## 6. Related Documents

- [USE_CASE.md](USE_CASE.md) — User stories and use cases
- [TEST_PLAN.md](TEST_PLAN.md) — Test strategy and test cases
- [RTM.md](RTM.md) — Requirements traceability matrix
