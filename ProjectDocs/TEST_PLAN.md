# Test Plan: Orphaned GL Transactions Report

**Module:** FA_REP_ORPHANED_TRANS  
**Version:** 1.0.0  
**Date:** 2026-03-26

---

## 1. Test Objectives

- Verify query correctly identifies orphaned GL entries
- Validate filtering mechanisms work independently and combined
- Confirm corrections execute atomically with proper logging
- Ensure data integrity and audit trail completeness
- Validate PDF export functionality

---

## 2. Test Scope

**In Scope:**
- Query logic and result accuracy
- Filter functionality (date, type, amount)
- Correction actions (insert bank_trans, void)
- PDF export
- Error handling and user feedback

**Out of Scope:**
- FA core functionality (existing GL/bank_trans posting)
- Legacy banking module integration (future phase)
- Bulk operations (phase 2)

---

## 3. Test Strategy

**Test Approach:** Layered testing
1. **Unit Tests** - Individual class methods
2. **Integration Tests** - Query with database
3. **UI Tests** - Screen rendering and interactions  
4. **Regression Tests** - Against sample datasets

**Tools:**
- PHPUnit for unit/integration tests
- Selenium for UI tests (future)
- Manual verification for PDF output

**Environment:** Development database with test data fixtures

---

## 4. Test Cases

### 4.1 Query Tests

#### TC-1.1.1: Query identifies orphaned GL entries correctly
**Priority:** CRITICAL  
**Setup:** Create test fixtures:
- GL entry with type=1 (Payment) with no matching bank_trans
- GL entry with matching bank_trans (should NOT appear)
- GL entry with type=0 (Journal) touching BANK account (should appear)

**Steps:**
1. Execute OrphanedTransactionsQuery::execute()
2. Verify result count
3. Verify columns returned

**Expected Result:**
- Returns only GL entries without bank_trans (bt.id = NULL)
- Includes journal entries touching bank accounts
- Returns all required columns

**Actual Result:** [TBD - Run test]

---

#### TC-1.1.2: Query returns correct columns
**Priority:** CRITICAL  
**Setup:** 2-3 orphaned GL transactions

**Steps:**
1. Execute query
2. Verify result array keys

**Expected Result:**
- type_no, type, tran_date, reference, gl_line_count, total_amount, orphan_status present

---

#### TC-1.2.1: Summary statistics accurate
**Priority:** HIGH  
**Setup:** Fixtures with known counts and amounts

**Steps:**
1. Call OrphanedTransactionsQuery::getSummary()
2. Compare against manual calculation

**Expected Result:**
- total_orphaned matches COUNT(DISTINCT type_no)
- total_gl_lines matches SUM(COUNT(*))
- total_amount matches SUM(ABS(amount))

---

### 4.2 Filter Tests

#### TC-2.1.1: Date From filter works
**Priority:** HIGH  
**Setup:** GL entries with tran_date: 2026-01-01, 2026-02-01, 2026-03-01

**Steps:**
1. Execute query with filters['date_from'] = '2026-02-01'
2. Verify results

**Expected Result:**
- Returns only entries >= 2026-02-01
- Excludes 2026-01-01 entry

---

#### TC-2.1.2: Date To filter works
**Priority:** HIGH  
**Setup:** Same fixtures as TC-2.1.1

**Steps:**
1. Execute with filters['date_to'] = '2026-02-28'
2. Verify results

**Expected Result:**
- Returns only entries <= 2026-02-28
- Excludes 2026-03-01 entry

---

#### TC-2.1.3: Date range (From AND To) works
**Priority:** HIGH  
**Setup:** Same fixtures

**Steps:**
1. Execute with date_from='2026-02-01' AND date_to='2026-02-28'
2. Verify results

**Expected Result:**
- Returns only February entries
- Excludes January and March

---

#### TC-2.2.1: Transaction type filter works
**Priority:** HIGH  
**Setup:** GL entries: 2 Payments (type=1), 2 Deposits (type=2), 1 Journal (type=0)

**Steps:**
1. Execute with filters['trans_type'] = 1
2. Verify count and types

**Expected Result:**
- Returns only Payment entries (type=1)
- Count = 2

---

#### TC-2.3.1: Amount Min filter works
**Priority:** MEDIUM  
**Setup:** GL entries: $100, $500, $1000, $5000

**Steps:**
1. Execute with filters['min_amount'] = 500
2. Verify results

