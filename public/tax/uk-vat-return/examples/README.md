# UK VAT Return Extractor - Examples

This directory contains example input documents and expected output JSON for the UK VAT Return (VAT100) extraction agent.

## Examples Overview

### Example 001: Standard Quarterly VAT Return with EC Transactions

**Scenario:** A Manchester-based technology company filing a standard quarterly VAT return with both domestic and EU transactions. The business has EU sales and acquisitions requiring EC Sales List filing.

**Key Features Demonstrated:**
- Standard VAT scheme on accrual basis
- All 9 VAT return boxes populated
- EC (European Community) supplies and acquisitions
- Box 2 populated with VAT on EC acquisitions
- EC Sales List required (Box 8 > threshold)
- Direct Debit payment scheduled
- MTD compliant submission
- HMRC submission ID and period key

### Example 002: Flat Rate Scheme VAT Return with Adjustments

**Scenario:** A freelance design consultant using the Flat Rate Scheme (FRS) filing a quarterly return. Demonstrates the simplified VAT calculation method and first-year discount.

**Key Features Demonstrated:**
- Flat Rate Scheme (FRS) at 14.5% (IT consultancy rate)
- First year 1% discount applied (effective rate 13.5%)
- Cash accounting basis
- Capital asset VAT reclaim (computer over GBP 2,000)
- Error correction from previous period
- No EC transactions
- Payment already made via bank transfer
- Gross-to-net calculation for Box 6

## Schema Notes

The output JSON follows the schema defined in `schema.json` and includes:

- **document_type**: Always "uk_vat_return"
- **return_period**: Start date, end date, and HMRC period key
- **submission**: Dates, submission ID, MTD compliance status
- **business**: Name, VRN, address, accounting basis, VAT scheme
- **vat_return_boxes**: All 9 boxes from the VAT100 form
- **payment_status**: Amount due/repayable, due date, payment status
- **adjustments**: Any error corrections or bad debt relief
- **ec_transactions**: EC sales/acquisitions flags and reporting requirements
- **flat_rate_scheme**: FRS details if applicable
- **validation**: Calculation and format validation results

## UK VAT Key Concepts

### VAT Return Boxes Explained

| Box | Description |
|-----|-------------|
| Box 1 | VAT due on sales and other outputs |
| Box 2 | VAT due on acquisitions from EC Member States |
| Box 3 | Total VAT due (Box 1 + Box 2) |
| Box 4 | VAT reclaimed on purchases and inputs |
| Box 5 | Net VAT to pay or reclaim (Box 3 - Box 4) |
| Box 6 | Total value of sales (excluding VAT) |
| Box 7 | Total value of purchases (excluding VAT) |
| Box 8 | Total value of supplies to EC Member States |
| Box 9 | Total value of acquisitions from EC Member States |

### UK VAT Rates
- **20%**: Standard rate (most goods and services)
- **5%**: Reduced rate (domestic fuel, children's car seats)
- **0%**: Zero rate (food, books, children's clothing, exports)
- **Exempt**: Financial services, insurance, education, health

### VAT Schemes

**Standard Scheme:**
- Pay VAT based on invoices issued/received
- Full input VAT recovery
- Most businesses use this scheme

**Flat Rate Scheme (FRS):**
- Simplified scheme for small businesses (turnover up to GBP 150,000)
- Pay fixed percentage of gross turnover
- Cannot reclaim input VAT (except capital assets > GBP 2,000)
- Rates vary by sector (e.g., 14.5% for IT consultancy)
- 1% discount in first year of VAT registration
- Limited cost traders: 16.5% flat rate

### Making Tax Digital (MTD)
- Digital record keeping mandatory
- VAT returns must be submitted via MTD-compatible software
- Digital links required between software systems
- Mandatory for all VAT-registered businesses

### Filing Deadlines
- Quarterly returns: 1 month and 7 days after period end
- Monthly returns: 1 month and 7 days after month end
- Payment due same day as filing deadline
