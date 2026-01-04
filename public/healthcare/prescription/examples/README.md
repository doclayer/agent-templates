# Prescription Document Extraction - Examples

This directory contains example inputs and expected outputs for the Prescription Document Extractor agent.

## Schema Overview

The extraction schema captures comprehensive prescription data including:

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "prescription" |
| `prescription_type` | enum | written, printed, electronic, or label |
| `prescription_date` | date | Date written in ISO 8601 format (YYYY-MM-DD) |

### Prescriber Information

| Field | Description |
|-------|-------------|
| `name` | Prescriber's full name with credentials |
| `credentials` | Professional designation (MD, DO, NP, PA, DDS) |
| `npi` | 10-digit National Provider Identifier |
| `dea_number` | DEA registration number (required for controlled substances) |
| `state_license` | State medical license number |
| `practice_name` | Name of medical practice or facility |

### Medication Details

| Field | Description |
|-------|-------------|
| `drug_name` | Medication name as written |
| `brand_or_generic` | Whether brand, generic, or either is specified |
| `strength` | Medication strength (e.g., "500") |
| `strength_unit` | Unit of strength (mg, mcg, mL) |
| `dosage_form` | Physical form (tablet, capsule, liquid, etc.) |
| `ndc` | 11-digit National Drug Code |

### Sig (Directions) Fields

| Abbreviation | Meaning |
|--------------|---------|
| PO | By mouth (per os) |
| BID | Twice daily |
| TID | Three times daily |
| QID | Four times daily |
| PRN | As needed |
| QD | Once daily |
| QHS | At bedtime |
| AC | Before meals |
| PC | After meals |

### Controlled Substance Schedules

| Schedule | Description | Refills Allowed |
|----------|-------------|-----------------|
| II | High abuse potential (oxycodone, amphetamines) | None - new Rx required |
| III | Moderate potential (Tylenol #3, testosterone) | Up to 5 in 6 months |
| IV | Lower potential (benzodiazepines, zolpidem) | Up to 5 in 6 months |
| V | Lowest potential (pregabalin, some cough meds) | Up to 5 in 6 months |

### DAW (Dispense As Written) Codes

| Code | Meaning |
|------|---------|
| 0 | No product selection indicated |
| 1 | Substitution not allowed by prescriber |
| 2 | Substitution allowed - patient requested brand |
| 3 | Substitution allowed - pharmacist selected |
| 4 | Substitution allowed - generic not in stock |
| 5 | Substitution allowed - brand dispensed as generic |

## Examples

### 001 - Standard Non-Controlled Prescription (Typical Case)
A standard prescription for lisinopril (blood pressure medication). Demonstrates:
- Non-controlled medication
- Standard sig interpretation
- Refill authorization
- DAW code usage

### 002 - Schedule II Controlled Substance (Edge Case)
A prescription for oxycodone (Schedule II controlled). Demonstrates:
- Controlled substance requirements
- DEA number requirement
- No refills allowed
- Hard copy/written prescription requirements
- State PMP reporting

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. NPI numbers must be exactly 10 digits
3. DEA numbers follow format: 2 letters + 6 digits + 1 check digit
4. Schedule II prescriptions cannot have refills
5. Quantity must be reasonable for the duration prescribed
6. Controlled substances require prescriber signature (not stamped)
