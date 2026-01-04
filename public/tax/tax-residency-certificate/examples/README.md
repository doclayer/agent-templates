# Tax Residency Certificate Extractor - Examples

This directory contains example input documents and expected output JSON for the Tax Residency Certificate (TRC) extraction agent.

## Examples Overview

### Example 001: UK Corporate Tax Residency Certificate (HMRC)

**Scenario:** A UK limited company obtaining a Certificate of Residence from HMRC to claim treaty benefits for income received from Germany. This is a corporate certificate for the UK tax year 2023/24.

**Key Features Demonstrated:**
- HMRC Certificate of Residence format
- Corporate taxpayer (Ltd company)
- Company Registration Number and UTR (Unique Taxpayer Reference)
- UK tax year format (6 April to 5 April)
- Treaty claim with Germany
- Specific treaty articles referenced (Dividends, Interest, Royalties)
- Residency basis: incorporation and effective management
- Official HMRC seal and authorized officer signature

### Example 002: Singapore Individual Tax Residency Certificate (IRAS)

**Scenario:** A Singaporean individual obtaining a Tax Residency Certificate from IRAS to claim treaty benefits for interest and dividend income from the United States. Demonstrates the 183-day physical presence test.

**Key Features Demonstrated:**
- IRAS Tax Residency Certificate format
- Individual taxpayer
- NRIC (National Registration Identity Card) as tax ID
- Singapore Year of Assessment system (YA 2024 = Basis Year 2023)
- Treaty claim with United States
- 183-day physical presence residency test
- Reference to Income Tax Act Section 2(1)
- Specific income types covered (interest, dividends)

## Schema Notes

The output JSON follows the schema defined in `schema.json` and includes:

- **document_type**: Always "tax_residency_certificate"
- **certificate_type**: individual, corporate, partnership, or trust
- **certificate_details**: Certificate number, dates, tax year, purpose
- **issuing_authority**: Tax authority details and signatory information
- **taxpayer_individual**: For individual certificates (name, DOB, address, tax ID)
- **taxpayer_entity**: For corporate certificates (company details, registration)
- **residency_status**: Confirmation of residency and legal basis
- **treaty_information**: Treaty country, reference, articles, income types
- **certification_text**: Full certification statement and key points
- **authentication**: Signature, seal, apostille status
- **validation**: Certificate validity checks

## Tax Residency Certificate Key Concepts

### Purpose of TRCs
- Claim reduced withholding tax rates under Double Taxation Agreements (DTAs)
- Prove tax residency status to foreign tax authorities
- Required for FATCA/CRS compliance
- Support treaty benefit claims

### Common Issuing Authorities
- **United Kingdom**: HM Revenue & Customs (HMRC)
- **Singapore**: Inland Revenue Authority of Singapore (IRAS)
- **United States**: Internal Revenue Service (IRS) - Form 6166
- **Germany**: Bundeszentralamt fur Steuern
- **France**: Direction Generale des Finances Publiques

### Residency Tests
- **183-day rule**: Physical presence test (common for individuals)
- **Incorporation**: Company registered in the jurisdiction
- **Effective management**: Place where key decisions are made
- **Domicile**: Permanent home or center of vital interests

### Validity Periods
- Most certificates are valid for one tax/fiscal year
- Some countries issue for specific treaty claims only
- Annual renewal typically required
- Apostille may be needed for use in foreign jurisdictions

### Treaty Benefit Types
- **Dividends**: Often reduced from 30% to 5-15%
- **Interest**: Often reduced from 30% to 0-15%
- **Royalties**: Often reduced from 30% to 0-15%
- **Capital gains**: May be exempt under treaty
