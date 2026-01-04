# M&A Agreement Examples

This directory contains examples for the M&A Agreement extractor template. The agent extracts comprehensive terms from merger agreements, acquisition agreements, and definitive M&A documentation.

## Expected Output Fields

### Required Fields
- `document_type`: Always "merger_agreement"
- `effective_date`: Agreement effective date (ISO 8601 format: YYYY-MM-DD)
- `parties`: Acquirer, target, and merger subsidiary information
- `consideration`: Deal value and payment structure
- `conditions_to_closing`: Closing conditions and regulatory approvals

### Key Optional Fields
- `transaction_type`: merger, stock_acquisition, asset_acquisition, tender_offer
- `transaction_structure`: Forward merger, reverse merger, stock purchase
- `treatment_of_securities`: Handling of stock, options, warrants, RSUs
- `representations_warranties`: Reps from both parties and survival periods
- `covenants`: Conduct of business, no-shop/go-shop provisions
- `termination`: Termination rights and break-up fees
- `indemnification`: Caps, baskets, escrow, R&W insurance
- `closing`: Closing date and outside date

## Formatting Guidelines

### Dates
- Use ISO 8601 format: YYYY-MM-DD
- Example: "2025-03-01"

### Currency
- Include currency symbol and amount
- Example: "$750,000,000" or "$85,000,000"

### Percentages
- Use numeric value with % symbol
- Example: "4%" (break-up fee) or "0.5%" (basket)

### Ratios
- Express stock exchange ratios clearly
- Example: "0.75 shares" or "Fixed at 0.75"

### Time Periods
- Specify unit clearly
- Examples: "18 months", "36 months", "24-month earnout period"

## Example Coverage

1. **001 - Reverse Triangular Merger (Mixed Consideration)**: Public company acquisition structured as reverse triangular merger with cash and stock consideration, earnout, working capital adjustment, no-shop provision with fiduciary out, HSR filing, and R&W insurance.

2. **002 - Stock Purchase Agreement (All-Cash)**: Private company acquisition structured as 100% stock purchase with all-cash consideration, working capital escrow, seller representative mechanism, no termination fees, and binding arbitration.

## Common Extraction Challenges

- Distinguishing between merger types (forward, reverse, triangular)
- Parsing complex consideration structures (cash, stock, earnout)
- Identifying exchange ratio mechanisms (fixed vs. floating, collars)
- Extracting all termination triggers and associated fees
- Understanding indemnification mechanics (caps, baskets, escrow)
- Capturing regulatory approval requirements (HSR, CFIUS, industry-specific)
- Parsing no-shop vs. go-shop provisions and fiduciary outs
- Identifying MAC/MAE definitions and carve-outs
- Understanding closing conditions and outside date mechanics
