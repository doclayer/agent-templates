# License Agreement Examples

This directory contains examples for the License Agreement extractor template. The agent extracts comprehensive terms from software, patent, copyright, trademark, and technology license agreements.

## Expected Output Fields

### Required Fields
- `document_type`: Always "license_agreement"
- `effective_date`: Agreement effective date (ISO 8601 format: YYYY-MM-DD)
- `parties`: Licensor and licensee information
- `licensed_property`: Description of licensed IP/technology
- `license_grant`: Rights granted and restrictions

### Key Optional Fields
- `license_type`: software, patent, copyright, trademark, technology
- `agreement_number`: Agreement reference number
- `term_termination`: Duration and termination provisions
- `fees_payment`: Fee structure, royalties, milestones
- `reporting_audit`: Reporting requirements and audit rights
- `intellectual_property`: Ownership and enforcement provisions
- `warranties_representations`: Warranties and disclaimers
- `indemnification`: Indemnification obligations
- `limitation_of_liability`: Liability caps and exclusions
- `restrictions`: Use restrictions and prohibitions
- `support_maintenance`: Support and update provisions

## Formatting Guidelines

### Dates
- Use ISO 8601 format: YYYY-MM-DD
- Example: "2025-02-01"

### Currency
- Include currency symbol and amount
- Example: "$750,000" or "USD 500,000"

### Percentages
- Use numeric value with % symbol
- Example: "4.5%" or "1.5%"

### Patent Numbers
- Include full patent number with country prefix
- Example: "U.S. Patent No. 11,234,567" or "EP 3,456,789"

### Time Periods
- Specify unit clearly
- Examples: "30 days", "3 years", "12 months"

## Example Coverage

1. **001 - Enterprise Software License**: Non-exclusive software license for healthcare analytics platform with annual fees, user limits, territory restrictions, and comprehensive support terms.

2. **002 - University Patent License**: Exclusive patent license from university to biotech company with field-of-use restrictions, development milestones, royalties, and sublicensing provisions.

## Common Extraction Challenges

- Distinguishing between exclusive, non-exclusive, and sole licenses
- Identifying all licensed IP (patents, copyrights, trademarks, trade secrets)
- Extracting complex royalty structures with minimums and milestones
- Capturing field of use and territory restrictions
- Parsing development milestones and diligence obligations
- Identifying sublicense rights and associated fees
- Extracting patent prosecution and enforcement responsibilities
- Understanding improvement ownership provisions
