# Prior Authorization Document Extraction - Examples

This directory contains example inputs and expected outputs for the Prior Authorization Document Extractor agent.

## Schema Overview

The extraction schema captures comprehensive prior authorization data including requests, determinations, appeals, and peer-to-peer review information.

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "prior_authorization" |
| `document_subtype` | enum | request, determination, appeal, or peer_review |
| `document_date` | date | Document date in ISO 8601 format (YYYY-MM-DD) |

### Authorization Information

| Field | Description |
|-------|-------------|
| `authorization_number` | PA reference number |
| `request_date` | Date request was submitted |
| `determination_date` | Date decision was made |
| `status` | Pending, Approved, Denied, Partial, Modified, Cancelled |
| `urgency` | Standard, Urgent, or Expedited |

### Service Types

| Type | Description |
|------|-------------|
| Procedure | Medical or surgical procedures |
| Medication | Prescription drug authorization |
| DME | Durable Medical Equipment |
| Admission | Hospital admission |
| Imaging | MRI, CT, PET scans, etc. |
| Other | Specialist visits, therapy, etc. |

### Turnaround Time Requirements

| Type | Commercial | Medicare Advantage | Medicaid |
|------|------------|-------------------|----------|
| Standard | 15 calendar days | 14 calendar days | 3-14 days (varies) |
| Urgent | 24-72 hours | 72 hours | 24-72 hours |
| Concurrent | 24-48 hours | 24-48 hours | 24-48 hours |

### Common Denial Reasons

| Reason | Description |
|--------|-------------|
| Not Medically Necessary | Service does not meet medical necessity criteria |
| Experimental | Treatment is investigational |
| Not Covered | Service excluded from plan benefits |
| Step Therapy | Required prerequisite medications not tried |
| Insufficient Documentation | More clinical information needed |
| Prior Treatment | Conservative treatment not attempted first |

### Appeal Levels

| Level | Description | Timeframe |
|-------|-------------|-----------|
| First Level | Internal review by different reviewer | 30-60 days to file |
| Second Level | Another internal review, may require specialist | 30-60 days to file |
| External Review | Independent Review Organization (IRO) | Typically binding |

## Examples

### 001 - Prior Authorization Request for MRI (Typical Case)
A standard prior authorization request for lumbar spine MRI. Demonstrates:
- Request form with clinical justification
- ICD-10 and CPT codes
- Provider and member information
- Urgency classification
- Supporting clinical documentation

### 002 - Prior Authorization Denial with Appeal Rights (Edge Case)
A denial determination for a specialty medication. Demonstrates:
- Denial reason and clinical rationale
- Step therapy requirements not met
- Appeal rights information
- Peer-to-peer availability
- Alternative treatment recommendations

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. NPI numbers must be exactly 10 digits
3. CPT codes should be 5 digits
4. ICD-10 codes follow standard format (letter + numbers, with decimal)
5. Authorization numbers should be unique identifiers
6. Turnaround times must comply with regulatory requirements

## Regulatory Compliance

- **ERISA Plans**: Subject to federal regulations for self-funded employer plans
- **State Regulations**: Non-ERISA plans subject to state-specific PA requirements
- **CMS Requirements**: Medicare Advantage and Medicaid managed care follow CMS guidelines
- **ACA Requirements**: External review rights for non-grandfathered plans
