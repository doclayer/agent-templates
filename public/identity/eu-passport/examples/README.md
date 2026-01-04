# EU Passport Extraction - Field Descriptions

This document describes all fields extracted from European Union member state passports.

## EU Member States (27 countries)

AT (Austria), BE (Belgium), BG (Bulgaria), HR (Croatia), CY (Cyprus),
CZ (Czechia), DK (Denmark), EE (Estonia), FI (Finland), FR (France),
DE (Germany), GR (Greece), HU (Hungary), IE (Ireland), IT (Italy),
LV (Latvia), LT (Lithuania), LU (Luxembourg), MT (Malta), NL (Netherlands),
PL (Poland), PT (Portugal), RO (Romania), SK (Slovakia), SI (Slovenia),
ES (Spain), SE (Sweden)

## Core Identity Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "eu_passport" |
| `passport_number` | string | Passport number (format varies by country) |
| `issuing_country` | string | 2-letter ISO country code |
| `issuing_country_name` | string | Full country name in English |
| `surname` | string | Family name (may include accents) |
| `given_names` | string | Given names |
| `full_name` | string | Complete name |

## Nationality Fields

| Field | Type | Description |
|-------|------|-------------|
| `nationality` | string | Nationality in local language |
| `nationality_code` | string | 3-letter code from MRZ (DEU, FRA, ESP, etc.) |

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
| `sex` | string | "M", "F", or "X" (for countries supporting X) |
| `place_of_birth` | string | City/Country of birth |
| `height` | string | Height if shown (varies by country) |
| `eye_color` | string | Eye color if shown (varies by country) |

## Document Metadata

| Field | Type | Description |
|-------|------|-------------|
| `issuing_authority` | string | Authority that issued the passport |
| `personal_number` | string | National ID number if present in MRZ |
| `biometric` | boolean | True if biometric chip symbol present |
| `schengen_area` | boolean | True if issuing country is in Schengen |
| `document_status` | string | "valid", "expired", or "expiring_soon" |

## Machine Readable Zone (MRZ)

| Field | Type | Description |
|-------|------|-------------|
| `mrz_line_1` | string | First line of MRZ (44 characters) |
| `mrz_line_2` | string | Second line of MRZ (44 characters) |
| `mrz_valid` | boolean | True if all check digits validate |

## Schengen Area Countries

**EU Schengen**: AT, BE, CZ, DK, EE, FI, FR, DE, GR, HU, IT, LV, LT, LU, MT, NL, PL, PT, SK, SI, ES, SE, HR (joined 2023)

**Non-Schengen EU**: IE (Ireland), CY (Cyprus), BG, RO (joining process)

## Country-Specific Passport Labels

| Country | Labels |
|---------|--------|
| Germany | Reisepass / Passport / Passeport |
| France | Passeport / Passport |
| Spain | Pasaporte / Passport / Passeport |
| Italy | Passaporto / Passport / Passeport |
| Netherlands | Paspoort / Passport / Passeport |
| Poland | Paszport / Passport / Passeport |

## Date Format Variations by Country

| Format | Countries |
|--------|-----------|
| DD.MM.YYYY | Germany, Austria, Switzerland |
| DD/MM/YYYY | France, Italy, Spain, Portugal |
| DD-MM-YYYY | Netherlands, Belgium |
