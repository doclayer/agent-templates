# GDPR Clauses Extractor Examples

This directory contains examples for the GDPR Clauses Extractor agent template. The agent extracts GDPR-related clauses from contracts and rates their adequacy for compliance.

## Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `gdpr_clauses` | array | Yes | List of extracted GDPR-related clauses |
| `gdpr_clauses[].clause_type` | string | Yes | Type of GDPR clause |
| `gdpr_clauses[].clause_text` | string | Yes | Full verbatim text of the clause |
| `gdpr_clauses[].gdpr_articles` | array | No | GDPR articles referenced or addressed |
| `gdpr_clauses[].adequacy_rating` | string | Yes | Compliance adequacy rating |
| `gdpr_clauses[].missing_elements` | array | No | GDPR requirements not addressed |
| `parties` | array | No | Parties involved in the agreement |
| `data_controller` | string | No | Party acting as data controller |
| `data_processor` | string | No | Party acting as data processor |
| `effective_date` | string | No | Date the agreement becomes effective |
| `data_types` | array | No | Types of personal data covered |
| `data_subjects` | array | No | Categories of data subjects |
| `processing_purposes` | array | No | Purposes for data processing |
| `lawful_basis` | array | No | Legal bases under GDPR Article 6 |
| `international_transfers` | object | No | International data transfer provisions |
| `overall_compliance_level` | string | Yes | Overall GDPR compliance assessment |
| `recommendations` | array | No | Recommendations for improvement |

## Clause Types

| Type | Description |
|------|-------------|
| `data_processing_agreement` | Article 28 processor obligations |
| `lawful_basis` | Legal grounds for processing (Article 6) |
| `data_subject_rights` | Rights under Articles 15-22 |
| `security_measures` | Technical and organizational measures (Article 32) |
| `breach_notification` | Data breach procedures (Articles 33-34) |
| `international_transfers` | Cross-border data transfers (Chapter V) |
| `data_retention` | Storage limitation provisions |
| `sub_processing` | Sub-processor engagement rules |
| `confidentiality` | Confidentiality obligations |
| `audit_rights` | Controller audit rights |
| `dpia_assistance` | Data Protection Impact Assessment support |
| `data_deletion` | Data return/deletion provisions |
| `data_collection` | Information collection notices |
| `processing_purposes` | Purpose limitation clauses |
| `third_party_sharing` | Data sharing with third parties |

## Adequacy Ratings

- **inadequate**: Clause fails to meet basic GDPR requirements
- **partial**: Clause addresses some requirements but has significant gaps
- **adequate**: Clause meets GDPR requirements with minor omissions
- **comprehensive**: Clause fully addresses GDPR requirements with best practices

## Overall Compliance Levels

- **non_compliant**: Document lacks essential GDPR provisions
- **partially_compliant**: Some GDPR requirements met, significant gaps remain
- **compliant**: Document meets GDPR requirements
- **best_practice**: Document exceeds requirements with comprehensive provisions

## Example Coverage

| Example | Description |
|---------|-------------|
| 001 | Comprehensive Data Processing Agreement with full Article 28 compliance |
| 002 | Non-compliant Terms of Service with inadequate GDPR provisions (edge case) |

## Key GDPR Articles Reference

| Article | Topic |
|---------|-------|
| Article 5 | Principles of processing |
| Article 6 | Lawful basis for processing |
| Article 9 | Special categories of data |
| Articles 13-14 | Information to data subjects |
| Articles 15-22 | Data subject rights |
| Article 28 | Processor obligations |
| Article 32 | Security of processing |
| Articles 33-34 | Data breach notification |
| Chapter V (44-49) | International transfers |

## Formatting Guidelines

- Preserve exact clause text including section numbers
- All dates in ISO 8601 format (YYYY-MM-DD)
- GDPR article references in standard format (e.g., "Article 28(3)(a)")
- Recommendations should be actionable and specific
