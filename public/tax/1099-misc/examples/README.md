# IRS Form 1099-MISC - Field Descriptions

This document describes the fields extracted from IRS Form 1099-MISC (Miscellaneous Information).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "1099-misc" for this form |
| `tax_year` | The tax year (e.g., "2024") |
| `form_copy` | Copy designation: A (IRS), B (Recipient), C (Payer), 1/2 (State) |
| `corrected` | Boolean indicating if this is a corrected form |
| `void` | Boolean indicating if this form is void |

## Payer Information

| Field | Description |
|-------|-------------|
| `payer.name` | Payer's name |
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
| `recipient.tin` | SSN or EIN (masked: XXX-XX-NNNN or XX-NNNNNNN) |
| `recipient.tin_type` | "SSN" or "EIN" |
| `recipient.account_number` | Account number if shown |

## Income Amounts (Boxes 1-15)

| Field | Box | Description | Tax Treatment |
|-------|-----|-------------|---------------|
| `box_1_rents` | 1 | Rents | Taxable income, reported on Schedule E or Schedule C |
| `box_2_royalties` | 2 | Royalties | Taxable income, may be reported on Schedule E |
| `box_3_other_income` | 3 | Other income | Taxable income (prizes, awards, etc.) |
| `box_4_federal_tax_withheld` | 4 | Federal income tax withheld | Backup withholding |
| `box_5_fishing_boat_proceeds` | 5 | Fishing boat proceeds | Crew member share |
| `box_6_medical_payments` | 6 | Medical and health care payments | Payments to providers |
| `box_7_payer_direct_sales` | 7 | Payer made direct sales of $5,000+ | Checkbox (not dollar amount) |
| `box_8_substitute_payments` | 8 | Substitute payments in lieu of dividends or interest | Securities lending |
| `box_9_crop_insurance` | 9 | Crop insurance proceeds | Farm income |
| `box_10_gross_proceeds_attorney` | 10 | Gross proceeds paid to an attorney | Legal settlement proceeds |
| `box_11_fish_resale` | 11 | Fish purchased for resale | Fish dealer purchases |
| `box_12_section_409a_deferrals` | 12 | Section 409A deferrals | Nonqualified deferred compensation |
| `box_13_fatca_filing` | 13 | FATCA filing requirement | Boolean checkbox |
| `box_14_excess_golden_parachute` | 14 | Excess golden parachute payments | Subject to 20% excise tax |
| `box_15_nonqualified_deferred_comp` | 15 | Nonqualified deferred compensation | Section 409A income |

## State Information (Boxes 16-18)

| Field | Description |
|-------|-------------|
| `state_info[].state` | Two-letter state code |
| `state_info[].state_id` | State payer's ID number |
| `state_info[].state_income` | State income amount |

## Validation

| Field | Description |
|-------|-------------|
| `validation.payer_tin_valid` | Payer TIN format is valid |
| `validation.recipient_tin_valid` | Recipient TIN format is valid |
| `validation.amounts_present` | Income amounts are present |
| `validation.year_valid` | Tax year is valid |

## Important Notes

### Nonemployee Compensation
Starting in 2020, nonemployee compensation (previously Box 7) is now reported on Form 1099-NEC. Form 1099-MISC is no longer used for contractor payments.

### Reporting Thresholds
- **Rents**: $600 or more
- **Royalties**: $10 or more
- **Other income, prizes, awards**: $600 or more
- **Medical/health care payments**: $600 or more
- **Attorney payments**: Any amount
- **Fishing boat proceeds**: Any amount for crew

### Copy Designations
- **Copy A**: For IRS (red ink)
- **Copy 1**: For State Tax Department
- **Copy B**: For Recipient (to file with federal return)
- **Copy 2**: For Recipient (to file with state return)
- **Copy C**: For Payer

## Formatting Notes

- All monetary amounts are formatted as strings with two decimal places
- Boolean values for checkboxes (FATCA filing, direct sales, corrections)
- TINs are masked for privacy
- Empty strings for boxes without values
- State info is an array to support multiple states
