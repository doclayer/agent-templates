# Churn Risk Alert - Field Descriptions

This document describes the output fields for the Churn Risk Alert extraction agent.

## Core Identification Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `account_name` | string | Yes | Name of the customer account |
| `account_id` | string | No | Internal account identifier (e.g., ACC-12345) |
| `segment` | enum | No | Customer segment: Enterprise, Mid-Market, SMB, or Startup |
| `csm_assigned` | string | No | Name of assigned Customer Success Manager |

## Revenue Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `revenue_at_risk` | string | Yes | ARR or MRR value formatted as currency ($240,000.00) |
| `contract_renewal_date` | date | No | ISO 8601 formatted renewal date (YYYY-MM-DD) |
| `days_until_renewal` | integer | No | Days remaining until contract renewal |

## Usage Metrics

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `usage_metrics.active_users.current` | integer | No | Current period active user count |
| `usage_metrics.active_users.previous` | integer | No | Previous period active user count |
| `usage_metrics.active_users.change_percentage` | string | No | Percentage change with sign (-38.0%) |
| `usage_metrics.api_calls.current` | string | No | Current API call volume (e.g., 650K) |
| `usage_metrics.api_calls.change_percentage` | string | No | API usage change percentage |
| `usage_metrics.feature_adoption` | string | No | Features adopted ratio (e.g., 5/12 features) |
| `usage_metrics.storage_used` | string | No | Storage utilization percentage |

## Sentiment Metrics

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `nps_score` | integer | No | Net Promoter Score (-100 to +100) |
| `nps_category` | enum | No | Promoter (9-10), Passive (7-8), or Detractor (0-6) |
| `nps_feedback` | string | No | Most recent NPS survey comment |
| `csat_score` | number | No | Customer Satisfaction Score |

## Support Metrics

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `support_metrics.open_tickets` | integer | No | Currently open support tickets |
| `support_metrics.tickets_last_quarter` | integer | No | Tickets opened in past quarter |
| `support_metrics.escalations` | integer | No | Number of escalated tickets |
| `support_metrics.avg_resolution_time` | string | No | Average time to resolve tickets |

## Engagement Metrics

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `engagement_metrics.days_since_last_login` | integer | No | Days since any user logged in |
| `engagement_metrics.days_since_csm_contact` | integer | No | Days since last CSM interaction |
| `engagement_metrics.executive_sponsor_status` | enum | No | active, left_company, changed_role, or unknown |

## Billing Status

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `billing_status.status` | enum | No | current, overdue, failed_payment, or disputed |
| `billing_status.failed_payments` | integer | No | Count of failed payment attempts |
| `billing_status.days_overdue` | integer | No | Days payment is overdue |

## Risk Assessment

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `health_score` | integer | No | Composite health score (0-100) |
| `risk_level` | enum | Yes | LOW, MEDIUM, HIGH, or CRITICAL |
| `churn_indicators` | array | Yes | List of specific risk indicators identified |
| `recommended_actions` | array | No | List of recommended mitigation actions |
| `recommended_actions[].action` | string | No | Description of recommended action |
| `recommended_actions[].priority` | enum | No | immediate, high, medium, or low |
| `recommended_actions[].owner` | string | No | Suggested owner role |

## Metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document_type` | string | Yes | Always "churn_risk_alert" |
| `alert_generated_at` | datetime | No | ISO 8601 timestamp of alert generation |

## Risk Level Guidelines

- **CRITICAL**: Imminent churn risk requiring executive intervention
  - Usage drop >50%
  - NPS < -20 (strong Detractor)
  - Executive sponsor left AND renewal within 60 days
  - Multiple failed payments

- **HIGH**: Significant risk requiring immediate CSM action
  - Usage drop >30%
  - NPS < 0 (Detractor)
  - Executive sponsor departed
  - No engagement in 30+ days

- **MEDIUM**: Elevated risk requiring proactive outreach
  - Usage drop 15-30%
  - NPS 0-6 (weak Detractor/low Passive)
  - Multiple support escalations
  - Failed payment (single)

- **LOW**: Minor concerns to monitor
  - Usage drop <15%
  - NPS 7-8 (Passive)
  - Isolated support issues
  - Billing current

## Common Churn Indicators

1. **Usage Decline**: Active users or API calls dropping significantly
2. **Negative Sentiment**: NPS in Detractor range, negative feedback
3. **Champion Loss**: Executive sponsor left company or changed roles
4. **Support Issues**: High ticket volume, escalations, slow resolution
5. **Engagement Gap**: No login or CSM contact for extended period
6. **Payment Problems**: Failed payments, disputes, overdue invoices
7. **Low Adoption**: Using fraction of available features
8. **Competitor Mentions**: References to evaluating alternatives
