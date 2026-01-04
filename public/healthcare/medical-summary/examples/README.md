# Medical Summary Extraction - Examples

This directory contains example inputs and expected outputs for the Medical Summary Document Extractor agent.

## Schema Overview

The extraction schema captures comprehensive clinical documentation including:

### Document Types

| Type | Description |
|------|-------------|
| `discharge` | Hospital discharge summary |
| `admission` | Admission summary/H&P |
| `h_and_p` | History and Physical |
| `operative` | Operative/Procedure report |
| `consultation` | Specialist consultation |
| `progress` | Progress note |

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "medical_summary" |
| `summary_type` | enum | Type of clinical document |
| `document_date` | date | Document date in ISO 8601 format |
| `document_status` | enum | Draft, Final, or Addendum |

### Patient Demographics

| Field | Description |
|-------|-------------|
| `name` | Patient full name |
| `date_of_birth` | DOB in YYYY-MM-DD format |
| `age` | Age at time of encounter |
| `gender` | Patient gender |
| `mrn` | Medical Record Number |
| `account_number` | Encounter/Visit number |

### Encounter Information

| Field | Description |
|-------|-------------|
| `admission_date` | Date of hospital admission |
| `discharge_date` | Date of discharge |
| `length_of_stay` | Number of days hospitalized |
| `admission_type` | Elective, Emergency, or Urgent |
| `discharge_disposition` | Where patient went after discharge |

### Discharge Disposition Codes

| Code | Description |
|------|-------------|
| 01 | Home or self care |
| 02 | Short-term general hospital |
| 03 | Skilled nursing facility (SNF) |
| 06 | Home with home health agency |
| 07 | Left against medical advice (AMA) |
| 20 | Expired |
| 62 | Inpatient rehabilitation facility |
| 63 | Long-term care hospital |

### Diagnosis Structure

Each diagnosis includes:
- `diagnosis` - Description text
- `icd_code` - ICD-10-CM code
- `type` - Principal or Secondary
- `poa` - Present on Admission (Y/N/U)

### Medication Reconciliation

Discharge medications track:
- Whether medication is new, changed, or discontinued
- Specific instructions for patient
- Duration if time-limited

## Examples

### 001 - Hospital Discharge Summary (Typical Case)
A standard discharge summary for pneumonia hospitalization. Demonstrates:
- Admission and discharge diagnoses with ICD-10 codes
- Medication reconciliation
- Follow-up appointments
- Discharge instructions

### 002 - Post-Surgical Discharge (Edge Case)
A complex surgical discharge following appendectomy. Demonstrates:
- Procedure documentation with CPT codes
- Surgeon and anesthesia information
- Wound care instructions
- Activity restrictions
- Multiple consulting physicians

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. ICD-10-CM codes should follow standard format (letter + digits)
3. Discharge date must be on or after admission date
4. Length of stay should match date difference
5. At least one principal diagnosis required
6. Follow-up appointments should have timeframe or scheduled date
