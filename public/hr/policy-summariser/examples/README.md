# HR Policy Summariser Examples

This directory contains example inputs and outputs for the HR Policy Summariser agent template.

## Schema Fields

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `policy_name` | string | Official name of the HR policy |
| `document_type` | string | Type of policy document |

### Core Policy Information

| Field | Type | Description |
|-------|------|-------------|
| `section` | string | Section/chapter number in handbook |
| `policy_number` | string | Reference number if available |
| `effective_date` | string (date) | When policy took effect |
| `last_updated` | string (date) | Most recent revision date |
| `version` | string | Policy version number |
| `purpose` | string | Why this policy exists |
| `scope` | string | Who/what the policy covers |
| `eligibility` | string | Who can use this policy |

### Policy Details

| Field | Type | Description |
|-------|------|-------------|
| `key_provisions` | array[string] | Main rules and requirements |
| `procedures` | array[object] | Steps to follow |
| `approval_process` | string | How to request approval |
| `time_limits` | object | Deadlines and time periods |
| `benefits_details` | object | Amounts and allocations |
| `exceptions` | array[string] | Special circumstances |

### Procedures Object Structure

```json
{
  "step": 1,
  "action": "Submit request via HR portal",
  "responsible_party": "Employee"
}
```

### Time Limits Object Structure

```json
{
  "notice_required": "30 days advance",
  "processing_time": "5 business days",
  "duration_limits": "Maximum 12 weeks"
}
```

### Benefits Details Object Structure

```json
{
  "paid_leave_days": 20,
  "coverage_percentage": "85%",
  "monetary_allowance": "$500/year"
}
```

### Compliance and References

| Field | Type | Description |
|-------|------|-------------|
| `compliance_requirements` | array[string] | FMLA, ADA, HIPAA, etc. |
| `related_policies` | array[string] | Cross-references |
| `contact_info` | object | Department/email/phone |
| `geographic_scope` | string | Where policy applies |

## Examples

### 001 - Remote Work Policy
A standard remote/hybrid work policy with eligibility requirements, equipment provisions, and security guidelines.

### 002 - Anti-Harassment Policy
A compliance-focused policy covering prohibited behaviors, reporting procedures, and investigation processes.

## Formatting Rules

- **Dates**: ISO 8601 format (YYYY-MM-DD)
- **Time periods**: Use consistent units (days, weeks, months)
- **Monetary amounts**: Include currency symbol
- **Percentages**: Use % symbol
- **Keep summaries concise**: Target ~500 words or less
