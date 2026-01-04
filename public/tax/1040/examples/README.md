# IRS Form 1040 - Field Descriptions

This document describes the fields extracted from IRS Form 1040 (U.S. Individual Income Tax Return).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "1040" for this form |
| `tax_year` | The tax year (e.g., "2024") |
| `form_variant` | Form type: "1040", "1040-SR" (seniors), or "1040-NR" (non-resident) |

## Taxpayer Information

| Field | Description |
|-------|-------------|
| `taxpayer.first_name` | Taxpayer's first name |
| `taxpayer.middle_initial` | Taxpayer's middle initial |
| `taxpayer.last_name` | Taxpayer's last name |
| `taxpayer.ssn` | Social Security Number (masked as XXX-XX-NNNN) |
| `taxpayer.occupation` | Taxpayer's occupation |
| `taxpayer.phone` | Daytime phone number |
| `taxpayer.email` | Email address if provided |

## Spouse Information (if applicable)

| Field | Description |
|-------|-------------|
| `spouse.first_name` | Spouse's first name |
| `spouse.middle_initial` | Spouse's middle initial |
| `spouse.last_name` | Spouse's last name |
| `spouse.ssn` | Spouse's SSN (masked) |
| `spouse.occupation` | Spouse's occupation |

## Address

| Field | Description |
|-------|-------------|
| `address.street` | Street address |
| `address.apt` | Apartment or suite number |
| `address.city` | City |
| `address.state` | Two-letter state code |
| `address.zip` | ZIP code (5 or 9 digits) |
| `address.foreign_country` | Foreign country name (if applicable) |
| `address.foreign_province` | Foreign province/state |
| `address.foreign_postal` | Foreign postal code |

## Filing Status

| Field | Description |
|-------|-------------|
| `filing_status.status` | One of: single, married_filing_jointly, married_filing_separately, head_of_household, qualifying_widow |
| `filing_status.spouse_name_mfs` | Spouse's name if married filing separately |

## Dependents

Array of dependent information:

| Field | Description |
|-------|-------------|
| `dependents[].name` | Dependent's full name |
| `dependents[].ssn` | Dependent's SSN |
| `dependents[].relationship` | Relationship to taxpayer |
| `dependents[].child_tax_credit` | Qualifies for child tax credit |
| `dependents[].credit_for_other_dependents` | Qualifies for other dependent credit |

## Income (Lines 1-9)

| Field | Line | Description |
|-------|------|-------------|
| `income.line_1a_wages` | 1a | Wages, salaries, tips |
| `income.line_1z_total_wages` | 1z | Total wages from all W-2s |
| `income.line_2a_tax_exempt_interest` | 2a | Tax-exempt interest |
| `income.line_2b_taxable_interest` | 2b | Taxable interest |
| `income.line_3a_qualified_dividends` | 3a | Qualified dividends |
| `income.line_3b_ordinary_dividends` | 3b | Ordinary dividends |
| `income.line_4a_ira_distributions` | 4a | IRA distributions |
| `income.line_4b_taxable_ira` | 4b | Taxable IRA amount |
| `income.line_5a_pensions_annuities` | 5a | Pensions and annuities |
| `income.line_5b_taxable_pensions` | 5b | Taxable pension amount |
| `income.line_6a_social_security` | 6a | Social Security benefits |
| `income.line_6b_taxable_ss` | 6b | Taxable Social Security |
| `income.line_7_capital_gain_loss` | 7 | Capital gain or loss |
| `income.line_8_schedule_1_income` | 8 | Additional income from Schedule 1 |
| `income.line_9_total_income` | 9 | Total income |

## Adjustments (Lines 10-11)

| Field | Line | Description |
|-------|------|-------------|
| `adjustments.line_10_schedule_1_adjustments` | 10 | Adjustments from Schedule 1 |
| `adjustments.line_11_adjusted_gross_income` | 11 | Adjusted Gross Income (AGI) |

## Deductions (Lines 12-15)

| Field | Line | Description |
|-------|------|-------------|
| `deductions.line_12_standard_or_itemized` | 12 | Standard or itemized deduction amount |
| `deductions.deduction_type` | - | "standard" or "itemized" |
| `deductions.line_13_qualified_business_income` | 13 | Qualified business income deduction |
| `deductions.line_14_total_deductions` | 14 | Total deductions |
| `deductions.line_15_taxable_income` | 15 | Taxable income |

## Tax and Credits (Lines 16-24)

| Field | Line | Description |
|-------|------|-------------|
| `tax_and_credits.line_16_tax` | 16 | Tax from Tax Table |
| `tax_and_credits.line_19_child_tax_credit` | 19 | Child tax credit |
| `tax_and_credits.line_24_total_tax` | 24 | Total tax |

## Payments (Lines 25-33)

| Field | Line | Description |
|-------|------|-------------|
| `payments.line_25d_total_withholding` | 25d | Total federal withholding |
| `payments.line_26_estimated_payments` | 26 | Estimated tax payments |
| `payments.line_27_earned_income_credit` | 27 | Earned Income Credit (EIC) |
| `payments.line_33_total_payments` | 33 | Total payments |

## Refund or Amount Owed (Lines 34-38)

| Field | Line | Description |
|-------|------|-------------|
| `refund_or_owed.line_34_overpaid` | 34 | Amount overpaid |
| `refund_or_owed.line_35a_refund` | 35a | Amount to be refunded |
| `refund_or_owed.line_35b_routing` | 35b | Bank routing number |
| `refund_or_owed.line_35c_account_type` | 35c | "checking" or "savings" |
| `refund_or_owed.line_37_amount_owed` | 37 | Amount owed |

## Validation

| Field | Description |
|-------|-------------|
| `validation.ssn_format_valid` | SSN matches XXX-XX-XXXX format |
| `validation.math_correct` | Calculations verified |
| `validation.filing_status_selected` | Filing status box checked |
| `validation.signature_present` | Form is signed |

## Formatting Notes

- All monetary amounts are formatted as strings with two decimal places (e.g., "85000.00")
- Dates use ISO 8601 format (YYYY-MM-DD)
- SSNs are masked for privacy (XXX-XX-NNNN, showing only last 4 digits)
- State codes use two-letter abbreviations
