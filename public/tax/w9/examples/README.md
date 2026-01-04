# IRS Form W-9 - Field Descriptions

This document describes the fields extracted from IRS Form W-9 (Request for Taxpayer Identification Number and Certification).

## Document Identification

| Field | Description |
|-------|-------------|
| `document_type` | Always "w9" for this form |
| `form_revision_date` | Form revision date (e.g., "Rev. March 2024") |

## Taxpayer Information

| Field | Description |
|-------|-------------|
| `taxpayer_info.name` | Name as shown on income tax return (Line 1) - Required |
| `taxpayer_info.business_name` | Business name/DBA if different from Line 1 (Line 2) |

### Tax Classification (Line 3)

| Field | Description |
|-------|-------------|
| `taxpayer_info.tax_classification.type` | Tax classification type (see options below) |
| `taxpayer_info.tax_classification.llc_tax_classification` | LLC tax classification: "C", "S", or "P" |
| `taxpayer_info.tax_classification.other_description` | Description if "other" is selected |

Tax classification options:
- `individual` - Individual/sole proprietor or single-member LLC
- `c_corp` - C Corporation
- `s_corp` - S Corporation
- `partnership` - Partnership
- `trust_estate` - Trust/estate
- `llc` - Limited liability company (requires llc_tax_classification)
- `other` - Other (requires other_description)

### Exemptions (Line 4)

| Field | Description |
|-------|-------------|
| `taxpayer_info.exempt_payee_code` | Exempt payee code (1-13) if applicable |
| `taxpayer_info.fatca_exemption_code` | FATCA exemption code (A-M) if applicable |

## Exempt Payee Codes

| Code | Description |
|------|-------------|
| 1 | Organization exempt under 501(a), IRA, or custodial account under 403(b)(7) |
| 2 | United States or any of its agencies or instrumentalities |
| 3 | State, DC, US territory, or political subdivision |
| 4 | Foreign government or political subdivision |
| 5 | Corporation |
| 6 | Dealer in securities or commodities |
| 7 | Futures commission merchant registered with CFTC |
| 8 | Real estate investment trust (REIT) |
| 9 | Entity registered under Investment Company Act of 1940 |
| 10 | Common trust fund |
| 11 | Financial institution |
| 12 | Middleman known in investment community |
| 13 | Trust exempt from tax under section 664 or described in section 4947 |

## FATCA Exemption Codes

| Code | Description |
|------|-------------|
| A | Organization exempt under 501(a) or any IRA |
| B | United States or US agency/instrumentality |
| C | State, DC, US territory, or political subdivision |
| D | Corporation with stock regularly traded on established securities market |
| E | Corporation that is member of same expanded affiliated group |
| F | Dealer in securities, commodities, or derivative financial instruments |
| G | Real estate investment trust |
| H | Regulated investment company or entity registered under Investment Company Act |
| I | Common trust fund |
| J | Bank as defined in section 581 |
| K | Broker |
| L | Trust exempt from tax under section 664 or described in section 4947(a)(1) |
| M | Tax-exempt trust under section 403(b) or section 457(g) |

## Address Information

| Field | Description |
|-------|-------------|
| `address.street` | Number, street, and apt/suite (Line 5) |
| `address.city` | City |
| `address.state` | Two-letter state code |
| `address.zip` | ZIP code |
| `address.requester_name_address` | Requester's info if shown (Line 6) |

## Account Numbers

| Field | Description |
|-------|-------------|
| `account_numbers` | Account number(s) if provided (Line 7) |

## Taxpayer Identification Number (TIN)

| Field | Description |
|-------|-------------|
| `tin.type` | Type of TIN: "SSN" or "EIN" |
| `tin.number` | TIN (masked for privacy) |
| `tin.last_4` | Last 4 digits of TIN |
| `tin.format_valid` | Whether TIN format is valid |

### TIN Formats
- **SSN** (Social Security Number): XXX-XX-XXXX (9 digits)
  - For individuals, sole proprietors, single-member LLCs
- **EIN** (Employer Identification Number): XX-XXXXXXX (9 digits)
  - For corporations, partnerships, multi-member LLCs, trusts

## Certification (Part II)

| Field | Description |
|-------|-------------|
| `certification.signed` | Whether form is signed |
| `certification.signature_date` | Date of signature (YYYY-MM-DD format) |
| `certification.backup_withholding_exempt` | Whether exempt from backup withholding |
| `certification.certifications` | List of certifications made by signing |

Standard certifications when signing:
1. TIN is correct
2. Not subject to backup withholding (or is exempt)
3. US citizen or resident alien (or US person)
4. FATCA codes are correct (if any)

## Validation

| Field | Description |
|-------|-------------|
| `validation.name_present` | Name on Line 1 is present |
| `validation.tin_present` | TIN (SSN or EIN) is present |
| `validation.classification_selected` | Tax classification is selected |
| `validation.signature_present` | Form is signed |
| `validation.date_present` | Signature date is present |
| `validation.form_complete` | All required fields are complete |

## Form Completion Requirements

A valid W-9 requires:
1. Name on Line 1 (required)
2. TIN (SSN or EIN) (required)
3. Tax classification selected (required)
4. Signature (required for certification)
5. Date (required)
6. If LLC is selected, tax classification (C/S/P) must be specified

## Purpose of Form W-9

Form W-9 is used to:
- Request a taxpayer's TIN (SSN or EIN)
- Certify that the TIN provided is correct
- Certify backup withholding status
- Certify FATCA exemption status if applicable

This form is required before a business can issue 1099 forms to vendors and contractors.

## Formatting Notes

- All text fields are formatted as strings
- Boolean values for checkboxes and validation flags
- TINs are masked for privacy (showing last 4 digits)
- Dates are in ISO format (YYYY-MM-DD)
- Empty strings for optional fields without values
