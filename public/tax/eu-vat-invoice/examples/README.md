# EU VAT Invoice Extractor - Examples

This directory contains example input documents and expected output JSON for the EU VAT Invoice extraction agent.

## Examples Overview

### Example 001: French to Italian Intra-Community Supply

**Scenario:** A French software company (SARL) invoicing an Italian client for software licenses and professional services. This is an intra-community B2B transaction with zero-rated VAT.

**Key Features Demonstrated:**
- Bilingual invoice (French/English)
- French VAT number format (FR + 11 characters)
- Italian VAT number format (IT + 11 digits)
- Intra-community supply exemption (Article 138)
- Multiple line items with different units (pieces, hours)
- SIRET company registration number
- IBAN/BIC payment details
- 30-day payment terms

### Example 002: Dutch to German B2B Services with Reverse Charge

**Scenario:** A Dutch cloud services provider (B.V.) invoicing a German company for hosting and IT services. This demonstrates the reverse charge mechanism for B2B services between EU member states.

**Key Features Demonstrated:**
- Bilingual invoice (Dutch/English)
- Dutch VAT number format (NL + 9 digits + B + 2 digits)
- German VAT number format (DE + 9 digits)
- Reverse charge mechanism (Articles 44 and 196)
- Line item discount (10% on hosting)
- KvK (Chamber of Commerce) registration
- Recurring service charges (monthly subscriptions)
- One-time setup fees
- 14-day payment terms

## Schema Notes

The output JSON follows the schema defined in `schema.json` and includes:

- **document_type**: Always "eu_vat_invoice"
- **invoice_number**: Unique sequential invoice number
- **invoice_date**: Date of invoice issue
- **supply_date**: Date goods/services were supplied
- **due_date**: Payment due date
- **currency**: ISO 4217 currency code
- **supplier**: Full supplier details including VAT number
- **customer**: Full customer details including VAT number for B2B
- **line_items**: Individual invoice lines with quantities, prices, VAT
- **vat_summary**: Summary by VAT rate
- **totals**: Net, VAT, and gross totals
- **special_schemes**: Reverse charge, intra-community, export flags
- **payment**: Bank and payment details
- **validation**: Format and calculation validation

## EU VAT Key Concepts

### VAT Number Formats
- **France (FR)**: FR + 2 chars + 9 digits
- **Italy (IT)**: IT + 11 digits
- **Netherlands (NL)**: NL + 9 digits + B + 2 digits
- **Germany (DE)**: DE + 9 digits

### Special VAT Schemes

**Intra-Community Supply (Article 138):**
- Zero-rated supply of goods between EU businesses
- Both parties must have valid VAT numbers
- Supplier must reference Article 138

**Reverse Charge (Articles 44, 196):**
- Used for B2B services between EU states
- Supplier does not charge VAT
- Recipient accounts for VAT in their country
- Invoice must state "Reverse charge" and article reference

### Mandatory Invoice Elements (EU VAT Directive 2006/112/EC)
1. Unique sequential invoice number
2. Date of issue
3. Supplier name, address, and VAT number
4. Customer name, address, and VAT number (B2B)
5. Description of goods/services
6. Quantity and unit price
7. VAT rate and amount
8. Total amount
9. Special scheme references where applicable
