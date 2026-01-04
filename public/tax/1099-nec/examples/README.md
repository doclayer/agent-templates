# IRS Form 1099-NEC - Field Descriptions

This document describes the fields extracted from IRS Form 1099-NEC (Nonemployee Compensation).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "1099-nec" for this form |
| `tax_year` | The tax year (e.g., "2024") |
| `form_copy` | Copy designation: A (IRS), B (Recipient), C (Payer), 1/2 (State) |
| `corrected` | Boolean indicating if this is a corrected form |
| `void` | Boolean indicating if this form is void |

## Payer Information

| Field | Description |
|-------|-------------|
| `payer.name` | Payer's business name |
| `payer.address.street` | Street address |
| `payer.address.city` | City |
| `payer.address.state` | Two-letter state code |
| `payer.address.zip` | ZIP code |
| `payer.tin` | Payer's TIN (masked: XX-XXXXXXX) |
| `payer.phone` | Phone number if shown |

## Recipient Information

| Field | Description |
|-------|-------------|
| `recipient.name` | Recipient's name (individual or business) |
| `recipient.address.street` | Street address |
| `recipient.address.city` | City |
| `recipient.address.state` | Two-letter state code |
| `recipient.address.zip` | ZIP code |
| `recipient.tin` | SSN or EIN (masked: XXX-XX-NNNN or XX-NNNNNNN) |
| `recipient.tin_type` | "SSN" or "EIN" |
| `recipient.account_number` | Account number if shown |

## Compensation (Boxes 1-4)

| Field | Box | Description | Tax Treatment |
|-------|-----|-------------|---------------|
| `box_1_nonemployee_compensation` | 1 | Nonemployee compensation | Subject to self-employment tax |
| `box_2_payer_direct_sales` | 2 | Payer made direct sales of $5,000+ | Boolean checkbox (not dollar amount) |
| `box_4_federal_tax_withheld` | 4 | Federal income tax withheld | Backup withholding (usually 24%) |

## State Information (Boxes 5-7)

| Field | Description |
|-------|-------------|
| `state_info[].state` | Two-letter state code |
| `state_info[].state_id` | State payer's ID number |
| `state_info[].state_income` | State income amount |

## Derived Calculations

These are calculated estimates to help with tax planning:

| Field | Description |
|-------|-------------|
| `derived_calculations.subject_to_se_tax` | Whether subject to self-employment tax |
| `derived_calculations.estimated_se_tax` | Estimated self-employment tax (15.3% on 92.35% of net) |
| `derived_calculations.estimated_income_tax` | Rough federal income tax estimate |
| `derived_calculations.quarterly_estimate` | Suggested quarterly payment amount |

## Validation

| Field | Description |
|-------|-------------|
| `validation.payer_tin_valid` | Payer TIN format is valid |
| `validation.recipient_tin_valid` | Recipient TIN format is valid |
| `validation.threshold_met` | $600 reporting threshold met |
| `validation.year_valid` | Tax year is valid |

## Self-Employment Tax

Box 1 amounts are generally subject to:
- **Self-employment tax**: 15.3% on 92.35% of net self-employment earnings
  - Social Security: 12.4% (up to wage base limit)
  - Medicare: 2.9% (additional 0.9% above $200K single / $250K married)
- **Income tax**: At your marginal rate
- **State income tax**: If applicable

## Reporting Threshold

- $600 or more in nonemployee compensation
- Any amount with backup withholding
- Direct sales of $5,000+ (checkbox only, no dollar amount)

## Key Differences from W-2

| Aspect | 1099-NEC (Contractor) | W-2 (Employee) |
|--------|----------------------|----------------|
| FICA withholding | None by payer | Employer withholds 7.65% |
| Self-employment tax | Recipient pays full 15.3% | Split with employer |
| Tax withholding | Only if backup withholding | Regular withholding |
| Quarterly estimates | Recipient's responsibility | Withheld each paycheck |
| Benefits | Not through payer | May include benefits |

## Form History

Form 1099-NEC was reintroduced starting in tax year 2020. Prior to that, nonemployee compensation was reported in Box 7 of Form 1099-MISC.

## Formatting Notes

- All monetary amounts are formatted as strings with two decimal places
- Boolean values for checkboxes (direct sales, corrections)
- TINs are masked for privacy
- Empty strings for boxes without values
- State info is an array to support multiple states
