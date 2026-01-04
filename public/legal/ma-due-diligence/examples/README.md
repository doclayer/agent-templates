# M&A Due Diligence Examples

This directory contains examples for the M&A Due Diligence agent template. The agent analyzes legal documents for mergers and acquisitions due diligence, focusing on change of control provisions, consent requirements, deal blockers, and risk assessment.

## Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document_type` | string | Yes | Type of document being analyzed |
| `parties` | array | No | Parties to the agreement |
| `effective_date` | string | No | Date the agreement became effective |
| `deal_value` | string | No | Value associated with the agreement |
| `change_of_control` | object | No | Change of control provision details |
| `change_of_control.present` | boolean | No | Whether a CoC provision exists |
| `change_of_control.clause_text` | string | No | Verbatim text of the CoC clause |
| `change_of_control.triggers` | array | No | Events that trigger the CoC provision |
| `change_of_control.consequence` | string | No | What happens when CoC is triggered |
| `change_of_control.mitigation` | string | No | Available mitigation or waiver options |
| `change_of_control.risk_level` | string | No | Risk level (low/medium/high/critical) |
| `change_of_control.deal_blocker` | boolean | No | Whether this could block the deal |
| `consent_requirements` | array | No | Consent requirements that must be satisfied |
| `key_terms` | object | No | Key contractual terms affecting transaction |
| `representations_warranties` | array | No | Reps and warranties in the agreement |
| `conditions_precedent` | array | No | Conditions before closing |
| `mac_clause` | object | No | Material Adverse Change clause details |
| `non_compete_provisions` | array | No | Non-competition provisions |
| `risk_flags` | array | Yes | Identified risk flags for the transaction |
| `deal_blockers` | array | No | Issues that could block the transaction |
| `overall_risk_level` | string | Yes | Overall risk assessment |
| `recommendations` | array | No | Recommended actions |

## Risk Levels

| Level | Description |
|-------|-------------|
| `low` | Minor issue, unlikely to affect deal |
| `medium` | Notable issue requiring attention during negotiation |
| `high` | Significant issue that may affect deal terms or value |
| `critical` | Potential deal blocker requiring immediate resolution |

## Document Types

| Type | Description |
|------|-------------|
| `commercial_agreement` | General commercial contracts |
| `master_supply_agreement` | Long-term supply relationships |
| `services_agreement` | Professional or managed services |
| `credit_agreement` | Loan and credit facilities |
| `license_agreement` | IP or technology licenses |
| `lease_agreement` | Real property or equipment leases |
| `employment_agreement` | Executive employment contracts |
| `joint_venture_agreement` | JV or partnership agreements |
| `acquisition_agreement` | M&A transaction documents |

## Change of Control Triggers

Common CoC triggers to identify:
- Merger or consolidation
- Asset sale (all or substantially all)
- Stock acquisition (typically 50%+, but varies)
- Change in board composition
- Change in management control
- IPO or going private transaction
- Liquidation or dissolution

## Example Coverage

| Example | Description |
|---------|-------------|
| 001 | Master Supply Agreement with critical CoC consent requirement and competitor restriction |
| 002 | Credit Agreement with automatic acceleration on CoC (edge case - debt instrument) |

## Key Analysis Areas

### Change of Control Provisions
- Threshold percentage for triggering CoC
- Consent standard (sole discretion vs. reasonable consent)
- Termination rights and consequences
- Cure or waiver mechanisms

### Consent Requirements
- Assignment consent
- Change of control consent
- Third-party consents (landlords, licensors, etc.)

### Financial Impact
- Termination fees
- Prepayment premiums
- Minimum commitment acceleration
- Damages exposure

### Deal Blockers
- Provisions that could prevent closing
- Issues requiring pre-signing resolution
- Competitor restrictions

## Formatting Guidelines

- Preserve exact clause text including section references
- All dates in ISO 8601 format (YYYY-MM-DD)
- Monetary amounts include currency symbol and full notation
- Risk flags should include severity and specific description
- Recommendations should be actionable and prioritized
