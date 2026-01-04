# IRS Form 1099-INT - Field Descriptions

This document describes the fields extracted from IRS Form 1099-INT (Interest Income).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "1099-int" for this form |
| `tax_year` | The tax year (e.g., "2024") |
| `form_copy` | Copy designation: A (IRS), B (Recipient), C (Payer), 1/2 (State) |
| `corrected` | Boolean indicating if this is a corrected form |
| `void` | Boolean indicating if this form is void |

## Payer Information

| Field | Description |
|-------|-------------|
| `payer.name` | Financial institution name |
| `payer.address.street` | Street address |
| `payer.address.city` | City |
| `payer.address.state` | Two-letter state code |
| `payer.address.zip` | ZIP code |
| `payer.tin` | Payer's TIN (masked: XX-XXXXXXX) |
| `payer.phone` | Phone number if shown |
| `payer.rtq` | Payer's RTN (routing number) if shown |

## Recipient Information

| Field | Description |
|-------|-------------|
| `recipient.name` | Recipient's name |
| `recipient.address.street` | Street address |
| `recipient.address.city` | City |
| `recipient.address.state` | Two-letter state code |
| `recipient.address.zip` | ZIP code |
| `recipient.tin` | SSN or EIN (masked: XXX-XX-NNNN) |
| `recipient.tin_type` | "SSN" or "EIN" |
| `recipient.account_number` | Account number if shown |

## Interest Amounts (Boxes 1-17)

| Field | Box | Description | Tax Treatment |
|-------|-----|-------------|---------------|
| `box_1_interest_income` | 1 | Interest income (not including Box 3) | Fully taxable as ordinary income |
| `box_2_early_withdrawal_penalty` | 2 | Early withdrawal penalty | Deductible adjustment to income |
| `box_3_us_savings_bonds` | 3 | Interest on U.S. Savings Bonds and Treasury obligations | Taxable federally, exempt from state/local |
| `box_4_federal_tax_withheld` | 4 | Federal income tax withheld | Backup withholding (usually 24%) |
| `box_5_investment_expenses` | 5 | Investment expenses | Allocable expenses |
| `box_6_foreign_tax_paid` | 6 | Foreign tax paid | Eligible for foreign tax credit |
| `box_7_foreign_country` | 7 | Foreign country or U.S. possession | Where foreign tax was paid |
| `box_8_tax_exempt_interest` | 8 | Tax-exempt interest | Exempt from federal tax (municipal bonds) |
| `box_9_private_activity_bond` | 9 | Specified private activity bond interest | May be AMT preference item |
| `box_10_market_discount` | 10 | Market discount | For OID reporting |
| `box_11_bond_premium` | 11 | Bond premium | Amortizable bond premium |
| `box_12_treasury_bond_premium` | 12 | Bond premium on Treasury obligations | Premium on Treasury securities |
| `box_13_tax_exempt_bond_premium` | 13 | Bond premium on tax-exempt bond | Premium on municipal bonds |
| `box_14_tin_code` | 14 | Tax-exempt and tax credit bond CUSIP no. | Bond identification |
| `box_15_state` | 15 | State | Two-letter state code |
| `box_16_state_id` | 16 | State identification no. | State payer ID |
| `box_17_state_tax_withheld` | 17 | State tax withheld | State backup withholding |

## Additional Fields

| Field | Description |
|-------|-------------|
| `fatca_filing` | Boolean indicating FATCA filing requirement |
| `cusip_numbers` | Array of CUSIP numbers if present |

## Validation

| Field | Description |
|-------|-------------|
| `validation.payer_tin_valid` | Payer TIN format is valid |
| `validation.recipient_tin_valid` | Recipient TIN format is valid |
| `validation.interest_reported` | Interest amounts are present |
| `validation.year_valid` | Tax year is valid |

## Reporting Threshold

- $10 or more in interest income
- Any amount of backup withholding

## Tax Treatment Notes

- **Box 1**: Fully taxable as ordinary income on Schedule B
- **Box 3**: Taxable federally but exempt from state/local tax
- **Box 8**: Exempt from federal tax but may need to be reported; some may be subject to AMT
- **Box 9**: May trigger Alternative Minimum Tax (AMT)
- **Bond premiums (Boxes 11-13)**: May reduce interest income

## Formatting Notes

- All monetary amounts are formatted as strings with two decimal places
- Boolean values for checkboxes (FATCA filing, corrections)
- TINs are masked for privacy
- Empty strings for boxes without values
