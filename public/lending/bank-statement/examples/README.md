# Bank Statement Extraction - Examples

## Overview

Bank statements are critical documents for mortgage underwriting, used to verify assets, income (for self-employed borrowers), and financial stability. The extractor identifies large deposits requiring source documentation, NSF/overdraft patterns, and recurring transactions.

## Examples

### Example 001 - Joint Checking Account
- **Account Type**: Premium Checking (Joint)
- **Institution**: First National Bank
- **Balance**: $26,760.78
- **Period**: September 2024
- **Notable Features**:
  - Regular bi-weekly direct deposits (payroll)
  - No large deposits requiring sourcing
  - No NSF/overdrafts
  - Identifiable recurring payments (mortgage, insurance, auto)

### Example 002 - Individual Savings Account
- **Account Type**: High-Yield Savings (Individual)
- **Institution**: Pacific Coast Credit Union
- **Balance**: $72,752.75
- **Period**: August 2024
- **Notable Features**:
  - Large deposits requiring source documentation ($20,000)
  - Wire transfer from family trust
  - Tax refund deposit
  - Account used for asset accumulation

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "bank_statement" | String |
| `account_type` | checking/savings/money_market/cd | String |
| `beginning_balance` | Opening balance | Decimal |
| `ending_balance` | Closing balance | Decimal |
| `average_balance` | Average daily balance | Decimal |
| `total_deposits` | Sum of all deposits | Decimal |
| `large_deposit` | Deposit exceeds threshold | Boolean |

## Large Deposit Thresholds

| Loan Type | Threshold |
|-----------|-----------|
| Fannie Mae | > 50% of monthly qualifying income |
| Freddie Mac | > 50% of monthly income |
| FHA | Cumulative > 1% of sale price |

## Acceptable Large Deposit Sources

- Tax refund (with return/transcript)
- Gift (with gift letter and donor ability documentation)
- Sale of asset (with bill of sale)
- Bonus/commission (with employer verification)
- Transfer from own account (with paper trail)
- Inheritance (with estate documentation)

## NSF/Overdraft Analysis

| Pattern | Underwriting Impact |
|---------|---------------------|
| None | Favorable |
| Occasional (1-2 in 12 months) | May be acceptable with explanation |
| Frequent (3+ in 12 months) | Red flag - may require additional reserves |

## Validation Rules

1. Statement must be from a recognized financial institution
2. Account holder name must match borrower name
3. All pages must be present and consecutive
4. Beginning/ending balances must reconcile with transactions
5. Statement period must be recent (typically within 60-90 days)
