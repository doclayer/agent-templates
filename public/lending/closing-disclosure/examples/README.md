# Closing Disclosure (TRID) - Examples

## Overview

The Closing Disclosure (CD) is a 5-page form required by the TILA-RESPA Integrated Disclosure (TRID) rule. It provides final loan terms, closing costs, and must be delivered at least 3 business days before closing.

## Examples

### Example 001 - Purchase Transaction
- **Transaction Type**: Purchase
- **Loan Amount**: $460,000
- **Property**: Single Family Home in Scottsdale, AZ
- **Sale Price**: $575,000
- **Down Payment**: 20%
- **Notable Features**:
  - Mortgage insurance required (LTV > 80% initially)
  - Seller credits applied
  - HOA community
  - Home warranty included

### Example 002 - Rate/Term Refinance
- **Transaction Type**: Refinance
- **Loan Amount**: $580,000
- **Property**: Single Family Home in Bellevue, WA
- **Appraised Value**: $825,000
- **Notable Features**:
  - Lender credits applied ($2,500)
  - No mortgage insurance (LTV ~70%)
  - Payoff of existing mortgage
  - Lower closing costs typical of refinance

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "closing_disclosure" | String |
| `closing_date` | Date of loan closing | YYYY-MM-DD |
| `loan_amount` | Final loan amount | Decimal |
| `interest_rate` | Note rate | Percentage |
| `apr` | Annual Percentage Rate | Percentage |
| `total_closing_costs` | Sum of all closing costs | Decimal |
| `cash_to_close` | Amount borrower brings/receives | Decimal |

## TRID Tolerance Categories

### Zero Tolerance (Cannot Increase)
- Fees paid to lender or mortgage broker
- Transfer taxes
- Services where lender requires specific provider

### 10% Tolerance (Aggregate)
- Recording fees
- Third-party services borrower cannot shop for
- Services from lender's written list

### No Tolerance (Can Increase)
- Prepaid interest
- Property insurance premiums
- Services borrower shopped for (not from lender's list)

## APR Calculation Includes

- Nominal interest rate
- Loan origination fees/points
- Mortgage broker fees
- Required mortgage insurance
- Prepaid finance charges

## Validation Rules

1. Closing date must be at least 3 business days after CD issuance
2. APR must be within 0.125% tolerance of Loan Estimate APR
3. All fees must be itemized and categorized correctly
4. Calculations must balance (closing costs + down payment = loan amount + cash to close)
5. Compare to Loan Estimate for tolerance violations
