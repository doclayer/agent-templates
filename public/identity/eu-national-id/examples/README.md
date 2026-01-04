# EU National ID Card Extraction - Field Descriptions

This document describes all fields extracted from European Union national identity cards.

## Overview

EU national ID cards are issued by member states and can be used for:
- Domestic identification
- Travel within EU/EEA/Schengen area
- Some countries accept them for travel to non-EU countries

Since August 2021, new EU ID cards follow standardized format (EU 2019/1157).

## Core Identity Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "eu_national_id" |
| `card_number` | string | ID card number |
| `issuing_country` | string | 2-letter ISO country code |
| `issuing_country_name` | string | Full country name |
| `surname` | string | Family name |
| `given_names` | string | Given names |
| `full_name` | string | Complete name |
| `nationality` | string | Nationality as printed |
| `nationality_code` | string | 3-letter code |

## Date Fields

All dates are normalized to ISO 8601 format (YYYY-MM-DD).

| Field | Type | Description |
|-------|------|-------------|
| `date_of_birth` | string | Date of birth |
| `issue_date` | string | Date card was issued |
| `expiry_date` | string | Date card expires |

## Biographical Fields

| Field | Type | Description |
|-------|------|-------------|
| `sex` | string | "M", "F", or "X" |
| `place_of_birth` | string | City/Country of birth |
| `address` | string | Address if shown |
| `height` | string | Height if shown |
| `eye_color` | string | Eye color if shown |

## Document Metadata

| Field | Type | Description |
|-------|------|-------------|
| `issuing_authority` | string | Authority that issued the card |
| `personal_number` | string | National personal ID number |
| `signature` | boolean | Whether signature present |
| `biometric` | boolean | Biometric chip present |
| `new_format` | boolean | Post-2021 EU standard |
| `schengen_travel_valid` | boolean | Valid for Schengen travel |
| `document_status` | string | valid/expired/expiring_soon |

## Machine Readable Zone (MRZ) - TD1 Format

| Field | Type | Description |
|-------|------|-------------|
| `mrz_line_1` | string | First line (30 characters) |
| `mrz_line_2` | string | Second line (30 characters) |
| `mrz_line_3` | string | Third line (30 characters) |
| `mrz_valid` | boolean | Check digits valid |

### TD1 MRZ Structure

**Line 1 (30 chars):** I<DEUC01X00T47<<<<<<<<<<<<<<<<
- Position 1-2: Document type
- Position 3-5: Issuing country
- Position 6-14: Document number
- Position 15: Check digit
- Position 16-30: Optional data

**Line 2 (30 chars):** 8401015F3101013DEU<<<<<<<<<<<4
- Position 1-6: Date of birth (YYMMDD)
- Position 7: Check digit for DOB
- Position 8: Sex
- Position 9-14: Expiry date (YYMMDD)
- Position 15: Check digit for expiry
- Position 16-18: Nationality
- Position 19-29: Optional data
- Position 30: Overall check digit

**Line 3 (30 chars):** MULLER<<ERIKA<<<<<<<<<<<<<<<<<<
- Full name (SURNAME<<GIVEN<NAMES)

## Country-Specific ID Cards

### Germany (Personalausweis)
- Card number: 9 alphanumeric characters
- Includes: Access number (CAN) for eID functions
- Multi-language: German/English/French

### France (Carte nationale d'identite)
- Card number: 12 digits
- New format since 2021 (credit card size)

### Spain (DNI)
- DNI number: 8 digits + letter
- Includes: NIE for foreigners

### Italy (Carta d'Identita Elettronica - CIE)
- Card number: 2 letters + 5 digits + 2 letters
- Includes: Tax code (Codice Fiscale)

### Netherlands (Identiteitskaart)
- BSN number (citizen service number)
- Card number: 9 alphanumeric

### Poland (Dowod osobisty)
- PESEL number (11 digits)
- Card number: 3 letters + 6 digits

## New EU Standard (Post-2021)

Features:
- ID-1 format (credit card size)
- Biometric chip with fingerprints and photo
- Enhanced security features
- EU flag with country code
- 10-year validity (5 years for minors/elderly)
- Machine readable zone (MRZ)
