# UK Passport Extraction - Field Descriptions

This document describes all fields extracted from United Kingdom passports.

## Core Identity Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "uk_passport" |
| `passport_number` | string | 9-character passport number |
| `surname` | string | Family name / Surname |
| `given_names` | string | Given names |
| `full_name` | string | Complete name |

## Nationality Fields

| Field | Type | Description |
|-------|------|-------------|
| `nationality` | string | British nationality type (see below) |
| `nationality_code` | string | "GBR" (3-letter code) |

### British Nationality Types
- BRITISH CITIZEN - Full UK citizenship
- BRITISH OVERSEAS TERRITORIES CITIZEN
- BRITISH OVERSEAS CITIZEN
- BRITISH SUBJECT
- BRITISH NATIONAL (OVERSEAS) - Hong Kong BN(O)
- BRITISH PROTECTED PERSON

## Date Fields

All dates are normalized to ISO 8601 format (YYYY-MM-DD).

| Field | Type | Description |
|-------|------|-------------|
| `date_of_birth` | string | Date of birth |
| `issue_date` | string | Date passport was issued |
| `expiry_date` | string | Date passport expires |

## Biographical Fields

| Field | Type | Description |
|-------|------|-------------|
| `sex` | string | "M", "F", or "X" |
| `place_of_birth` | string | City/Country of birth |

## Document Metadata

| Field | Type | Description |
|-------|------|-------------|
| `issuing_authority` | string | HMPO (His/Her Majesty's Passport Office) |
| `passport_type` | string | P (standard), D (diplomatic), S (service) |
| `biometric` | boolean | True if biometric chip symbol present |
| `document_format` | string | "pre_brexit" or "post_brexit" |
| `observations` | string | Any observations/endorsements |
| `document_status` | string | "valid", "expired", or "expiring_soon" |

## Machine Readable Zone (MRZ)

| Field | Type | Description |
|-------|------|-------------|
| `mrz_line_1` | string | First line of MRZ (44 characters) |
| `mrz_line_2` | string | Second line of MRZ (44 characters) |
| `mrz_valid` | boolean | True if all check digits validate |

## Passport Format Identification

### Post-Brexit (2020+)
- Blue cover
- No "EUROPEAN UNION" text
- "BRITISH PASSPORT" text
- Made by De La Rue or Thales

### Pre-Brexit (2006-2020)
- Burgundy cover
- "EUROPEAN UNION" text
- "UNITED KINGDOM OF GREAT BRITAIN AND NORTHERN IRELAND"

## Validity Notes

- Adult passports: 10 years validity
- Child passports (under 16): 5 years validity
- For EU/Schengen travel: Need 6 months validity remaining
