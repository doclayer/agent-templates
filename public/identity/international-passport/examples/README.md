# International Passport Extraction - Field Descriptions

This document describes all fields extracted from ICAO 9303 compliant passports from any country worldwide.

## ICAO 9303 Standard

All machine-readable passports worldwide follow ICAO Document 9303:
- TD3 format (passport booklet)
- 2-line MRZ at bottom of data page
- Standardized field positions
- Check digit validation

This template handles passports from ALL 193 UN member states.

## Core Identity Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "passport" |
| `passport_number` | string | Passport number from MRZ |
| `issuing_country_code` | string | 3-letter ISO country code |
| `issuing_country_name` | string | Full country name in English |
| `surname` | string | Family name / Surname |
| `given_names` | string | Given names / First names |
| `full_name` | string | Complete name |
| `nationality` | string | Nationality as printed |
| `nationality_code` | string | 3-letter code from MRZ |

## Date Fields

All dates are normalized to ISO 8601 format (YYYY-MM-DD).

| Field | Type | Description |
|-------|------|-------------|
| `date_of_birth` | string | Date of birth |
| `issue_date` | string | Date passport was issued (if visible) |
| `expiry_date` | string | Date passport expires |

## Biographical Fields

| Field | Type | Description |
|-------|------|-------------|
| `sex` | string | M, F, X, or < (unspecified) |
| `place_of_birth` | string | Birth location if shown |

## Document Metadata

| Field | Type | Description |
|-------|------|-------------|
| `issuing_authority` | string | Authority if shown |
| `personal_number` | string | National ID in optional data |
| `biometric` | boolean | Biometric chip present |
| `passport_type` | string | P/PO/PD/PS/PA |
| `document_status` | string | valid/expired/expiring_soon |

## Machine Readable Zone (MRZ)

| Field | Type | Description |
|-------|------|-------------|
| `mrz_line_1` | string | First line (44 characters) |
| `mrz_line_2` | string | Second line (44 characters) |
| `mrz_valid` | boolean | All check digits valid |
| `mrz_check_digits` | object | Individual check digit values |

## TD3 MRZ Structure

### Line 1 (44 characters)
```
P<USASMITH<<JOHN<WILLIAM<<<<<<<<<<<<<<<<<<<<<
```
- Position 1-2: Document type (P, PO, PD, PS)
- Position 3-5: Issuing state (3-letter ICAO code)
- Position 6-44: Name: SURNAME<<GIVEN<NAMES<<<...

### Line 2 (44 characters)
```
1234567890USA8503151M3001190<<<<<<<<<<<<<<06
```
- Position 1-9: Passport number
- Position 10: Check digit for passport number
- Position 11-13: Nationality (3-letter code)
- Position 14-19: Date of birth (YYMMDD)
- Position 20: Check digit for DOB
- Position 21: Sex (M/F/X/<)
- Position 22-27: Expiry date (YYMMDD)
- Position 28: Check digit for expiry
- Position 29-42: Optional data (personal number, etc.)
- Position 43: Check digit for optional data
- Position 44: Composite check digit

## Check Digit Calculation (Mod 10)

Weights: 7, 3, 1, 7, 3, 1, ... (repeating)
Characters: 0-9 = 0-9, A-Z = 10-35, < = 0

```
Sum = SUM(character_value x weight)
Check digit = Sum mod 10
```

## Passport Type Codes

| Code | Description |
|------|-------------|
| P | Ordinary passport |
| PO | Official passport |
| PD | Diplomatic passport |
| PS | Service passport |
| PA | Alien's passport (some countries) |

## Common Country Codes (ISO 3166-1 alpha-3)

| Region | Countries |
|--------|-----------|
| Americas | USA, CAN, MEX, BRA, ARG, COL, PER, CHL |
| Europe | GBR, DEU, FRA, ITA, ESP, NLD, BEL, POL, UKR, RUS |
| Asia | CHN, JPN, KOR, IND, THA, VNM, IDN, MYS, SGP, PHL |
| Middle East | SAU, ARE, ISR, TUR, IRN, IRQ, EGY, JOR |
| Africa | ZAF, NGA, KEN, ETH, EGY, MAR, TUN, GHA |
| Oceania | AUS, NZL, FJI, PNG |

## Special Character Handling in Names

MRZ only allows A-Z, 0-9, and <. Common mappings:
- German: U, A, O -> UE, AE, OE or U, A, O
- French: E, E, E -> E
- Spanish: N -> N
- Nordic: O -> OE or O, AE -> AE

Extract PRINTED name (with accents) separately from MRZ name.

## Date Handling

MRZ dates are YYMMDD format:
- For birth dates: Use century based on reasonable age
- For expiry dates: 00-50 -> 2000-2050, 51-99 -> 1951-1999
