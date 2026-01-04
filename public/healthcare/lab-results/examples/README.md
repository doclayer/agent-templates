# Laboratory Results Extraction - Examples

This directory contains example inputs and expected outputs for the Laboratory Results Extractor agent.

## Schema Overview

The extraction schema captures comprehensive laboratory test data including:

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "lab_results" |
| `report_date` | date | Report date in ISO 8601 format (YYYY-MM-DD) |
| `report_time` | string | Report time in HH:MM format |
| `report_status` | enum | Final, Preliminary, Corrected, or Amended |

### Laboratory Information

| Field | Description |
|-------|-------------|
| `lab_name` | Name of the performing laboratory |
| `lab_address` | Full address of the laboratory |
| `clia_number` | CLIA certification number (format: ##D#######) |
| `npi` | 10-digit National Provider Identifier |
| `medical_director` | Name of the laboratory medical director |

### Patient Information

| Field | Description |
|-------|-------------|
| `name` | Patient full name |
| `date_of_birth` | Patient DOB in YYYY-MM-DD format |
| `gender` | M (Male), F (Female), or U (Unknown) |
| `mrn` | Medical Record Number |
| `account_number` | Encounter/Visit account number |

### Test Results Structure

#### Test Panels
Groups of related tests (e.g., Comprehensive Metabolic Panel):
- `panel_name` - Name of the test panel
- `panel_code` - LOINC or internal panel code
- `tests[]` - Array of individual test results

#### Individual Test Fields
| Field | Description |
|-------|-------------|
| `test_name` | Name of the test |
| `test_code` | LOINC code (e.g., "2160-0" for Creatinine) |
| `result` | Numeric or text result value |
| `result_unit` | Unit of measurement (mg/dL, mEq/L, etc.) |
| `reference_range` | Normal range as displayed |
| `reference_range_low` | Lower limit of normal |
| `reference_range_high` | Upper limit of normal |
| `flag` | Abnormal indicator (H, L, HH, LL, C, A, Normal) |

### Flag Meanings

| Flag | Meaning |
|------|---------|
| H | High (above reference range) |
| L | Low (below reference range) |
| HH | Critical High (panic value) |
| LL | Critical Low (panic value) |
| C | Critical (requires immediate notification) |
| A | Abnormal (for non-numeric results) |

### Common LOINC Codes

| Test | LOINC Code |
|------|------------|
| Glucose | 2345-7 |
| BUN | 3094-0 |
| Creatinine | 2160-0 |
| Sodium | 2951-2 |
| Potassium | 2823-3 |
| WBC | 6690-2 |
| Hemoglobin | 718-7 |
| Hematocrit | 4544-3 |
| Platelets | 777-3 |

## Examples

### 001 - Comprehensive Metabolic Panel (Typical Case)
A standard CMP result for a routine health screening. Demonstrates:
- Normal and abnormal values
- Reference ranges
- Flag indicators
- Calculated values (eGFR, anion gap)

### 002 - Critical Values with Microbiology (Edge Case)
A complex case with critical potassium requiring notification, plus urine culture results. Demonstrates:
- Critical value handling
- Microbiology culture and sensitivity results
- Multiple test panels
- Provider notification documentation

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. Times must be in 24-hour format (HH:MM)
3. NPI numbers must be exactly 10 digits
4. CLIA numbers follow pattern ##D#######
5. Reference ranges should include units
6. Critical values must have notification documentation
