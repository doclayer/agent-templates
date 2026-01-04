# US Driver's License Extraction - Field Descriptions

This document describes all fields extracted from US state-issued driver's licenses.

## Core Identity Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "us_drivers_license" |
| `license_number` | string | State-issued license number |
| `state` | string | 2-letter state code |
| `state_full` | string | Full state name |
| `full_name` | string | Complete name as printed |
| `last_name` | string | Family name / Surname |
| `first_name` | string | First name |
| `middle_name` | string | Middle name if present |
| `suffix` | string | Jr, Sr, III, etc. |

## Date Fields

All dates are normalized to ISO 8601 format (YYYY-MM-DD).

| Field | Type | Description |
|-------|------|-------------|
| `date_of_birth` | string | Date of birth |
| `issue_date` | string | Date license was issued |
| `expiry_date` | string | Date license expires |

## Physical Description

| Field | Type | Description |
|-------|------|-------------|
| `sex` | string | "M" or "F" |
| `height` | string | Height (e.g., "5-10") |
| `weight` | string | Weight in lbs |
| `eye_color` | string | Eye color code |
| `hair_color` | string | Hair color |

### Eye Color Codes
- BLU - Blue
- BRN - Brown
- GRN - Green
- HAZ - Hazel
- GRY - Gray
- BLK - Black
- PNK - Pink
- DIC - Dichromatic
- UNK - Unknown

## Address

| Field | Type | Description |
|-------|------|-------------|
| `address.street` | string | Street address |
| `address.city` | string | City |
| `address.state` | string | State |
| `address.zip` | string | ZIP code |

## License Information

| Field | Type | Description |
|-------|------|-------------|
| `license_class` | string | Class of license |
| `restrictions` | string | Driving restrictions |
| `endorsements` | string | Special endorsements |
| `real_id_compliant` | boolean | REAL ID star present |
| `organ_donor` | boolean | Organ donor designation |
| `veteran` | boolean | Veteran designation |
| `document_discriminator` | string | DD number |
| `document_status` | string | valid/expired/expiring_soon |

## License Classes

| Class | Description |
|-------|-------------|
| D | Standard non-commercial |
| C | Standard passenger vehicles |
| B | Large trucks, buses |
| A | Commercial (tractor-trailers) |
| M | Motorcycle |

## Common Restrictions

| Code | Description |
|------|-------------|
| A | Corrective lenses required |
| B | Mechanical aid (hand controls) |
| C | Business use only |
| D | Daylight driving only |
| E | No expressway driving |
| G | Limited to vehicles with ignition interlock |

## State-Specific License Number Formats

| State | Format |
|-------|--------|
| California | Letter + 7 digits (e.g., D1234567) |
| Texas | 8 digits |
| New York | 9 digits or Letter + 18 alphanumeric |
| Florida | Letter + 12 digits |

## REAL ID Compliance

REAL ID compliant licenses display:
- Gold or black star in upper right corner
- "REAL ID" text
- Required for domestic air travel (TSA) as of 2025
