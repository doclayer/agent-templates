# Invoice Summary Examples

This directory contains examples for the Invoice Summary agent template. The agent extracts structured data from PDF invoices including invoice number, vendor details, dates, and amounts.

## Expected Output Fields

The JSON output should include the following fields (all required unless noted):

- `invoice_number`: Invoice identifier (string)
- `vendor`: Vendor/company name (string)
- `vendor_address`: Vendor's address (string, optional)
- `client`: Client/bill-to company name (string, optional)
- `client_address`: Client's address (string, optional)
- `invoice_date`: Invoice date in ISO format (string)
- `due_date`: Payment due date in ISO format (string)
- `po_number`: Purchase order number (string, optional)
- `services`: Description of services/products (string, optional)
- `total_amount`: Total invoice amount (string)

## Formatting Guidelines

- Use ISO 8601 format for dates (YYYY-MM-DD)
- Include currency symbols in amounts (e.g., "$2,500.00")
- Normalize numbers to standard format
- Extract addresses as complete strings when possible

## Example Coverage

The examples cover:
1. **Typical invoice**: Clean, well-formatted invoice with all fields
2. **Variant format**: Different layout and field ordering
3. **Edge case**: Missing optional fields
4. **Noisy scan**: OCR-quality document with potential errors

## Common Pitfalls

- Ensure dates are in consistent ISO format
- Handle currency variations (USD, EUR, etc.)
- Watch for OCR errors in amounts (e.g., "$2,500.00" vs "$2500.00")
- Normalize company names and addresses
