# Bank Reconciliation Examples

This directory contains examples for the Bank Reconciliation agent template. The agent extracts structured data from bank reconciliation statements including book balance, bank balance, outstanding items, and reconciling differences.

## Expected Output Fields

The JSON output should include the following sections:

- `document_type`: Always "bank_reconciliation"
- `reconciliation_date`: Date reconciliation was prepared (YYYY-MM-DD)
- `prepared_by`: Name of preparer
- `reviewed_by`: Name of reviewer
- `account_info`: Bank account details (company, bank, account number, type, currency)
- `bank_statement`: Bank statement balances and activity
- `book_balance`: General ledger balance information
- `reconciliation`: Detailed reconciling items including:
  - `adjustments_to_bank`: Deposits in transit, outstanding checks, bank errors
  - `adjustments_to_books`: Bank charges, interest earned, NSF checks, electronic transfers
- `reconciled_balance`: Final adjusted balances and reconciliation status
- `outstanding_items_aging`: Aging of outstanding items
- `required_journal_entries`: Journal entries needed to adjust books
- `approvals`: Signature and approval status
- `validation`: Validation flags for reconciliation quality

## Formatting Guidelines

- Use ISO 8601 format for dates (YYYY-MM-DD)
- Include currency symbols in amounts (e.g., "$1,234.56")
- Mask sensitive account numbers (e.g., "XXXX-1234")
- Use positive amounts for deposits/additions, amounts for withdrawals/deductions

## Example Coverage

The examples cover:
1. **Standard monthly reconciliation**: Typical business checking account with outstanding checks and deposits in transit
2. **Complex reconciliation**: Multiple adjustments, NSF checks, bank errors, and required journal entries

## Common Pitfalls

- Ensure outstanding checks and deposits in transit sum correctly
- Verify that adjusted bank balance equals adjusted book balance when reconciled
- Check that aging buckets are properly calculated
- Confirm all required journal entries are captured
