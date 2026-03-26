# Use Case: Orphaned GL Transactions Report

**Module:** FA_REP_ORPHANED_TRANS  
**Version:** 1.0.0  
**Date:** 2026-03-26  
**Status:** Active

---

## 1. Executive Summary

The Orphaned GL Transactions Report identifies and reports on General Ledger (GL) entries that:
- Have no corresponding bank transaction (`bank_trans`) entry
- Are related to banking operations (payments, deposits, transfers, or journal entries touching bank accounts)

This report is critical for data integrity auditing as orphaned GL entries represent incomplete transactions that balance incorrectly and create confusion in financial reporting.

---

## 2. Business Problem

### Issue Description
During bank import operations, GL entries may be created without corresponding `bank_trans` records due to:
- Import process failures mid-transaction
- Missing error handling and rollback mechanisms
- SQLite transaction isolation issues
- System crashes during transaction processing

### Impact
- **Financial Reporting**: Inaccurate bank reconciliation
- **Audit Trail**: Incomplete transaction history
- **Data Quality**: Corrupted transaction records
- **Compliance**: Unable to trace transactions end-to-end

### Frequency & Severity
- **Frequency**: Observed in production after failed imports
- **Severity**: CRITICAL — affects financial accuracy
- **Scope**: Affects all bank payments, deposits, and transfers

---

## 3. User Stories

### UC-1: Detect Orphaned GL Entries
**As a** Bank Import Administrator  
**I want to** identify all GL entries without matching bank_trans records  
**So that** I can assess data corruption extent

**Preconditions:**
- User has access to banking reports
- Database contains GL and bank_trans tables
- User has FA privilege level to access reports

**Flow:**
1. Administrator opens Orphaned GL Transactions Report
2. System queries GL entries: `type IN (PAYMENT, DEPOSIT, TRANSFER, JOURNAL) AND NO bank_trans`
3. System displays results with summary statistics
4. Administrator filters by date range, type, amount to narrow scope

**Postconditions:**
- Report populated with orphaned transactions
- Summary statistics available
- Filtering options operational

---

### UC-2: Inspect Orphaned Transaction Details
**As a** Bank Import Auditor  
**I want to** view complete GL entry details for an orphaned transaction  
**So that** I can understand what was posted and determine correction strategy

**Flow:**
1. User selects "Inspect" on a transaction row
2. System displays all GL lines for that transaction:
   - Account codes and names
   - Amounts and references
   - Dimensions and tags
   - Original import date
3. System shows related bank_trans status (IF exists)
4. System shows complete transaction history/corrections

**Postconditions:**
- Full transaction details visible
- User can decide on correction action

---

### UC-3: Correct Orphaned Transaction (Insert Missing bank_trans)
**As a** Financial Manager  
**I want to** insert missing bank_trans entry for orphaned GL  
**So that** transaction integrity is restored

**Flow:**
1. User selects transaction
2. User chooses "Insert Missing bank_trans"
3. System pre-fills bank_trans fields from GL data:
   - Trans_no from GL type_no
   - Amount from GL SUM(amount)
   - Date from GL tran_date
   - Reference from GL reference
4. User confirms or edits details
5. System wraps in SQL transaction (BEGIN/COMMIT/ROLLBACK)
6. System posts corrective entry with audit trail
7. System logs correction with before/after snapshots

**Postconditions:**
- bank_trans entry created
- Correction logged with reason
- GL and bank_trans now matched

---

### UC-4: Void Orphaned Transaction
**As a** Financial Manager  
**I want to** completely void an orphaned GL transaction  
**So that** corrupted data doesn't propagate to financial reports

**Flow:**
1. User selects transaction marked for removal
2. User chooses "Void Transaction"
3. System displays summary of GL entries to be deleted
4. User confirms reason for void
5. System deletes GL entries (or marks as void status)
6. System logs void action with before snapshot
7. System removes from GL journal

**Postconditions:**
- GL entries removed/marked void
- Correction recorded
- Void audit trail captured

---

### UC-5: Export Report to PDF
**As a** Auditor  
**I want to** export the report to PDF format  
**So that** I can archive and distribute to stakeholders

**Flow:**
1. User applies filters as needed
2. User clicks "Export PDF"
3. System generates TCPDF including:
   - Report header with date/time
   - Summary statistics section
   - Detailed table of orphaned transactions
   - Company info footer
4. System downloads PDF to user's computer
5. File named: `orphaned_transactions_YYYYMMDD_HHMMSS.pdf`

**Postconditions:**
- PDF file generated and downloaded
- Contains all visible report data
- Suitable for archival or distribution

---

## 4. Actors

| Actor | Role | Interaction |
|-------|------|-------------|
| **Bank Import Admin** | Operates FA banking module | Runs report, interprets results |
| **Financial Manager** | Reviews and corrects entries | Executes correction actions |
| **Auditor** | Validates data integrity | Inspects, exports, archives reports |
| **System (FA)** | Automated GL/bank_trans posting | Posts corrections, logs actions |

---

## 5. Success Criteria

✅ **Functional**
- Report retrieves all orphaned GL entries accurately  
- Filtering works by date range, type, amount
- Corrections execute atomically (all-or-nothing)
- Correction logging captures full context

✅ **Performance**
- Report loads in < 5 seconds for 10K+ transactions
- Correction action completes in < 2 seconds
- PDF export in < 10 seconds

✅ **Usability**
- Filter UI intuitive and responsive
- Error messages clear and actionable
- Correction confirmations explicit

✅ **Audit**
- All actions logged with timestamp, user, reason
- Before/after snapshots stored as JSON
- Correction history accessible per transaction

---

## 6. Acceptance Criteria

- [ ] AC1: Query correctly identifies GL entries with `bt.id IS NULL`
- [ ] AC2: Summary statistics accurate (count, total amount, transaction types)
- [ ] AC3: Date filters work independently (from, to, or both)
- [ ] AC4: Amount filters support currency values (min, max range)
- [ ] AC5: Transaction type filter shows all 4 types (Journal, Payment, Deposit, Transfer)
- [ ] AC6: "Inspect" button opens detail view with all GL lines
- [ ] AC7: "Insert bank_trans" creates entry and updates FK relationship
- [ ] AC8: "Void" removes GL entries and logs reason
- [ ] AC9: Corrections wrapped in SQL transaction (rollback on error)
- [ ] AC10: PDF export includes summary, table, company info, date/time

---

## 7. Related Documentation

- [FUNCTIONAL_REQUIREMENTS.md](FUNCTIONAL_REQUIREMENTS.md) — Detailed feature specifications
- [TEST_PLAN.md](TEST_PLAN.md) — Test strategy and test cases
- [RTM.md](RTM.md) — Requirements traceability matrix

---

## 8. Revision History

| Date | Version | Author | Notes |
|------|---------|--------|-------|
| 2026-03-26 | 1.0.0 | System | Initial use case document created |
