# Purchase Agreement Extractor Examples

This directory contains example inputs and expected outputs for the Purchase Agreement Extractor agent.

## Examples Overview

### Example 001: Asset Purchase Agreement
- **Scenario**: Technology company acquisition with complex earnout provisions
- **Document Type**: Asset purchase agreement for enterprise software business
- **Key Features**:
  - $45M purchase price with detailed asset allocation
  - Earnout payments up to $8M based on revenue targets
  - Seller financing ($2.5M promissory note at 6.5% interest)
  - Working capital adjustment mechanism
  - 10% escrow holdback for 18 months
  - Non-compete covenant (3 years, North America)
  - Comprehensive indemnification with basket ($450K) and cap (20%)

### Example 002: Real Property Purchase Agreement
- **Scenario**: Commercial real estate acquisition with due diligence period
- **Document Type**: Real property purchase for industrial warehouse facility
- **Key Features**:
  - $18.5M purchase price for 5.2 acre industrial property
  - 45-day due diligence period with termination rights
  - Staged deposits ($500K initial, $1M additional)
  - Title insurance and survey requirements
  - Tenant estoppel certificate requirements
  - Environmental representations with extended survival period
  - No earnout or seller financing (straightforward cash transaction)

## Schema Validation

All output files conform to the JSON schema defined in `schema.json`. Required fields include:
- `document_type`: Must be "purchase_agreement"
- `effective_date`: Date in YYYY-MM-DD format
- `parties`: Seller and buyer information
- `purchase_price`: Total price and allocation details

## Usage

These examples can be used to:
1. Test the extraction accuracy of the agent
2. Validate output format compliance
3. Understand the expected level of detail in extractions
4. Train or fine-tune the extraction model
