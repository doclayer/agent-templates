# ISO 27001 Gap Report - Field Descriptions

This document describes the fields extracted by the ISO 27001 Gap Report agent from compliance assessment documents.

## Organization and Assessment Metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `organization` | string | Yes | Legal name of the assessed organization |
| `assessment_date` | date | Yes | Date of assessment (ISO 8601: YYYY-MM-DD) |
| `iso_standard_version` | enum | Yes | Standard version: `ISO 27001:2013` or `ISO 27001:2022` |
| `assessor_name` | string | No | Name of the auditor or assessor |
| `assessor_organization` | string | No | Organization of the assessor (for external audits) |
| `scope` | string | No | Description of ISMS scope covered by assessment |

## Control Counts

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `controls_total` | integer | No | Total number of applicable Annex A controls |
| `controls_implemented` | integer | No | Number of fully implemented controls |
| `controls_partially_implemented` | integer | No | Number of partially implemented controls |
| `controls_not_implemented` | integer | No | Number of controls not implemented |
| `controls_not_applicable` | integer | No | Number of controls marked N/A with justification |

## Compliance Scoring

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `compliance_score` | number | Yes | Overall compliance as decimal (0.00-1.00) |
| `risk_level` | enum | Yes | Overall risk: `LOW`, `MEDIUM`, `HIGH`, or `CRITICAL` |
| `certification_readiness` | enum | No | Certification readiness status |

### Category Scores

| Field | Type | Description |
|-------|------|-------------|
| `category_scores.organizational` | number | Score for A.5 Organizational controls (0.00-1.00) |
| `category_scores.people` | number | Score for A.6 People controls (0.00-1.00) |
| `category_scores.physical` | number | Score for A.7 Physical controls (0.00-1.00) |
| `category_scores.technological` | number | Score for A.8 Technological controls (0.00-1.00) |

## Missing Controls

Each missing control contains:

| Field | Type | Description |
|-------|------|-------------|
| `control_id` | string | Annex A control ID (e.g., "A.5.1", "A.8.24") |
| `control_name` | string | Name of the control |
| `category` | enum | `Organizational`, `People`, `Physical`, or `Technological` |
| `priority` | enum | Implementation priority: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `evidence_required` | array | List of evidence needed for implementation |
| `remediation_effort` | enum | Estimated effort: `LOW`, `MEDIUM`, `HIGH` |

## Implemented Controls

Each implemented control contains:

| Field | Type | Description |
|-------|------|-------------|
| `control_id` | string | Annex A control ID |
| `control_name` | string | Name of the control |
| `status` | enum | `IMPLEMENTED` or `PARTIALLY_IMPLEMENTED` |
| `implementation_percentage` | number | Completion percentage for partial implementations |
| `evidence_available` | array | Documentation proving implementation |
| `last_reviewed` | date | Date of last review |

## Critical Gaps

High-priority gaps requiring immediate attention:

| Field | Type | Description |
|-------|------|-------------|
| `control_id` | string | Annex A control ID |
| `control_name` | string | Name of the missing control |
| `risk_impact` | string | Description of risk if not addressed |
| `recommended_timeline` | string | Suggested implementation timeframe |

## Remediation Planning

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `remediation_timeline` | string | No | Overall timeline to achieve compliance |
| `next_review_date` | date | No | Scheduled follow-up assessment date |
| `recommendations` | array | No | List of improvement recommendations |

## ISO 27001:2022 Annex A Reference

### A.5 - Organizational Controls (37 controls)
Information security policies, organizational roles, threat intelligence, information security in project management, inventory of information and associated assets, acceptable use of information, classification of information, labeling of information, information transfer, access control, identity management, authentication information, access rights, information security in supplier relationships, addressing security within agreements, managing information security in the ICT supply chain, monitoring and review of supplier services, change management, information security for cloud services, ICT readiness for business continuity, legal requirements, intellectual property rights, protection of records, privacy and PII protection, independent review, compliance with policies and standards, documented operating procedures.

### A.6 - People Controls (8 controls)
Screening, terms of employment, information security awareness and training, disciplinary process, responsibilities after termination, confidentiality agreements, remote working, security event reporting.

### A.7 - Physical Controls (14 controls)
Physical security perimeters, physical entry, securing offices and facilities, physical security monitoring, protecting against physical threats, working in secure areas, clear desk and screen, equipment siting and protection, security of assets off-premises, storage media, supporting utilities, cabling security, equipment maintenance, secure disposal or re-use.

### A.8 - Technological Controls (34 controls)
User endpoint devices, privileged access rights, information access restriction, access to source code, secure authentication, capacity management, protection against malware, management of technical vulnerabilities, configuration management, information deletion, data masking, data leakage prevention, information backup, redundancy of information processing facilities, logging, monitoring activities, clock synchronization, use of privileged utility programs, installation of software, networks security, security of network services, segregation of networks, web filtering, use of cryptography, secure development life cycle, application security requirements, secure system architecture, secure coding, security testing, separation of environments, change management, test information, protection of information systems during audit testing.

## Certification Readiness Levels

- **READY**: All controls implemented, minor observations only
- **MINOR_GAPS**: Few controls missing, addressable within 1-2 months
- **SIGNIFICANT_GAPS**: Multiple controls missing, 3-6 months remediation needed
- **NOT_READY**: Critical gaps present, 6+ months of work required
