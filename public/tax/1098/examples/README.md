# IRS Form 1098 - Field Descriptions

This document describes the fields extracted from IRS Form 1098 (Mortgage Interest Statement).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "1098" for this form |
| `tax_year` | The tax year (e.g., "2024") |
| `form_variant` | Form type: "1098", "1098-E", "1098-T", or "1098-C" |
| `corrected` | Boolean indicating if this is a corrected form |

## Lender (Recipient) Information

| Field | Description |
|-------|-------------|
| `lender.name` | Lender/recipient's name |
| `lender.address.street` | Street address |
| `lender.address.city` | City |
| `lender.address.state` | Two-letter state code |
| `lender.address.zip` | ZIP code |
| `lender.tin` | Taxpayer Identification Number (masked: XX-XXXXXXX) |
| `lender.phone` | Phone number if shown |

## Borrower (Payer) Information

| Field | Description |
|-------|-------------|
| `borrower.name` | Borrower/payer's name |
| `borrower.address.street` | Street address |
| `borrower.address.city` | City |
| `borrower.address.state` | Two-letter state code |
| `borrower.address.zip` | ZIP code |
| `borrower.tin` | SSN or EIN (masked: XXX-XX-NNNN) |
| `borrower.account_number` | Loan/account number |

## Mortgage Information (Boxes 1-11)

| Field | Box | Description |
|-------|-----|-------------|
| `mortgage_info.box_1_mortgage_interest` | 1 | Mortgage interest received from payer/borrower |
| `mortgage_info.box_2_outstanding_principal` | 2 | Outstanding mortgage principal as of Jan 1 or origination |
| `mortgage_info.box_3_origination_date` | 3 | Mortgage origination date (YYYY-MM-DD) |
| `mortgage_info.box_4_refund_overpaid_interest` | 4 | Refund of overpaid interest |
| `mortgage_info.box_5_mortgage_insurance_premiums` | 5 | Mortgage insurance premiums (PMI, MIP, guarantee fees) |
| `mortgage_info.box_6_points_paid` | 6 | Points paid on purchase of principal residence |
| `mortgage_info.box_7_property_address_different` | 7 | Checkbox: property address differs from borrower address |
| `mortgage_info.box_8_property_address` | 8 | Property address or description if Box 7 checked |
| `mortgage_info.box_9_properties_securing_mortgage` | 9 | Number of properties securing the mortgage |
| `mortgage_info.box_10_other` | 10 | Other information (real estate taxes, insurance from escrow) |
| `mortgage_info.box_11_acquisition_date` | 11 | Acquisition date (for mortgages after 12/15/2017) |

## Property Information

| Field | Description |
|-------|-------------|
| `property.address` | Property address if different from borrower |
| `property.is_primary_residence` | Whether this is the primary residence |
| `property.number_of_units` | Number of units if multi-family property |

## Deduction Information

| Field | Description |
|-------|-------------|
| `deduction_info.total_deductible_interest` | Total potentially deductible interest |
| `deduction_info.acquisition_debt_limit_applies` | Whether acquisition debt limit applies |
| `deduction_info.home_equity_debt_limit_applies` | Whether home equity debt limit applies |
| `deduction_info.notes` | Array of notes about deductibility |

## Validation

| Field | Description |
|-------|-------------|
| `validation.lender_tin_valid` | Lender TIN format is valid |
| `validation.borrower_tin_valid` | Borrower TIN format is valid |
| `validation.interest_reported` | Interest amount is present |
| `validation.year_valid` | Tax year is valid |

## Mortgage Interest Deduction Limits

### Mortgages originated after December 15, 2017:
- Acquisition debt limit: $750,000 ($375,000 if MFS)
- Home equity debt: NOT deductible unless used for home improvement

### Mortgages originated before December 15, 2017:
- Acquisition debt limit: $1,000,000 ($500,000 if MFS)
- Home equity debt limit: $100,000 ($50,000 if MFS)

## Formatting Notes

- All monetary amounts are formatted as strings with two decimal places (e.g., "18456.78")
- Dates use ISO 8601 format (YYYY-MM-DD)
- TINs are masked for privacy (last 4-5 digits visible)
- Reporting threshold is $600 or more in mortgage interest
