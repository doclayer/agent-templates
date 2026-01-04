# Explanation of Benefits (EOB) Extraction - Examples

This directory contains example inputs and expected outputs for the EOB Extractor agent.

## Schema Overview

The extraction schema captures comprehensive EOB data for claims reconciliation and patient billing purposes.

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `document_type` | string | Always "eob" |
| `statement_date` | date | Date EOB was generated (YYYY-MM-DD) |

### Insurance Information

| Field | Description |
|-------|-------------|
| `payer_name` | Health insurance company name |
| `payer_address` | Payer mailing address |
| `payer_phone` | Customer service phone number |
| `payer_website` | Member portal URL |
| `plan_name` | Name of the insurance plan |

### Member Information

| Field | Description |
|-------|-------------|
| `member_name` | Primary subscriber name |
| `member_id` | Member ID from insurance card |
| `group_number` | Employer or group number |
| `patient_name` | Patient name (if different from member) |
| `patient_relationship` | Self, Spouse, Dependent, or Other |

### Claim Information

| Field | Description |
|-------|-------------|
| `claim_number` | Unique claim reference |
| `date_received` | When payer received the claim |
| `date_processed` | When claim was adjudicated |
| `status` | Paid, Denied, Pending, Adjusted, or Partially Paid |

### Claim Line Fields

Each service line includes:

| Field | Description |
|-------|-------------|
| `procedure_code` | CPT or HCPCS code |
| `billed_amount` | What provider charged |
| `allowed_amount` | Plan's contracted rate |
| `plan_discount` | Network savings (billed - allowed) |
| `deductible_applied` | Amount applied to deductible |
| `copay` | Fixed copay amount |
| `coinsurance` | Percentage-based cost share |
| `not_covered` | Non-covered amount |
| `plan_paid` | What insurance paid |
| `patient_responsibility` | What patient owes |

### Common Adjustment/Denial Codes

| Code | Description |
|------|-------------|
| 1 | Deductible Amount |
| 2 | Coinsurance Amount |
| 3 | Co-payment Amount |
| 4 | Procedure not covered by plan |
| 5 | Prior authorization required |
| 18 | Duplicate claim/service |
| 22 | Coordination of Benefits |
| 29 | Time limit for filing expired |
| 45 | Charges exceed fee schedule |
| 50 | Non-covered service |
| 97 | Benefit included in another service payment |

## Examples

### 001 - Preventive Care Visit (Typical Case - Fully Covered)

A standard preventive care visit with lab work for an in-network primary care physician. Demonstrates:
- Preventive services covered at 100%
- No deductible for preventive care
- Multiple claim lines (office visit + lab work)
- Network discount savings calculation
- Year-to-date benefit tracking
- Full payment with zero patient responsibility

**Key Points:**
- All services covered at 100% as preventive
- $193 in network savings shown
- Deductible not applied (preventive exempt)
- Plan paid $347 directly to provider

### 002 - Urgent Care Visit with Partial Denial (Edge Case)

An urgent care visit for a dependent child with a partially denied claim. Demonstrates:
- Multiple cost-sharing types (deductible + copay + coinsurance)
- Partial claim denial with reason codes
- Service bundling rules (after-hours fee denied)
- Dependent patient on family plan
- Deductible met during this claim
- Appeal rights for denied services
- Complex adjustment reason explanations

**Key Points:**
- $75 urgent care copay applied
- $52.50 applied to remaining deductible (now met)
- 20% coinsurance on lab services
- Line 4 denied - after-hours surcharge bundled with facility fee
- Total patient responsibility: $200

## Understanding EOB Calculations

### How Patient Responsibility is Calculated

```
Billed Amount
- Plan Discount (if in-network)
= Allowed Amount

Allowed Amount
- Deductible Applied
- Plan Paid
= Patient Cost Share (copay + coinsurance)

Patient Responsibility = Deductible + Copay + Coinsurance + Not Covered
```

### Network Status Impact

| Status | Discount | Cost Share |
|--------|----------|------------|
| In-Network | Contracted rate applies | Lower copay/coinsurance |
| Out-of-Network | Full billed amount | Higher out-of-pocket |
| Non-Participating | No discount | May require upfront payment |

## Validation Rules

1. All dates must be in ISO 8601 format (YYYY-MM-DD)
2. Amounts should balance: Billed = Allowed + Discount (for in-network)
3. Patient responsibility = Deductible + Copay + Coinsurance + Not Covered
4. Plan paid = Allowed - Patient responsibility (for covered services)
5. Claim dates should be logical (service date < received date < processed date < statement date)
6. Member ID should be consistent throughout document

## EOB vs ERA

| EOB | ERA (835) |
|-----|-----------|
| Sent to member/patient | Sent to provider |
| Paper or portal | Electronic (EDI) |
| Summarizes decision | Used for payment posting |
| Educational format | Technical format |

## Appeal Information

EOBs include appeal rights when claims are denied or adjusted:
- Internal appeal deadline (typically 180 days)
- External review option (state insurance department)
- Required documentation for appeals
- Contact information for appeals department
