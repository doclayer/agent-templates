# Form 1005 VOE (Verification of Employment) - Examples

## Overview

The Verification of Employment (VOE), also known as Fannie Mae Form 1005 or Freddie Mac Form 90, is used by lenders to verify a borrower's employment status, income, and probability of continued employment directly with the employer.

## Examples

### Example 001 - Salaried Technology Professional
- **Employee**: Senior Network Engineer
- **Pay Type**: Annual salary ($125,000/year)
- **Pay Frequency**: Semi-monthly
- **Employment Duration**: 5+ years
- **Status**: Currently employed, full-time
- **Notable**: Includes overtime and bonus income

### Example 002 - Hourly Healthcare Worker
- **Employee**: Registered Nurse (ICU)
- **Pay Type**: Hourly rate ($42.50/hour)
- **Pay Frequency**: Bi-weekly
- **Employment Duration**: 7+ years
- **Status**: Currently employed, full-time
- **Notable**: Includes overtime, shift differential, and scheduled pay increase

## Key Fields

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "1005_voe" | String |
| `verification_type` | "current" or "previous" | String |
| `employment_date_start` | First day of employment | YYYY-MM-DD |
| `employment_type` | full_time/part_time/seasonal/contract | String |
| `pay_frequency` | weekly/biweekly/semi_monthly/monthly | String |
| `current_gross_base.amount` | Base pay rate | Decimal |
| `current_gross_base.period` | per_hour/per_week/per_month/per_year | String |

## Income Calculation Methods

| Pay Frequency | Monthly Calculation |
|---------------|---------------------|
| Hourly | Rate x Hours/week x 52 / 12 |
| Weekly | Amount x 52 / 12 |
| Bi-weekly | Amount x 26 / 12 |
| Semi-monthly | Amount x 2 |
| Monthly | As stated |
| Annual | Amount / 12 |

## Validation Rules

1. Employer must sign and date the form
2. Employment dates must be verified
3. Income amounts must be documented with YTD totals
4. Probability of continued employment must be indicated
5. For variable income (OT, bonus, commission), typically use 2-year average
