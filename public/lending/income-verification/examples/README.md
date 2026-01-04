# Income Verification Document Extraction - Examples

## Overview

Income verification documents (paystubs, W-2s, tax returns) are essential for mortgage underwriting to verify employment, calculate qualifying income, and assess affordability.

## Examples

### Example 001 - Salaried Employee (Semi-Monthly Pay)
- **Employee Type**: Salaried Professional
- **Position**: Senior Software Developer
- **Pay Frequency**: Semi-Monthly (24 pay periods/year)
- **Annual Salary**: $115,000
- **Notable Features**:
  - Fixed salary, no overtime
  - Annual bonus ($10,000)
  - Pre-tax deductions (401k, HSA, FSA)
  - Standard W-2 employee benefits

### Example 002 - Hourly Employee with Variable Income (Bi-Weekly Pay)
- **Employee Type**: Hourly with Overtime
- **Position**: Registered Nurse
- **Pay Frequency**: Bi-Weekly (26 pay periods/year)
- **Hourly Rate**: $33.65/hour
- **Notable Features**:
  - Regular overtime income
  - Shift differential pay
  - On-call compensation
  - Union membership (SEIU)
  - Multiple direct deposit accounts

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | paystub/w2/tax_return/1099/pension | String |
| `pay_period.frequency` | weekly/biweekly/semi_monthly/monthly | String |
| `regular_rate` | Base hourly/salary rate | Decimal |
| `gross_pay` | Total gross earnings for period | Decimal |
| `year_to_date.gross_pay` | YTD gross earnings | Decimal |
| `total_monthly_qualifying` | Calculated qualifying income | Decimal |

## Income Calculation Methods

### Base Income Conversion
| Pay Frequency | Monthly Calculation |
|---------------|---------------------|
| Hourly | Rate x 40 hours x 52 / 12 |
| Weekly | Amount x 52 / 12 |
| Bi-weekly | Amount x 26 / 12 |
| Semi-monthly | Amount x 2 |
| Monthly | As stated |
| Annual | Amount / 12 |

### Variable Income (OT, Bonus, Commission)
- Generally use 2-year average
- Must demonstrate history and likelihood of continuance
- Declining trend requires explanation
- May use YTD average if consistent

## Paystub Requirements for Underwriting

1. **Minimum Documentation**: Most recent 30 days of paystubs
2. **Must Include**:
   - Employer name and address
   - Employee name
   - Pay period dates
   - Gross earnings breakdown
   - Year-to-date totals
   - Deductions itemized

3. **Should Reconcile With**:
   - W-2 (year-end totals)
   - Verification of Employment (VOE)
   - Bank statements (direct deposits)

## Validation Rules

1. Employer information must be verifiable
2. Pay period dates must be consecutive and recent
3. Math must verify (YTD = sum of periods)
4. Deductions should be reasonable for income level
5. YTD totals should align with stated annual income
