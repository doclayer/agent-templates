# MSA (Master Services Agreement) Examples

This directory contains examples for the Master Services Agreement extractor template. The agent extracts comprehensive terms from MSAs, Master Service Contracts, and umbrella service agreements.

## Expected Output Fields

### Required Fields
- `document_type`: Always "msa"
- `effective_date`: Agreement effective date (ISO 8601 format: YYYY-MM-DD)
- `parties`: Service provider and client information
- `term_termination`: Duration, renewal, and termination provisions
- `pricing_payment`: Fee structure, rates, and payment terms

### Key Optional Fields
- `services_overview`: Description of services covered
- `service_levels`: SLA metrics and commitments
- `intellectual_property`: IP ownership and licensing terms
- `confidentiality`: Confidentiality obligations
- `indemnification`: Mutual indemnification provisions
- `limitation_of_liability`: Liability caps and exclusions
- `insurance`: Required insurance coverage
- `data_protection`: Data handling and privacy terms

## Formatting Guidelines

### Dates
- Use ISO 8601 format: YYYY-MM-DD
- Example: "2025-01-15"

### Currency
- Include currency symbol and amount
- Example: "$1,000,000" or "USD 1,000,000"

### Percentages
- Use numeric value with % symbol
- Example: "10%" or "1.5%"

### Time Periods
- Specify unit clearly
- Examples: "30 days", "12 months", "3 years"

## Example Coverage

1. **001 - Standard IT Services MSA**: Typical technology services agreement with SOW-based engagements, T&M pricing, and standard liability provisions.

2. **002 - Professional Services MSA with Fixed Fee**: Consulting services agreement with milestone-based payments, enhanced IP provisions, and strict SLAs.

## Common Extraction Challenges

- Distinguishing between initial term and renewal terms
- Identifying all liability cap carve-outs
- Capturing SLA metrics spread across exhibits
- Extracting rate card information from attachments
- Handling amendments and order of precedence
