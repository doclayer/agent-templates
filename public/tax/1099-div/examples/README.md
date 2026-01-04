# IRS Form 1099-DIV - Field Descriptions

This document describes the fields extracted from IRS Form 1099-DIV (Dividends and Distributions).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "1099-div" for this form |
| `tax_year` | The tax year (e.g., "2024") |
| `form_copy` | Copy designation: A (IRS), B (Recipient), C (Payer), 1/2 (State) |
| `corrected` | Boolean indicating if this is a corrected form |
| `void` | Boolean indicating if this form is void |

## Payer Information

| Field | Description |
|-------|-------------|
| `payer.name` | Brokerage/fund name |
| `payer.address.street` | Street address |
| `payer.address.city` | City |
| `payer.address.state` | Two-letter state code |
| `payer.address.zip` | ZIP code |
| `payer.tin` | Payer's TIN (masked: XX-XXXXXXX) |
| `payer.phone` | Phone number if shown |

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

## Dividend Amounts (Boxes 1-13)

| Field | Box | Description | Tax Treatment |
|-------|-----|-------------|---------------|
| `box_1a_total_ordinary_dividends` | 1a | Total ordinary dividends | Taxed as ordinary income |
| `box_1b_qualified_dividends` | 1b | Qualified dividends | Taxed at capital gains rates (0/15/20%) |
| `box_2a_total_capital_gain` | 2a | Total capital gain distributions | Long-term capital gains |
| `box_2b_unrecaptured_1250_gain` | 2b | Unrecaptured Section 1250 gain | Taxed at 25% max |
| `box_2c_section_1202_gain` | 2c | Section 1202 gain | Potential exclusion |
| `box_2d_collectibles_28_rate_gain` | 2d | Collectibles (28%) gain | Taxed at 28% |
| `box_2e_section_897_ordinary_dividends` | 2e | Section 897 ordinary dividends | FIRPTA related |
| `box_2f_section_897_capital_gain` | 2f | Section 897 capital gain | FIRPTA related |
| `box_3_nondividend_distributions` | 3 | Nondividend distributions | Return of capital (reduces basis) |
| `box_4_federal_tax_withheld` | 4 | Federal income tax withheld | Backup withholding |
| `box_5_section_199a_dividends` | 5 | Section 199A dividends | Qualified REIT dividends (20% deduction) |
| `box_6_investment_expenses` | 6 | Investment expenses | Allocable expenses |
| `box_7_foreign_tax_paid` | 7 | Foreign tax paid | Foreign tax credit eligible |
| `box_8_foreign_country` | 8 | Foreign country | Country where tax was paid |
| `box_9_cash_liquidation` | 9 | Cash liquidation distributions | From liquidating companies |
| `box_10_noncash_liquidation` | 10 | Noncash liquidation distributions | Non-cash distributions |
| `box_11_fatca_filing` | 11 | FATCA filing requirement | Boolean checkbox |
| `box_12_exempt_interest_dividends` | 12 | Exempt-interest dividends | Tax-exempt (muni funds) |
| `box_13_private_activity_bond_dividends` | 13 | Specified private activity bond interest dividends | May be AMT preference |

## State Information (Boxes 15-17)

| Field | Description |
|-------|-------------|
| `state_info[].state` | Two-letter state code |
| `state_info[].state_id` | State identification number |
| `state_info[].state_tax_withheld` | State tax withheld amount |

## Fund-Specific Information

| Field | Description |
|-------|-------------|
| `fund_specific.fund_name` | Mutual fund name if applicable |
| `fund_specific.cusip` | CUSIP number if shown |
| `fund_specific.percentage_federal_obligation` | Percentage from federal obligations (state tax exempt) |

## Validation

| Field | Description |
|-------|-------------|
| `validation.payer_tin_valid` | Payer TIN format is valid |
| `validation.recipient_tin_valid` | Recipient TIN format is valid |
| `validation.box_1b_le_box_1a` | Box 1b <= Box 1a (qualified cannot exceed ordinary) |
| `validation.dividends_reported` | Dividend amounts are present |
| `validation.year_valid` | Tax year is valid |

## Qualified Dividends Tax Rates

Qualified dividends (Box 1b) are taxed at preferential capital gains rates:
- **0%** for taxpayers in the 10% or 12% ordinary income brackets
- **15%** for taxpayers in the 22%, 24%, 32%, or 35% brackets
- **20%** for taxpayers in the 37% bracket

## Reporting Threshold

- $10 or more in dividends/distributions
- Any amount of backup withholding

## Formatting Notes

- All monetary amounts are formatted as strings with two decimal places
- Boolean values for checkboxes (FATCA filing, corrections)
- TINs are masked for privacy
