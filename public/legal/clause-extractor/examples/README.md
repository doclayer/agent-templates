# Clause Extractor Examples

This directory contains examples for the Clause Extractor agent template. The agent extracts and categorizes clauses from legal documents for version comparison and analysis.

## Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `clause_type` | string | Yes | Category of the clause (confidentiality, indemnification, etc.) |
| `clause_text` | string | Yes | Full verbatim text of the clause |
| `obligations` | array | No | List of duties imposed on parties |
| `rights` | array | No | List of rights granted to parties |
| `applies_to` | string | No | Which party/parties the clause affects |
| `survival_period` | string | No | Duration clause remains effective post-termination |
| `triggers` | array | No | Events that activate the clause |
| `risk_level` | string | Yes | Risk assessment (low, medium, high, critical) |
| `indemnifying_party` | string | No | Party providing indemnification |
| `indemnified_party` | string | No | Party receiving indemnification |
| `covered_costs` | array | No | Types of costs covered by indemnification |
| `excluded_damages` | array | No | Types of damages excluded from liability |
| `liability_cap` | string | No | Maximum liability amount or formula |
| `termination_type` | string | No | Type of termination (for cause, for convenience, etc.) |
| `notice_period` | string | No | Required notice period for termination |
| `termination_rights` | string | No | Which parties have termination rights |
| `post_termination_obligations` | array | No | Obligations that survive termination |
| `general_rule` | string | No | Default rule for assignment clauses |
| `exceptions` | array | No | Exceptions to the general rule |
| `change_of_control_trigger` | boolean | No | Whether change of control triggers the clause |
| `notable_terms` | array | No | Unusual or non-standard provisions |

## Clause Types

| Type | Description |
|------|-------------|
| `confidentiality` | Information protection and non-disclosure |
| `indemnification` | Defense and hold harmless provisions |
| `limitation_of_liability` | Damage caps and exclusions |
| `termination` | Exit rights and procedures |
| `governing_law` | Choice of law provisions |
| `dispute_resolution` | Arbitration, mediation, forum selection |
| `force_majeure` | Excused performance provisions |
| `assignment` | Transfer and change of control restrictions |
| `intellectual_property` | IP ownership and licensing |
| `non_compete` | Competitive activity restrictions |
| `non_solicitation` | Employee/customer solicitation restrictions |
| `data_protection` | Privacy and data handling requirements |
| `audit_rights` | Inspection and audit provisions |
| `insurance` | Insurance requirements |
| `representations_warranties` | Factual assertions and promises |
| `covenants` | Ongoing obligations |
| `conditions_precedent` | Conditions before obligations arise |
| `material_adverse_change` | MAC clause provisions |

## Risk Level Definitions

- **low**: Standard market terms, balanced provisions
- **medium**: Some deviation from standard, manageable exposure
- **high**: Significant deviation, material financial or legal exposure
- **critical**: Potential deal-breaker, requires immediate attention

## Example Coverage

| Example | Description |
|---------|-------------|
| 001 | Standard MSA with confidentiality and indemnification clauses |
| 002 | Complex agreement with unusual limitation of liability and force majeure (edge case) |

## Formatting Guidelines

- Preserve exact clause text including formatting and numbering
- All dates in ISO 8601 format (YYYY-MM-DD)
- Duration periods normalized (e.g., "5 years" not "sixty months")
- Monetary amounts include currency symbol
