# Loan Agreement Examples

This directory contains examples for the Loan Agreement extractor template. The agent extracts comprehensive terms from loan agreements, credit facilities, and promissory notes.

## Expected Output Fields

### Required Fields
- `document_type`: Always "loan_agreement"
- `effective_date`: Agreement effective date (ISO 8601 format: YYYY-MM-DD)
- `parties`: Lender, borrower, and guarantor information
- `facility`: Loan amounts and purpose
- `interest`: Interest rate terms
- `repayment`: Maturity and amortization

### Key Optional Fields
- `loan_type`: term_loan, revolving_credit, promissory_note, bridge_loan
- `fees`: Commitment, origination, exit fees
- `security`: Collateral and lien priority
- `covenants`: Affirmative, negative, and financial covenants
- `events_of_default`: Default triggers and cure periods
- `remedies`: Acceleration and enforcement rights
- `representations_warranties`: Borrower representations
- `conditions_precedent`: Closing and draw conditions

## Formatting Guidelines

### Dates
- Use ISO 8601 format: YYYY-MM-DD
- Example: "2025-01-20"

### Currency
- Include currency symbol and amount
- Example: "$15,000,000" or "$250,000.00"

### Interest Rates
- Use percentage format with decimal precision
- Example: "7.00%" or "SOFR + 3.25%"

### Ratios
- Use standard covenant format
- Example: "Minimum 1.25x" or "Maximum 3.50x"

### Time Periods
- Specify unit clearly
- Examples: "5 days", "30 days", "48 months", "5-year term"

## Example Coverage

1. **001 - Commercial Credit Facility**: Complex commercial loan with term loan and revolving credit components, floating interest rate (SOFR-based), detailed financial covenants, security interest in substantially all assets, and guarantor support.

2. **002 - Promissory Note**: Simple unsecured promissory note between individual lender and LLC borrower with fixed interest rate, monthly amortization, personal guaranty, and standard small business loan terms.

## Common Extraction Challenges

- Distinguishing between term loan and revolving credit components
- Parsing complex interest rate formulas (base rate + margin)
- Identifying all fee types and calculation methods
- Extracting financial covenant requirements and testing frequency
- Capturing multiple collateral types and security documents
- Understanding amortization schedules and balloon payments
- Parsing prepayment provisions and related penalties
- Identifying cross-default and material adverse change triggers
- Extracting guarantor information and guarantee limitations
