# Offer Letter Generator Examples

This directory contains example inputs and outputs for the Offer Letter Generator agent template.

## Schema Fields

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `candidate_name` | string | Full legal name of the candidate |
| `position` | string | Job title being offered |
| `start_date` | string (date) | Proposed start date (ISO 8601) |
| `base_salary` | string | Annual/hourly compensation with currency |
| `document_type` | string | Type of offer document |

### Compensation Fields

| Field | Type | Description |
|-------|------|-------------|
| `base_salary` | string | Base compensation (e.g., "$150,000 USD") |
| `salary_currency` | string | Currency code (USD, EUR, GBP) |
| `salary_amount` | number | Numeric salary value |
| `signing_bonus` | string | One-time signing bonus |
| `annual_bonus` | string | Target bonus percentage |
| `equity` | object | Stock options/RSU details |
| `relocation` | string | Relocation assistance |

### Equity Object Structure

```json
{
  "type": "stock_options",
  "quantity": 10000,
  "vesting_schedule": "4-year with 1-year cliff",
  "strike_price": "$1.50"
}
```

### Benefits Object Structure

```json
{
  "health_insurance": "Company pays 90%",
  "dental_insurance": "Included",
  "vision_insurance": "Included",
  "retirement_plan": "401k with 4% match",
  "pto_days": 20,
  "other_benefits": ["Life insurance", "Commuter benefits"]
}
```

### Other Fields

| Field | Type | Description |
|-------|------|-------------|
| `company` | string | Hiring organization name |
| `department` | string | Business unit or team |
| `manager` | string | Reporting manager name/title |
| `location` | string | Work location and policy |
| `employment_type` | string | full-time, part-time, contract |
| `exempt_status` | string | FLSA exempt/non-exempt |
| `offer_expiry` | string (date) | Acceptance deadline |
| `contingencies` | array | Employment conditions |

## Examples

### 001 - Standard Tech Offer Letter
A typical software engineering offer with base salary, equity, and standard tech benefits.

### 002 - Executive Compensation Package
An executive-level offer with complex compensation including sign-on bonus, performance targets, and deferred compensation.

## Formatting Rules

- **Dates**: ISO 8601 format (YYYY-MM-DD)
- **Salary**: Include currency symbol and period (e.g., "$150,000/year", "GBP 85,000 per annum")
- **Percentages**: Format as "15%" or "15 percent"
- **Equity**: Specify type (options vs RSU), quantity, and vesting
