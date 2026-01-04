# US Passport Extraction - Field Descriptions

This document describes all fields extracted from United States passports.

## Core Identity Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "us_passport" |
| `passport_number` | string | 9-character alphanumeric passport number |
| `book_number` | string | Passport book number from page 1 (separate from passport number) |
| `surname` | string | Family name / Last name |
| `given_names` | string | First and middle names |
| `full_name` | string | Complete name as printed on passport |
| `nationality` | string | Nationality, typically "UNITED STATES" |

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
| `sex` | string | "M" for Male, "F" for Female |
| `place_of_birth` | string | City and State/Country of birth |

## Document Metadata

| Field | Type | Description |
|-------|------|-------------|
| `issuing_authority` | string | United States Department of State |
| `endorsements` | string | Any special endorsements or annotations |
| `document_status` | string | "valid", "expired", or "expiring_soon" |

## Machine Readable Zone (MRZ)

| Field | Type | Description |
|-------|------|-------------|
| `mrz_line_1` | string | First line of MRZ (44 characters) |
| `mrz_line_2` | string | Second line of MRZ (44 characters) |
| `mrz_valid` | boolean | True if all MRZ check digits validate |

## MRZ Structure (TD3 Format)

### Line 1 (44 characters)
- Positions 1-2: Document type (P<)
- Positions 3-5: Issuing country (USA)
- Positions 6-44: Name (SURNAME<<GIVEN<NAMES, padded with <)

### Line 2 (44 characters)
- Positions 1-9: Passport number
- Position 10: Check digit for passport number
- Positions 11-13: Nationality (USA)
- Positions 14-19: Date of birth (YYMMDD)
- Position 20: Check digit for DOB
- Position 21: Sex (M/F)
- Positions 22-27: Expiry date (YYMMDD)
- Position 28: Check digit for expiry
- Positions 29-42: Optional data
- Position 43: Check digit for optional data
- Position 44: Overall check digit

## Document Status Logic

- **valid**: Expiry date is more than 6 months from today
- **expiring_soon**: Expiry date is within 6 months
- **expired**: Expiry date has passed

## Notes

- All passport numbers follow the 9-character alphanumeric format
- MRZ names are transliterated (no accents, all uppercase)
- Visual zone may contain accented characters
