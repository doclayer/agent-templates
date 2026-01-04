# Lease Agreement Examples

This directory contains examples for the Lease Agreement extractor template. The agent extracts comprehensive terms from commercial and residential lease agreements, including subleases.

## Expected Output Fields

### Required Fields
- `document_type`: Always "lease_agreement"
- `effective_date`: Agreement effective date (ISO 8601 format: YYYY-MM-DD)
- `parties`: Landlord, tenant, and guarantor information
- `premises`: Property address and details
- `term`: Lease duration and key dates
- `rent`: Base rent and payment terms

### Key Optional Fields
- `lease_type`: commercial, residential, ground, sublease
- `lease_structure`: gross, net, double_net, triple_net, modified_gross
- `additional_rent`: CAM charges, property taxes, insurance, utilities
- `security_deposit`: Amount, terms, and return timing
- `renewal_options`: Renewal terms and rent determination
- `expansion_rights`: ROFR, ROFO provisions
- `termination`: Early termination rights and fees
- `tenant_improvements`: TI allowance and construction terms
- `maintenance_repairs`: Responsibility allocation
- `insurance_requirements`: Required coverage amounts
- `assignment_subletting`: Transfer restrictions

## Formatting Guidelines

### Dates
- Use ISO 8601 format: YYYY-MM-DD
- Example: "2025-01-15"

### Currency
- Include currency symbol and amount
- Example: "$1,125,000" or "$45.00/RSF"

### Percentages
- Use numeric value with % symbol
- Example: "3%" or "8.33%"

### Square Footage
- Specify RSF (rentable) vs USF (usable)
- Example: "25,000 RSF" or "22,500 USF"

### Time Periods
- Specify unit clearly
- Examples: "10 days", "12 months", "5 years"

## Example Coverage

1. **001 - Commercial Office Lease (Modified Gross)**: Large multi-floor office lease in Class A building with comprehensive commercial terms including TI allowance, renewal options, expansion rights, and detailed escalation schedule.

2. **002 - Residential Sublease**: Short-term furnished apartment sublease with Master Landlord consent, demonstrating extraction of sublease-specific provisions and residential lease terms.

## Common Extraction Challenges

- Distinguishing between rentable and usable square footage
- Calculating effective rent considering free rent periods
- Identifying all components of additional rent (CAM, taxes, insurance)
- Extracting multi-year rent schedules and escalation terms
- Capturing renewal rent determination methods (FMV vs. fixed increase)
- Identifying sublease relationship with Master Lease
- Parsing maintenance responsibility allocation between parties
