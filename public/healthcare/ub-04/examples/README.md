# UB-04 Institutional Claim Extraction - Examples

This directory contains example inputs and expected outputs for the UB-04 (CMS-1450) Institutional Claim Extractor agent.

## Schema Overview

The extraction schema captures comprehensive UB-04 institutional claim data for hospital and facility billing.

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "ub_04" |
| `fl_4_type_of_bill` | string | 4-digit type of bill code |
| `fl_56_npi` | string | 10-digit facility NPI |

### Type of Bill (FL 4) Structure

The 4-digit Type of Bill code indicates facility type, bill classification, and frequency:

**First Digit - Type of Facility:**
| Code | Description |
|------|-------------|
| 1 | Hospital |
| 2 | Skilled Nursing Facility (SNF) |
| 3 | Home Health |
| 4 | Religious Nonmedical (Hospital) |
| 5 | Religious Nonmedical (Extended Care) |
| 6 | Intermediate Care |
| 7 | Clinic or Hospital-Based Renal Dialysis |
| 8 | Special Facility or Hospital ASC Surgery |

**Second Digit - Bill Classification:**
| Code | Description |
|------|-------------|
| 1 | Inpatient (Part A) |
| 2 | Inpatient (Part B) |
| 3 | Outpatient |
| 4 | Other (Part B) |
| 7 | Subacute Inpatient |
| 8 | Swing Beds |

**Third Digit - Frequency:**
| Code | Description |
|------|-------------|
| 1 | Admit Through Discharge |
| 2 | Interim - First Claim |
| 3 | Interim - Continuing |
| 4 | Interim - Last Claim |
| 7 | Replacement of Prior Claim |
| 8 | Void/Cancel Prior Claim |

### Common Revenue Codes

| Code Range | Description |
|------------|-------------|
| 0001 | Total Charges |
| 0100-0109 | Room & Board (General) |
| 0110-0119 | Room & Board (Private) |
| 0120-0129 | Room & Board (Semi-Private) |
| 0200-0219 | Intensive Care |
| 0250-0259 | Pharmacy |
| 0260-0269 | IV Therapy |
| 0270-0279 | Medical/Surgical Supplies |
| 0300-0319 | Laboratory |
| 0320-0329 | Radiology - Diagnostic |
| 0350-0359 | CT Scan |
| 0360-0369 | OR Services |
| 0370-0379 | Anesthesia |
| 0450-0459 | Emergency Room |
| 0610-0619 | MRI |
| 0730-0739 | EKG/ECG |

### Present on Admission (POA) Indicators

| Indicator | Meaning |
|-----------|---------|
| Y | Yes, present at time of inpatient admission |
| N | No, not present at time of admission |
| U | Unknown - documentation insufficient |
| W | Clinically undetermined |
| 1 | Unreported/Not used - exempt from POA reporting |

### Patient Status Codes (FL 17)

| Code | Description |
|------|-------------|
| 01 | Discharged to home or self-care |
| 02 | Discharged to short-term general hospital |
| 03 | Discharged to SNF |
| 04 | Discharged to ICF |
| 05 | Discharged to other institution |
| 06 | Discharged to home under HHA care |
| 07 | Left against medical advice |
| 20 | Expired |
| 30 | Still patient |

## Examples

### 001 - Inpatient Hospital Stay (Typical Case)
A standard inpatient hospital admission claim for pneumonia treatment. Demonstrates:
- Type of Bill 0111 (Hospital Inpatient, Admit Through Discharge)
- Multiple revenue codes (room/board, pharmacy, lab, imaging)
- ICD-10 diagnosis codes with POA indicators
- DRG assignment
- Primary and secondary payers

### 002 - Outpatient Emergency Room Visit (Edge Case)
An outpatient emergency room claim. Demonstrates:
- Type of Bill 0131 (Hospital Outpatient)
- Emergency room revenue codes (0450-series)
- Single service date
- CPT codes on revenue lines
- No inpatient admission

## Key UB-04 Form Locators

| FL | Field Name |
|----|------------|
| 1 | Provider Name and Address |
| 3a | Patient Control Number |
| 3b | Medical Record Number |
| 4 | Type of Bill |
| 5 | Federal Tax ID |
| 8b | Patient Name |
| 10 | Patient Birth Date |
| 11 | Patient Sex |
| 12 | Admission Date |
| 14 | Admission Type |
| 15 | Point of Origin |
| 17 | Patient Discharge Status |
| 42 | Revenue Code |
| 43 | Revenue Description |
| 44 | HCPCS/CPT Code |
| 47 | Total Charges |
| 50 | Payer Name |
| 56 | Facility NPI |
| 67 | Principal Diagnosis |
| 71 | DRG Code |
| 74 | Principal Procedure |
| 76 | Attending Provider |

## Validation Rules

1. Type of Bill must be a valid 4-digit code
2. All dates must be in ISO 8601 format (YYYY-MM-DD)
3. NPI numbers must be exactly 10 digits
4. Revenue codes must be 4 digits
5. ICD-10 codes should follow standard format
6. Total charges must equal sum of line item charges
7. Admission date must precede discharge date
8. POA indicators required for inpatient claims
