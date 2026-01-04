# QBR Slide Generator Examples

This directory contains example inputs and outputs for the QBR Slide Generator agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `customer` | string | Customer or account name |
| `period` | string | QBR period (e.g., "Q4 2024") |
| `csm` | string | Customer Success Manager name |
| `active_users` | string | Number of active users with trend |
| `usage_growth` | string | Growth percentage quarter-over-quarter |
| `feature_adoption` | string | Number of features adopted out of total |
| `support_tickets` | string | Number of support tickets in period |
| `resolution_time` | string | Average time to resolve tickets |
| `csat_score` | string | Customer satisfaction score |
| `roi_achieved` | string | Return on investment percentage |
| `renewal_date` | string | Next contract renewal date |
| `current_arr` | string | Current annual recurring revenue |
| `expansion_opportunity` | string | Potential upsell or expansion value |
| `health_status` | string | Account health (Healthy, At Risk, etc.) |
| `dau` | string | Daily active users with target |
| `top_feature` | string | Most adopted feature with adoption rate |
| `pain_points` | string | Customer concerns or issues raised |
| `success_metrics` | string | Quantified business outcomes achieved |
| `next_quarter_goals` | string | Objectives for upcoming quarter |
| `document_type` | string | "qbr_summary" |

## Example Directories

### 001 - Full QBR Data (Healthy Account)
Comprehensive QBR data for a healthy enterprise customer with strong usage growth, high satisfaction, and expansion opportunity.

### 002 - QBR Prep Notes (Growth Account)
Simpler QBR preparation notes for an account with room for growth, including pain points and success stories.

## Usage

Each example directory contains:
- `input.txt` - QBR data, usage reports, or preparation notes
- `output.json` - Structured QBR summary ready for slide generation
