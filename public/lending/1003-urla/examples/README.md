# Form 1003 URLA - Field Descriptions

## Overview

The Uniform Residential Loan Application (URLA), also known as Fannie Mae Form 1003 or Freddie Mac Form 65, is the standard mortgage application form used by most lenders in the United States.

## Key Fields

### Document Identification

| Field | Description | Format |
|-------|-------------|--------|
| `document_type` | Always "1003_urla" | String |
| `form_version` | "legacy" or "redesigned_2020" | String |

### Lender Information

| Field | Description | Format |
|-------|-------------|--------|
| `lender_name` | Name of the lending institution | String |
| `lender_nmls` | Lender's NMLS ID number | Numeric string |
| `loan_originator` | Loan officer name | String |
| `lo_nmls` | Loan officer's NMLS ID | Numeric string |
| `loan_number` | Internal loan/case number | String |

### Section 1: Borrower Information

| Field | Description | Format |
|-------|-------------|--------|
| `first_name` | Borrower's legal first name | String |
| `middle_name` | Borrower's middle name | String |
| `last_name` | Borrower's legal last name | String |
| `suffix` | Name suffix (Jr, Sr, III, etc.) | String |
| `ssn` | Social Security Number (masked) | XXX-XX-NNNN |
| `date_of_birth` | Date of birth | YYYY-MM-DD |
| `citizenship` | Citizenship status | us_citizen/permanent_resident/non_permanent_resident |
| `marital_status` | Marital status | married/separated/unmarried |
| `dependents_count` | Number of dependents | Numeric string |
| `dependents_ages` | Ages of dependents | Comma-separated |

### Section 2: Financial Assets

| Field | Description | Format |
|-------|-------------|--------|
| `institution` | Bank or financial institution name | String |
| `account_type` | Type of account | checking/savings/money_market/cd |
| `account_number` | Account number (masked) | String |
| `balance` | Current account balance | Decimal (NNNN.NN) |
| `total_assets` | Sum of all assets | Decimal |

### Section 3: Liabilities

| Field | Description | Format |
|-------|-------------|--------|
| `creditor` | Name of creditor | String |
| `account_type` | Type of liability | revolving/installment/mortgage/other |
| `unpaid_balance` | Outstanding balance | Decimal |
| `monthly_payment` | Monthly payment amount | Decimal |
| `to_be_paid_off` | Will be paid off at closing | Boolean |

### Section 4: Employment and Income

| Field | Description | Format |
|-------|-------------|--------|
| `employer_name` | Current employer name | String |
| `employer_address` | Employer full address | String |
| `position_title` | Job title | String |
| `start_date` | Employment start date | YYYY-MM-DD |
| `employment_type` | Employment classification | employed/self_employed |
| `base_monthly` | Monthly base salary | Decimal |
| `overtime_monthly` | Monthly overtime (2yr avg) | Decimal |
| `bonus_monthly` | Monthly bonus (2yr avg) | Decimal |
| `commission_monthly` | Monthly commission (2yr avg) | Decimal |
| `total_monthly` | Total monthly qualifying income | Decimal |

### Section 5: Loan and Property

| Field | Description | Format |
|-------|-------------|--------|
| `loan_purpose` | Purpose of the loan | purchase/refinance/construction/other |
| `loan_amount` | Requested loan amount | Decimal |
| `loan_term_months` | Loan term in months | Numeric |
| `interest_rate` | Interest rate (if known) | Percentage |
| `loan_type` | Loan program type | conventional/fha/va/usda/other |
| `amortization_type` | Amortization method | fixed/arm/gpm/other |
| `property_value` | Appraised or estimated value | Decimal |
| `property_type` | Type of property | single_family/condo/multi_unit/manufactured |
| `occupancy` | Intended use | primary_residence/second_home/investment |

### Section 6: Declarations

All declaration fields are Boolean (true/false):
- `outstanding_judgments` - Any outstanding judgments
- `bankruptcy_past_7_years` - Bankruptcy in last 7 years
- `foreclosure_past_7_years` - Foreclosure in last 7 years
- `lawsuit_party` - Party to a lawsuit
- `loan_default` - Defaulted on any loan
- `alimony_child_support` - Obligated to pay alimony/child support
- `borrowed_down_payment` - Down payment is borrowed

### Calculated Ratios

| Field | Description | Calculation |
|-------|-------------|-------------|
| `ltv` | Loan-to-Value ratio | (Loan Amount / Property Value) x 100 |
| `dti_front` | Front-end DTI | (Housing Expense / Gross Income) x 100 |
| `dti_back` | Back-end DTI | (Total Debt / Gross Income) x 100 |

## Validation Rules

1. **SSN Format**: Must be masked as XXX-XX-NNNN (last 4 digits visible)
2. **Dates**: All dates in ISO 8601 format (YYYY-MM-DD)
3. **Currency**: All monetary values as decimals with 2 decimal places
4. **State Codes**: Two-letter US state abbreviations
5. **ZIP Codes**: 5-digit or 9-digit (NNNNN or NNNNN-NNNN)

## Common LTV Limits

| Loan Type | Max LTV (Primary) | Max LTV (Investment) |
|-----------|-------------------|---------------------|
| Conventional | 97% | 85% |
| FHA | 96.5% | N/A |
| VA | 100% | N/A |
| USDA | 100% | N/A |
