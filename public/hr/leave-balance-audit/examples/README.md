# Leave Balance Audit Examples

This directory contains example inputs and outputs for the Leave Balance Audit agent template.

## Overview

The Leave Balance Audit agent extracts and analyzes employee leave balance data from HR reports to identify discrepancies, policy violations, and employees requiring attention. It flags issues such as negative balances, exceeded caps, and carryover risks.

## Examples

### 001 - Employee Exceeding Leave Cap

**Scenario:** An employee with a high leave balance that exceeds the company's 30-day maximum accrual limit, combined with carryover at risk of expiration.

**Input:** Quarterly leave balance report for Jennifer Martinez showing:
- 37 days annual leave (exceeds 30-day cap)
- 19 days carryover expiring in Q1 2026
- No leave taken in 6+ months

**Key Audit Flags:**
- `exceeds_cap`: true (7 days over limit)
- `carryover_risk`: true (expiration approaching)
- `no_leave_taken`: true (last leave was May 2025)

**Status:** FLAGGED - Action required to schedule mandatory leave usage.

### 002 - Negative Balance with Pending Leave

**Scenario:** An employee with a negative PTO balance due to an unapproved leave advance, with additional pending leave requests.

**Input:** Leave audit summary for Robert Thompson showing:
- -4.5 days annual leave (negative balance)
- Emergency family leave taken without formal approval
- 3 additional days of pending approved leave

**Key Audit Flags:**
- `is_negative`: true (PTO balance is -4.5 days)
- `high_pending`: true (pending leave while balance is negative)

**Status:** ACTION_REQUIRED - HR paperwork and manager approval needed.

## Schema Fields

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `employee_name` | string | Full name of the employee |
| `employee_id` | string | Unique employee identifier |
| `department` | string | Business unit or team |
| `document_type` | string | Type of leave document |

### Leave Balance Fields

| Field | Type | Description |
|-------|------|-------------|
| `leave_balances` | object | Balances by leave type |
| `total_balance` | number | Combined balance |
| `balance_unit` | string | days or hours |
| `accrual_details` | object | Accrual rate and YTD totals |
| `carryover` | object | Carryover amount and expiration |
| `pending_leave` | object | Approved future leave |

### Leave Balances Object Structure

```json
{
  "annual_leave": 15.5,
  "sick_leave": 8,
  "personal_leave": 2,
  "floating_holiday": 1,
  "comp_time": 16
}
```

### Accrual Details Object Structure

```json
{
  "rate_per_period": 1.25,
  "period_type": "bi-weekly",
  "accrued_ytd": 20,
  "used_ytd": 12
}
```

### Audit Flag Fields

| Field | Type | Description |
|-------|------|-------------|
| `is_negative` | boolean | Balance below zero |
| `exceeds_cap` | boolean | Over 30-day limit |
| `no_leave_taken` | boolean | No leave in 6+ months |
| `high_pending` | boolean | Large pending requests |
| `carryover_risk` | boolean | May lose carryover |
| `discrepancy` | boolean | Record mismatch |

### Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | OK, FLAGGED, ACTION_REQUIRED, UNDER_REVIEW |
| `flag_reason` | string | Reason for flag |
| `action_required` | string | Required follow-up |
| `amount_over_limit` | number | Days over cap |

## Document Types Supported

- `leave_balance_report` - Standard leave balance reports
- `leave_audit_summary` - HR audit summaries
- `accrual_statement` - PTO accrual statements
- `liability_report` - Leave liability reports

## Audit Thresholds

- **Negative balance**: Any balance below 0
- **Exceeds cap**: Balance > 30 days (240 hours)
- **No leave taken**: Last leave > 6 months ago
- **High pending**: > 10 days approved future leave
- **Carryover risk**: Carryover expires within 30 days

## Formatting Rules

- **Dates**: ISO 8601 format (YYYY-MM-DD)
- **Balances**: Numeric values with unit specified
- **Flags**: Boolean true/false
- **Currency**: Include symbol for liability amounts