**Expected Result:**
- Returns entries >= $500
- Excludes $100 entry

---

#### TC-2.3.2: Amount Max filter works
**Priority:** MEDIUM  
**Setup:** Same fixtures

**Steps:**
1. Execute with filters['max_amount'] = 1000
2. Verify results

**Expected Result:**
- Returns entries <= $1000
- Excludes $5000 entry

---

#### TC-2.3.3: Amount range works
**Priority:** MEDIUM  
**Setup:** Same fixtures

**Steps:**
1. Execute with min_amount=400, max_amount=1000
2. Verify results

**Expected Result:**
- Returns $500, $1000
- Excludes $100, $5000

---

### 4.3 Display Tests

#### TC-3.1.1: Results table renders correctly
**Priority:** HIGH  
**Setup:** Execute query with 5 orphaned transactions

**Steps:**
1. Create OrphanedTransactionsScreen with results
2. Render screen
3. Verify HTML output

**Expected Result:**
- HTML table contains all rows
- All columns present (Type#, Type, Date, Reference, GL Lines, Amount, Status, Actions)
- Data formatted correctly (dates, amounts, numbers)
- Action buttons present

---

#### TC-3.2.1: Summary panel displays correct stats
**Priority:** HIGH  
**Setup:** 3 orphaned transactions: $100 + $200 + $300 = $600 total

**Steps:**
1. Render summary panel
2. Verify displayed values

**Expected Result:**
- "Total Orphaned Transactions: 3"
- "Total GL Lines: [actual count]"
- "Total Amount: 600.00"

---

#### TC-3.3.1: Inspect button generates correct URL
**Priority:** MEDIUM  
**Setup:** Results table with 3 transactions

**Steps:**
1. Verify Inspect button href

**Expected Result:**
- href = "?action=inspect&type_no=[TRANS_ID]"

---

#### TC-3.3.2: Correct button generates correct URL
**Priority:** MEDIUM  

**Expected Result:**
- href = "?action=correct&type_no=[TRANS_ID]"

---

### 4.4 Correction Tests

#### TC-4.1.1: Get GL Details retrieves all lines
**Priority:** HIGH  
**Setup:** GL transaction with 3 line items

**Steps:**
1. Call OrphanedTransactionsCorrections::getGLDetails($type_no)
2. Verify returned array

**Expected Result:**
- Returns 3 items
- Each item has: counter, account, amount, memo, etc.
- Ordered by counter ASC

---

#### TC-4.1.2: Insert Missing bank_trans creates entry
**Priority:** CRITICAL  
**Setup:** Orphaned GL transaction: type_no=100, amount=$500, tran_date=2026-03-15

**Steps:**
1. Call OrphanedTransactionsCorrections::insertMissingBankTrans(100, 'Test correction', user_id=1)
2. Query bank_trans table for trans_no=100
3. Verify result

**Expected Result:**
- bank_trans row created with:
  - trans_no=100
  - amount=$500
  - tran_date=2026-03-15
- FK relationship established (bt.trans_no matches gt.type_no)
- Returns success message

---

#### TC-4.1.3: Insert bank_trans transaction rollback on error
**Priority:** CRITICAL  
**Setup:** Same as TC-4.1.2, but corrupt GL data (missing required field)

**Steps:**
1. Call insertMissingBankTrans with corrupt data
2. Verify no bank_trans created
3. Verify correction NOT logged

**Expected Result:**
- bank_trans NOT created
- Error message returned
- Transaction rolled back completely

---

#### TC-4.2.1: Void Transaction deletes GL entries
**Priority:** HIGH  
**Setup:** Orphaned GL transaction type_no=101 with 4 line items

**Steps:**
1. Call OrphanedTransactionsCorrections::voidTransaction(101, 'Corrupted data', user_id=1)
2. Query gl_trans for type_no=101
3. Verify result

**Expected Result:**
- All 4 GL entries deleted
- Correction logged with reason
- Returns success message with count of deleted entries

---

#### TC-4.2.2: Void Transaction creates audit entry
**Priority:** HIGH  
**Setup:** Same as TC-4.2.1

**Steps:**
1. Execute void
2. Query bank_import_corrections for trans_id=101, correction_type='void'
3. Verify entry

**Expected Result:**
- Correction record created with:
  - trans_id=101
  - correction_type='void'
  - before_snapshot=JSON (includes deleted GL entries)
  - reason provided
  - created_by=1
  - created_at populated

---

#### TC-4.3.1: Correction logging captures snapshots
**Priority:** CRITICAL  
**Setup:** Execute insert_missing_bank_trans correction

**Steps:**
1. Query bank_import_corrections
2. Verify before and after snapshots are valid JSON

**Expected Result:**
- before_snapshot is valid JSON with GL transaction details
- after_snapshot is valid JSON with new bank_trans entry
- Can parse and deserialize both

---

### 4.5 Export Tests

#### TC-5.1.1: PDF export generates valid file
**Priority:** HIGH  
**Setup:** Report with 5 filtered results

**Steps:**
1. Call generateOrphanedTransactionsPDF($data, $summary, $company_info)
2. Verify PDF file generated
3. Verify file readable by PDF reader

**Expected Result:**
- PDF file created successfully
- File has content (not empty)
- Contains expected text/tables

---

#### TC-5.1.2: PDF includes summary and table
**Priority:** HIGH  

**Steps:**
1. Generate PDF
2. Extract text from PDF
3. Verify content

**Expected Result:**
- Summary statistics present
- Table with all columns visible
- All data rows included

---

### 4.6 Error Handling Tests

#### TC-6.2.1: Invalid date format handled gracefully
**Priority:** MEDIUM  
**Setup:** Filter form with date_from='invalid'

**Steps:**
1. Submit form
2. Observe error message

**Expected Result:**
- Error message displays: "Invalid date format"
- Query not executed
- User can correct input

---

#### TC-6.2.2: Database connection error handled
**Priority:** MEDIUM  
**Setup:** Simulate DB connection failure

**Steps:**
1. Try to execute query
2. Observe error handling

**Expected Result:**
- User-friendly error message displayed
- System logs detailed error
- No partial updates

---

#### TC-6.2.3: Missing GL transaction error
**Priority:** MEDIUM  
**Setup:** Call inspectTransaction() with non-existent type_no

**Steps:**
1. Execute method
2. Observe result

**Expected Result:**
- Returns empty array
- OR error message: "Transaction not found"

---

## 5. Test Data Requirements

### Fixtures

```sql
-- Orphaned GL entries (no bank_trans)
INSERT INTO gl_trans (type_no, type, tran_date, account, amount, reference)
VALUES 
  (1, 1, '2026-01-15', '1000', 100.00, 'Orphan 1'),
  (2, 2, '2026-02-20', '1000', 250.50, 'Orphan 2'),
  (3, 3, '2026-03-10', '1000', 500.00, 'Orphan 3');

-- Valid GL + bank_trans (for negative test)
INSERT INTO gl_trans (type_no, type, tran_date, account, amount, reference)
VALUES (4, 1, '2026-03-15', '1000', 150.00, 'Valid');
INSERT INTO bank_trans (trans_no, type, tran_date, amount, reference)
VALUES (4, 1, '2026-03-15', 150.00, 'Valid');

-- Journal entry touching bank account
INSERT INTO gl_trans (type_no, type, tran_date, account, amount, reference)
VALUES (5, 0, '2026-03-20', '1200', 75.00, 'Journal to Bank');
INSERT INTO chart_master (account_code, account_type, account_name)
VALUES ('1200', 'BANK', 'Bank Account');
```

---

## 6. Test Execution Schedule

| Phase | Tests | Timeline | Resources |
|-------|-------|----------|-----------|
| Unit | Query, Summary | Week 1 | 1 Dev |
| Integration | Query + DB, Corrections | Week 1-2 | 1 Dev + 1 DBA |
| UI | Display, Filters | Week 2 | 1 QA |
| PDF | Export, Content | Week 2 | 1 QA |
| Regression | All | Week 3 | Full team |

---

## 7. Pass/Fail Criteria

**Module Passes** if:
- All CRITICAL tests pass
- ≥ 90% of HIGH priority tests pass
- ≥ 80% of MEDIUM priority tests pass
- Zero data integrity issues
- Audit trail complete for all corrections

**Module Fails** if:
- Any CRITICAL test fails
- Correction rollback doesn't work
- Audit trail missing
- Query produces incorrect results

---

## 8. Sign-Off

| Role | Name | Date | Sign-off |
|------|------|------|----------|
| QA Lead | [TBD] | | Pending |
| Product Lead | [TBD] | | Pending |

---

## 9. References

- Functional Requirements: FUNCTIONAL_REQUIREMENTS.md
- RTM: RTM.md
- Use Cases: USE_CASE.md
