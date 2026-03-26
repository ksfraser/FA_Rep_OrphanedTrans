# Requirements Traceability Matrix (RTM): Orphaned GL Transactions Report

**Module:** FA_REP_ORPHANED_TRANS  
**Version:** 1.0.0  
**Date:** 2026-03-26

---

## 1. Overview

This RTM maps business requirements (use cases) to functional requirements and implementation components, enabling traceability from business need to test case.

---

## 2. Traceability Matrix

### UC-1: Detect Orphaned GL Entries

| Use Case | Functional Requirement | Implementation | Test Case | Status |
|----------|----------------------|----------------|-----------|--------|
| UC-1 | FR-1.1 (Query Diagnostic) | OrphanedTransactionsQuery::execute() | TC-1.1.1 | ✅ |
| UC-1 | FR-1.2 (Summary Stats) | OrphanedTransactionsQuery::getSummary() | TC-1.2.1 | ✅ |
| UC-1 | FR-2.1 (Date Filter) | Query WHERE tran_date >= from AND tran_date <= to | TC-2.1.1 | ✅ |
| UC-1 | FR-2.2 (Type Filter) | Query WHERE type = filter_value | TC-2.2.1 | ✅ |
| UC-1 | FR-2.3 (Amount Filter) | Query WHERE ABS(SUM(amount)) IN range | TC-2.3.1 | ✅ |
| UC-1 | FR-3.1 (Results Table) | OrphanedTransactionsScreen::renderResultsTable() | TC-3.1.1 | ✅ |
| UC-1 | FR-3.2 (Summary Panel) | OrphanedTransactionsScreen::renderSummary() | TC-3.2.1 | ✅ |

---

### UC-2: Inspect Orphaned Transaction Details

| Use Case | Functional Requirement | Implementation | Test Case | Status |
|----------|----------------------|----------------|-----------|--------|
| UC-2 | FR-4.1.1 (Get GL Details) | OrphanedTransactionsCorrections::getGLDetails() | TC-4.1.1 | ✅ |
| UC-2 | FR-3.3 (Action Button - Inspect) | orphaned_transactions.php?action=inspect | TC-3.3.1 | ✅ |
| UC-2 | FR-6.2 (Error Handling) | Exception handling in detail view | TC-6.2.1 | ✅ |

---

### UC-3: Correct Orphaned Transaction (Insert Missing bank_trans)

| Use Case | Functional Requirement | Implementation | Test Case | Status |
|----------|----------------------|----------------|-----------|--------|
| UC-3 | FR-4.1.1-6 (Insert bank_trans) | OrphanedTransactionsCorrections::insertMissingBankTrans() | TC-4.1.2 | ✅ |
| UC-3 | FR-4.3 (Log Correction) | logCorrection() in Corrections class | TC-4.3.1 | ✅ |
| UC-3 | FR-3.3 (Action Button - Correct) | orphaned_transactions.php?action=correct | TC-3.3.2 | ✅ |

---

### UC-4: Void Orphaned Transaction

| Use Case | Functional Requirement | Implementation | Test Case | Status |
|----------|----------------------|----------------|-----------|--------|
| UC-4 | FR-4.2.1-4 (Void Transaction) | OrphanedTransactionsCorrections::voidTransaction() | TC-4.2.1 | ✅ |
| UC-4 | FR-4.3 (Log Correction) | logCorrection() in Corrections class | TC-4.3.2 | ✅ |

---

### UC-5: Export Report to PDF

| Use Case | Functional Requirement | Implementation | Test Case | Status |
|----------|----------------------|----------------|-----------|--------|
| UC-5 | FR-5.1.1-7 (Export to PDF) | OrphanedTransactionsPDF class + generateOrphanedTransactionsPDF() | TC-5.1.1 | ✅ |
| UC-5 | FR-2.1-3 (Filters preserved in export) | Query executed with filters applied | TC-5.1.2 | ✅ |

---

## 3. Class-to-Requirement Mapping

| Class | Responsibility | Related FR | Methods |
|-------|-----------------|-----------|---------|
| **OrphanedTransactionsQuery** | Execute diagnostic query | FR-1.1, FR-1.2 | execute($filters), getSummary() |
| **OrphanedTransactionsScreen** | Render HTML report | FR-2.1-4, FR-3.1-3 | render(), renderFilterForm(), renderResultsTable(), renderSummary() |
| **OrphanedTransactionsPDF** | Generate PDF export | FR-5.1 | Header(), Footer(), addSummary(), addTransactionsTable(), addNotes() |
| **OrphanedTransactionsCorrections** | Execute corrections | FR-4.1-3 | insertMissingBankTrans(), voidTransaction(), inspectTransaction(), logCorrection() |
| **orphaned_transactions.php** | Page controller | FR-2.4, FR-5.1 | Handles action routing, filter application |

