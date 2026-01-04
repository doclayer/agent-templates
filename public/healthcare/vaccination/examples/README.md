# Vaccination Record Extraction - Examples

This directory contains example inputs and expected outputs for the Vaccination Record Extractor agent.

## Schema Overview

The extraction schema captures comprehensive vaccination data including:

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "vaccination_record" |
| `record_type` | enum | cdc_card, iis_printout, yellow_card, eu_dcc, digital_certificate, state_record |
| `document_date` | date | Date record was generated in ISO 8601 format (YYYY-MM-DD) |

### Patient Information

| Field | Description |
|-------|-------------|
| `name` | Patient's full name |
| `date_of_birth` | Patient's date of birth (YYYY-MM-DD) |
| `patient_id` | Patient or medical record number |
| `gender` | M, F, O, or U |
| `address` | Patient's address |

### Vaccination Entry Fields

| Field | Description |
|-------|-------------|
| `vaccine_type` | Category (COVID-19, Influenza, Tdap, MMR, Hepatitis B, etc.) |
| `disease_target` | Array of diseases the vaccine protects against |
| `vaccine_name` | Product name (e.g., Comirnaty, Fluzone, Boostrix) |
| `manufacturer` | Vaccine manufacturer |
| `lot_number` | Lot or batch number for traceability |
| `dose_number` | Dose in series (1, 2, 3, Booster) |
| `administration_date` | Date vaccine was administered |
| `site` | Injection site (left arm, right deltoid, etc.) |
| `route` | Route of administration (IM, SC, ID, Oral, Nasal) |
| `cvx_code` | CDC CVX vaccine code |
| `ndc` | National Drug Code |

### Common CVX Codes

| Code | Vaccine |
|------|---------|
| 207 | Pfizer COVID-19 (original) |
| 208 | Moderna COVID-19 (original) |
| 212 | Janssen COVID-19 |
| 300 | Pfizer Bivalent |
| 301 | Moderna Bivalent |
| 308 | COVID-19 2023-2024 Formula |
| 03 | MMR |
| 08 | Hepatitis B |
| 10 | Polio (IPV) |
| 20 | DTaP |
| 21 | Varicella |
| 33 | Pneumococcal (PPSV23) |
| 88 | Influenza |
| 115 | Tdap |
| 183 | Yellow Fever |
| 187 | Shingrix (Zoster recombinant) |
| 197 | Influenza Quadrivalent |

### Common Route Abbreviations

| Route | Description |
|-------|-------------|
| IM | Intramuscular |
| SC | Subcutaneous |
| ID | Intradermal |
| Oral | By mouth |
| Nasal | Intranasal spray |

## Examples

### 001 - State Immunization Registry Record (Typical Case)

A comprehensive immunization record from a State Immunization Information System (IIS). Demonstrates:
- Multiple vaccine types (Influenza, Tdap, Hepatitis B, Pneumococcal, Shingles)
- Complete vaccination series (Hepatitis B 3-dose, Shingrix 2-dose)
- Multiple administering facilities (pharmacies, clinics, hospitals)
- Standard adult immunizations
- Lot numbers, NDC codes, and CVX codes
- Future vaccination due dates

### 002 - COVID-19 CDC Vaccination Card (Edge Case)

A CDC COVID-19 vaccination record card with complete vaccine series. Demonstrates:
- mRNA COVID-19 vaccine (Pfizer-BioNTech)
- Primary series (2 doses)
- Multiple boosters including bivalent and 2023-2024 updated formulas
- COVID-specific extraction fields
- SMART Health Card information
- Multiple healthcare providers (hospitals, pharmacies)
- Evolution of COVID-19 vaccine formulations over time

## Supported Document Types

### US Documents
- CDC Immunization Record Card
- State Immunization Information System (IIS) printouts
- Official vaccination records
- School immunization forms
- International Certificate of Vaccination (Yellow Card)

### International Documents
- WHO International Certificate of Vaccination (Yellow Card)
- EU Digital COVID Certificate (EU DCC)
- UK NHS COVID Pass
- National immunization cards

### Digital Certificates
- SMART Health Card (SHC)
- EU DCC QR code
- National digital vaccine certificates

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. Lot numbers should be present for all vaccinations
3. Dose numbers should follow logical sequences
4. Administration dates should be reasonable (not in future, not before vaccine availability)
5. Multi-dose series should have appropriate intervals between doses
6. COVID-19 primary series requires appropriate spacing (typically 3-4 weeks for mRNA vaccines)
7. Provider/facility information should be present for each vaccination

## Dose Series Requirements

| Vaccine | Primary Series | Booster Schedule |
|---------|---------------|------------------|
| COVID-19 (mRNA) | 2 doses, 3-4 weeks apart | Varies by guidelines |
| Hepatitis B | 3 doses (0, 1, 6 months) | Generally not needed |
| Shingrix | 2 doses, 2-6 months apart | Not currently recommended |
| Tdap | 1 dose | Every 10 years (as Td or Tdap) |
| Influenza | 1 dose | Annually |
| Pneumococcal (PPSV23) | 1-2 doses | Per ACIP guidelines |
