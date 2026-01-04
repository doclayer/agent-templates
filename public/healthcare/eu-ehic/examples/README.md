# EU European Health Insurance Card (EHIC) Extraction - Examples

This directory contains example inputs and expected outputs for the EU EHIC Extractor agent.

## Schema Overview

The extraction schema captures comprehensive EHIC/GHIC data for cross-border healthcare eligibility verification.

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "ehic" |
| `card_type` | enum | EHIC, GHIC, or PRC (Provisional Replacement Certificate) |

### Card Information

| Field | Description |
|-------|-------------|
| `issuing_country` | ISO 3166-1 alpha-2 country code |
| `issuing_country_name` | Full country name |
| `issuing_institution` | Insurance institution name |
| `institution_code` | Institution identification code |
| `card_number` | Card identification number |
| `issue_date` | Card issue date (YYYY-MM-DD) |
| `expiry_date` | Card expiry date (YYYY-MM-DD) |

### Cardholder Information

| Field | Description |
|-------|-------------|
| `surname` | Family name (Field 1) |
| `given_names` | First and middle names (Field 2) |
| `date_of_birth` | Date of birth (Field 3) |
| `personal_id` | Personal identification number (Field 4) |

### EHIC Card Fields (Standard Layout)

| Field | Content |
|-------|---------|
| Field 1 | Surname (Family name) |
| Field 2 | Given names (First names) |
| Field 3 | Date of birth (DD/MM/YYYY on card) |
| Field 4 | Personal identification number |
| Field 5 | Institution identification number |
| Field 6 | Card ID number |
| Field 7 | Expiry date (DD/MM/YYYY) |
| Field 8 | Country ISO code (2 letters) |
| Field 9 | Institution name |

### Participating Countries

**EU Member States (27):**
AT, BE, BG, HR, CY, CZ, DK, EE, FI, FR, DE, GR, HU, IE, IT, LV, LT, LU, MT, NL, PL, PT, RO, SK, SI, ES, SE

**EEA (Non-EU):**
IS (Iceland), LI (Liechtenstein), NO (Norway)

**EFTA:**
CH (Switzerland - bilateral agreement)

**UK (Post-Brexit):**
GB (United Kingdom - GHIC arrangement)

## Examples

### 001 - Standard EU EHIC (German Card - Typical Case)
A standard EHIC issued by Germany (AOK Bayern). Demonstrates:
- Standard EU member state card
- All mandatory fields populated
- Valid expiry date
- Institution identification codes

### 002 - UK GHIC (Post-Brexit - Edge Case)
A UK Global Health Insurance Card issued post-Brexit. Demonstrates:
- GHIC-specific fields
- NHS number inclusion
- Post-Brexit coverage rules
- UK-specific institution codes

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. Country codes must be valid ISO 3166-1 alpha-2 codes
3. Card must be issued by an EU/EEA member state, Switzerland, or UK
4. Expiry date determines card validity
5. Institution codes should match issuing country format

## Coverage Notes

**EHIC Covers:**
- Necessary medical treatment during temporary stay
- Treatment of chronic conditions
- Prenatal and obstetric care
- Kidney dialysis (with prior arrangement)
- Oxygen therapy (with prior arrangement)

**EHIC Does NOT Cover:**
- Treatment that is the purpose of travel
- Private healthcare
- Repatriation costs
- Lost or stolen property
- Mountain rescue in ski resorts (some countries)