---

## 4. SQL Requirements Traceability

| SQL Feature | Requirement | Query Location | Purpose |
|-------------|-------------|-----------------|---------|
| LEFT JOIN bank_trans | FR-1.1.1 | OrphanedTransactionsQuery::execute() | Find GL without bank_trans |
| WHERE type IN (1,2,3) | FR-1.1.2 | Query line 20-22 | Filter transaction types |
| LIKE 'BANK%' | FR-1.1.3 | Query line 25-26 | Include journal entries touching bank GL |
| SUM(gt.amount) | FR-1.1.4 | Query GROUP BY | Calculate total per transaction |
| bt.id IS NULL | FR-1.1.5 | Query WHERE clause | Identify orphaned entries |
| {TB_PREF} | FR-1.1.6 | All table references | Multi-tenant support |
| Parameterized dates | FR-2.1 | Query WHERE clause | Date range filtering |

---

## 5. UI Component-to-Requirement Mapping

| UI Component | Requirement | Class | Method |
|--------------|-------------|-------|--------|
| Filter Form | FR-2.1-4 | OrphanedTransactionsScreen | renderFilterForm() |
| Summary Panel | FR-3.2 | OrphanedTransactionsScreen | renderSummary() |
| Results Table | FR-3.1, FR-3.3 | OrphanedTransactionsScreen | renderResultsTable() |
| Action Buttons | FR-3.3 | orphaned_transactions.php | action routing |
| PDF Export | FR-5.1 | OrphanedTransactionsPDF | Output() |

---

## 6. Test Coverage Analysis

| Requirement | Test Type | Test Count | Coverage |
|-------------|-----------|-----------|----------|
| FR-1.1 (Query) | Unit + Integration | 4 | 100% |
| FR-1.2 (Summary) | Unit | 1 | 100% |
| FR-2.1-3 (Filters) | Unit + Integration | 6 | 100% |
| FR-3.1-3 (Display) | UI | 3 | 90% |
| FR-4.1-3 (Corrections) | Integration | 6 | 100% |
| FR-5.1 (PDF) | Integration | 2 | 100% |
| FR-6.1-2 (UI/Errors) | UI + Error | 4 | 90% |

**Total Test Cases:** 26  
**Expected Coverage:** 97%

---

## 7. Change Impact Analysis

### If FR-1.1 changes (Query):
- **Impact**: TC-1.1.1, TC-1.2.1, TC-3.1.1 (all query-dependent tests)
- **Action**: Re-run all query and display tests

### If FR-4.1 changes (Insert bank_trans):
- **Impact**: TC-4.1.2, TC-4.3.1 (correction tests)
- **Action**: Re-run correction integration tests

### If FR-6.2 changes (Error Handling):
- **Impact**: All error-path tests
- **Action**: Review error message display tests

---

## 8. Data Flow Traceability

```
User Input (Filters)
    ↓
FR-2.1-4 ← Applied Filters
    ↓
FR-1.1 ← OrphanedTransactionsQuery::execute($filters)
    ↓
Database Query (GL LEFT JOIN bank_trans)
    ↓
FR-1.2 ← OrphanedTransactionsQuery::getSummary()
    ↓
Results Array
    ↓
FR-3.1-2 ← OrphanedTransactionsScreen::render()
    ↓
HTML/PDF Output
    ↓
User Views Report
    ↓
[User selects action]
    ↓
FR-4.1/4.2 ← Correction method called
    ↓
FR-4.3 ← Correction logged
    ↓
Database Updated
```

---

## 9. Gaps and Open Items

| Gap | Severity | Resolution |
|-----|----------|-----------|
| Bulk correction actions not in MVP | LOW | Phase 2 enhancement |
| Mobile UI not fully optimized | LOW | Phase 2 enhancement |
| No in-place edit capability | LOW | Phase 2 enhancement |

---

## 10. Sign-Off

| Role | Name | Date | Status |
|------|------|------|--------|
| Product Owner | [TBD] | | Pending |
| Tech Lead | [TBD] | | Pending |
| QA Lead | [TBD] | | Pending |

---

## 11. References

- [FUNCTIONAL_REQUIREMENTS.md](FUNCTIONAL_REQUIREMENTS.md)
- [TEST_PLAN.md](TEST_PLAN.md)
- [USE_CASE.md](USE_CASE.md)
