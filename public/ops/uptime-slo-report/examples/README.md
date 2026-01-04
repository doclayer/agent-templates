# Uptime SLO Report Examples

This directory contains example inputs and outputs for the Uptime SLO Report agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `service` | string | Name of the service being measured |
| `slo_target` | string | Target uptime percentage (e.g., "99.95%") |
| `actual_uptime` | string | Measured uptime percentage |
| `slo_status` | string | Whether SLO was "MET" or "MISSED" |
| `total_downtime` | string | Total minutes of downtime |
| `incident_count` | string | Number of incidents during period |
| `error_budget_total` | string | Allowed downtime for the period |
| `error_budget_used` | string | Downtime consumed from budget |
| `error_budget_remaining` | string | Remaining error budget with percentage |
| `quarterly_average` | string | Average uptime across quarter |
| `quarterly_status` | string | Quarterly SLO compliance status |
| `months_met` | string | Number of months meeting SLO |
| `months_breached` | string | Number of months breaching SLO |
| `breach_month` | string | Month when breach occurred |
| `breach_downtime` | string | Downtime during breach period |
| `breach_cause` | string | Root cause of the breach |
| `recommendations` | string | Suggested improvements |
| `document_type` | string | "slo_report" or "slo_quarterly_report" |

## Example Directories

### 001 - Monthly SLO Report (Met)
Monthly uptime report for an API service that met its SLO target with error budget tracking.

### 002 - Quarterly SLO Report (Missed)
Quarterly report showing a service that missed its SLO due to a November breach, with root cause analysis and recommendations.

## Usage

Each example directory contains:
- `input.txt` - Uptime report or SLO compliance data
- `output.json` - Structured SLO compliance analysis with metrics and status
