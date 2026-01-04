# Deal Desk Summary - Field Descriptions

This document describes the output fields for the Deal Desk Summary extraction agent.

## Core Identification Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `customer_name` | string | Yes | Legal name of the customer organization |
| `account_id` | string | No | Internal CRM account identifier (e.g., ACC-12345) |
| `opportunity_id` | string | No | Sales opportunity ID from CRM system |
| `sales_rep` | string | No | Name of the assigned sales representative |

## Deal Value Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `deal_value` | string | Yes | Total contract value with currency formatting ($1,234,567.89) |
| `deal_type` | enum | No | One of: new_business, renewal, expansion, amendment |
| `contract_term` | string | No | Duration of the contract (e.g., "36 months", "3 years") |
| `contract_start_date` | date | No | ISO 8601 formatted start date (YYYY-MM-DD) |
| `contract_end_date` | date | No | ISO 8601 formatted end date (YYYY-MM-DD) |

## Non-Standard Terms

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `non_standard_terms` | array | Yes | Array of term objects with modifications |
| `non_standard_terms[].term_name` | string | Yes | Name of the modified term (e.g., "Payment Terms") |
| `non_standard_terms[].requested_value` | string | Yes | What the customer is requesting |
| `non_standard_terms[].standard_value` | string | Yes | What the standard contract specifies |
| `non_standard_terms[].approval_status` | enum | Yes | approved, pending, rejected, or requires_review |
| `non_standard_terms[].approver` | string | No | Who approved or must approve |
| `non_standard_terms[].justification` | string | No | Business reason for the exception |

## Discount Information

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `discount_percentage` | string | No | Discount as percentage with % symbol (25.0%) |
| `discount_justification` | string | No | Reason for discount (competitive, strategic, etc.) |

## Addendums and Approvals

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `custom_addendums` | array | No | List of custom contract addendums (DPA, BAA, Security Exhibit) |
| `pending_approvals` | array | No | List of approvals still required |
| `pending_approvals[].approver_role` | string | No | Role required to approve (VP Sales, Legal, Finance) |
| `pending_approvals[].reason` | string | No | Why this approval is needed |

## Risk Assessment

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `risk_level` | enum | Yes | Overall risk: LOW, MEDIUM, HIGH, or CRITICAL |
| `risk_factors` | array | No | Specific risk factors identified in the deal |
| `deal_desk_status` | enum | No | Current status: approved, pending, rejected, needs_revision |

## Metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document_type` | string | Yes | Always "deal_desk_summary" |
| `extracted_at` | datetime | No | ISO 8601 timestamp of extraction |

## Risk Level Guidelines

- **LOW**: Minor deviations within standard approval thresholds
- **MEDIUM**: Requires manager-level approval, moderate financial impact
- **HIGH**: Requires VP/Director approval, significant liability or financial exposure
- **CRITICAL**: Requires C-level or Legal approval, major contractual risk

## Common Non-Standard Terms

1. **Payment Terms**: Net 60/90 vs standard Net 30
2. **SLA Uptime**: 99.99% vs standard 99.9%
3. **Liability Cap**: 2x+ annual fees vs standard 1x
4. **Discount**: Above standard threshold (typically >20%)
5. **Data Residency**: Regional restrictions vs global
6. **Termination**: Shortened notice period
7. **Auto-Renewal**: Opt-out vs opt-in renewal
8. **Indemnification**: Expanded coverage
