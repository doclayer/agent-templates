# CMS-1500 Claim Form Extractor - Examples

This directory contains example inputs and expected outputs for the CMS-1500 (HCFA-1500) professional claim form extractor.

## Overview

The CMS-1500 is the standard health insurance claim form used in the United States for:
- Physician and professional services
- Outpatient facility services
- Ambulatory surgical centers
- Independent laboratories
- Durable medical equipment (DME)
- Ambulance services

The current form version is 02/12, approved by the National Uniform Claim Committee (NUCC).

## Schema

The `schema.json` file defines the JSON structure for extracted CMS-1500 data, including:

- **carrier_info**: Payer/insurance carrier details (Box 1, payer name, address, ID)
- **insured_info**: Policyholder information (Boxes 1a, 4, 7, 11)
- **patient_info**: Patient demographics (Boxes 2, 3, 5, 6, 8, 10)
- **other_insurance**: Secondary insurance details (Box 9)
- **condition_info**: Illness/injury dates and related information (Boxes 10d, 14-18)
- **referring_provider**: Referring physician details (Box 17)
- **diagnosis_codes**: ICD-10/ICD-9 diagnosis codes (Box 21, up to 12 codes A-L)
- **service_lines**: Itemized services (Box 24, up to 6 lines per form)
- **billing_info**: Charges, payments, tax ID (Boxes 25-31)
- **facility_info**: Service facility location (Box 32)
- **billing_provider**: Billing provider details (Box 33)
- **prior_authorization**: Prior auth number (Box 23)
- **additional_claim_info**: Supplemental information (Boxes 19, 20, 22)
- **calculated_fields**: Derived totals and counts
- **validation**: Data quality checks

## Examples

### Example 001: Office Visit with Rapid Tests

**Scenario**: A routine office visit for a patient with upper respiratory symptoms at a family medicine clinic.

**Key Features**:
- Group health insurance (Blue Cross Blue Shield)
- Self-insured patient (relationship = Self)
- 3 service lines on single date
- ICD-10 codes: J06.9 (acute upper respiratory infection), R05.9 (cough), R50.9 (fever)
- CPT codes: 99214 (established patient E/M), 87880 (strep test), 94760 (pulse oximetry)
- Place of Service: 11 (Office)
- No accidents, no hospitalization
- Modifier 25 on E/M code

**Files**:
- `001/input.txt`: Text representation of the CMS-1500 form
- `001/output.json`: Expected JSON extraction

### Example 002: Motor Vehicle Accident with Multiple Providers

**Scenario**: An orthopedic evaluation following a motor vehicle accident, involving imaging and physical therapy services.

**Key Features**:
- Medicare as primary with secondary Medigap insurance
- Auto accident related condition (Box 10b = Yes)
- Prior authorization required
- Hospitalization dates present
- Disability dates (unable to work)
- 6 service lines across 2 dates
- Multiple rendering providers (physician and physical therapist)
- Outside lab charges
- ICD-10 codes for injuries: S13.4XXA (cervical sprain), S43.401A (shoulder injury), M54.5 (low back pain), S00.93XA (head contusion), R51.9 (headache)
- CPT codes: 99204, 72148 (lumbar MRI), 73221 (shoulder MRI), 99214, 97110 (therapeutic exercises), 97140 (manual therapy)
- Modifiers: 25 (separate E/M), RT (right side)
- Referring provider present
- Additional claim information describing accident

**Files**:
- `002/input.txt`: Text representation of the CMS-1500 form
- `002/output.json`: Expected JSON extraction

## Key CMS-1500 Boxes Reference

| Box | Field Name | Description |
|-----|------------|-------------|
| 1 | Payer Type | Medicare, Medicaid, Tricare, ChampVA, Group, FECA, Other |
| 1a | Insured's ID | Policy/member number |
| 2 | Patient Name | Last, First, Middle Initial |
| 3 | Patient DOB/Sex | Date of birth and gender |
| 4 | Insured's Name | Policyholder name |
| 5 | Patient Address | Street, city, state, ZIP, phone |
| 6 | Relationship | Self, Spouse, Child, Other |
| 9 | Other Insured | Secondary insurance info |
| 10 | Condition Related | Employment, auto, other accident |
| 11 | Insured's Info | Group number, plan name |
| 14 | Date of Illness | Onset date with qualifier |
| 17 | Referring Provider | Name and NPI |
| 18 | Hospitalization | Related admission dates |
| 21 | Diagnosis Codes | ICD-10 (indicator 0) or ICD-9 (indicator 9) |
| 23 | Prior Auth | Authorization number |
| 24 | Service Lines | DOS, POS, CPT, modifiers, charges, units |
| 25 | Tax ID | Federal EIN or SSN |
| 26 | Patient Account | Provider's account number |
| 27 | Accept Assignment | Medicare assignment acceptance |
| 28 | Total Charge | Sum of all line charges |
| 29 | Amount Paid | Patient payments |
| 31 | Provider Signature | Certifying signature and date |
| 32 | Service Facility | Where services rendered |
| 33 | Billing Provider | Who bills for services |

## Place of Service Codes (Common)

| Code | Description |
|------|-------------|
| 11 | Office |
| 12 | Home |
| 21 | Inpatient Hospital |
| 22 | Outpatient Hospital |
| 23 | Emergency Room |
| 24 | Ambulatory Surgical Center |
| 31 | Skilled Nursing Facility |
| 81 | Independent Laboratory |

## Validation Checks

The extractor performs these validation checks:
- **required_fields_present**: Patient name, DOB, sex, diagnosis codes, service lines, billing provider
- **npi_format_valid**: All NPI numbers are exactly 10 digits
- **icd_codes_valid**: Diagnosis codes follow ICD-10 (or ICD-9) format
- **cpt_codes_valid**: Procedure codes are valid CPT/HCPCS format
- **pos_codes_valid**: Place of service codes are recognized
- **charges_match_total**: Sum of line charges equals total charge
- **dates_logical**: Service dates are consistent and logical
