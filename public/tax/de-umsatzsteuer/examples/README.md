# German Umsatzsteuer (VAT) Extractor - Examples

This directory contains example input documents and expected output JSON for the German Umsatzsteuer (VAT) extraction agent.

## Examples Overview

### Example 001: Monthly VAT Return (UStVA) - Standard Business

**Scenario:** A Munich-based IT company (GmbH) filing a monthly VAT return with:
- Standard taxable sales at 19% and reduced rate at 7%
- Intra-community supplies (tax-free exports to EU)
- Export deliveries outside EU
- Intra-community acquisitions with reverse charge
- Import VAT (Einfuhrumsatzsteuer)

**Key Features Demonstrated:**
- Monthly filing period (January 2024)
- Bavarian Steuernummer format (143/123/45678)
- Valid USt-IdNr. (DE298765432)
- Multiple tax rates (19% and 7%)
- Intra-community transactions (KZ 41, KZ 89)
- Export deliveries (KZ 49)
- Input VAT from invoices, imports, and intra-community acquisitions
- ELSTER submission details

### Example 002: Quarterly VAT Return with Special Cases

**Scenario:** A Hamburg-based sole proprietorship (e.K.) filing a quarterly VAT return with special circumstances:
- Ist-Versteuerung (cash basis accounting)
- Dauerfristverlängerung (filing extension with 1/11 prepayment)
- Reverse charge transactions under § 13b UStG (services from foreign supplier)

**Key Features Demonstrated:**
- Quarterly filing period (Q4 2023)
- Hamburg Steuernummer format (48/234/56789)
- Sole proprietorship (Einzelkaufmann)
- Cash basis taxation (Ist-Versteuerung)
- Filing extension with Sondervorauszahlung
- Reverse charge mechanism (§ 13b UStG) where recipient is tax liable
- Deduction of input VAT on reverse charge transactions

## Schema Notes

The output JSON follows the schema defined in `schema.json` and includes:

- **document_type**: Always "de_umsatzsteuer"
- **form_type**: UStVA (advance return), UStE (annual declaration), or Invoice
- **period**: Filing period details (monthly, quarterly, or annual)
- **business**: Company information including Steuernummer and USt-IdNr.
- **umsatzsteuer_voranmeldung**: Standard Kennzahlen (KZ) fields from the return
- **calculated_tax**: Computed output and input tax amounts
- **reverse_charge**: § 13b transactions where recipient is liable
- **special_cases**: Kleinunternehmer status, Ist-Versteuerung, Dauerfristverlängerung
- **elster_info**: ELSTER submission details
- **validation**: Format and calculation validation results

## German VAT Key Concepts

### Tax Rates
- **19%**: Standard rate (Regelsteuersatz)
- **7%**: Reduced rate (ermäßigter Steuersatz) for food, books, public transport
- **0%**: Exports and intra-community supplies

### Filing Periods
- **Monthly**: Prior year VAT liability > 7,500 EUR
- **Quarterly**: Liability between 1,000 - 7,500 EUR
- **Annual only**: Liability < 1,000 EUR

### Key Kennzahlen (Field Codes)
- KZ 81: Taxable sales at 19%
- KZ 86: Taxable sales at 7%
- KZ 41: Intra-community supplies (tax-free)
- KZ 49: Export deliveries
- KZ 66: Input VAT from invoices
- KZ 83: Net VAT payable/refundable
