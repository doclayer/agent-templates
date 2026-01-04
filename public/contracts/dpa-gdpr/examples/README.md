# DPA GDPR Flags Examples

This directory contains example inputs and outputs for the DPA GDPR Flags agent template.

## Overview

The DPA GDPR Flags agent checks if Data Processing Agreements meet GDPR requirements, including sub-processing provisions, breach notification timelines, and Standard Contractual Clauses (SCCs).

## Examples

### Example 001: Standard Data Processing Agreement

**Input:** A formal Data Processing Agreement between a Spanish retail company (Controller) and a US-based data analytics provider (Processor).

**Key Characteristics:**
- Full Article 28 compliant DPA structure
- Controller-to-Processor relationship (Module Two SCCs)
- Cross-border transfer to United States
- Comprehensive sub-processor management
- 24-hour breach notification requirement

**GDPR Requirements Assessed:**
- Sub-processor authorization: General authorization with 30-day notice for new sub-processors
- Breach notification: 24 hours (exceeds GDPR requirement of "without undue delay")
- SCCs: EU Standard Contractual Clauses (Module Two) incorporated
- Data retention: Duration of agreement plus 90 days, with 30-day deletion upon termination
- Data subject rights: Full support for Articles 15-21 rights

**Notable Features:**
- DPOs appointed for both parties
- ISO 27001, ISO 27701, and SOC 2 certifications
- Encryption in transit (TLS 1.2+) and at rest (AES-256)
- Annual security assessments and penetration testing
- Transfer Impact Assessment with supplementary measures

### Example 002: GDPR Compliance Assessment Report

**Input:** An annual GDPR compliance assessment report for a Swedish healthcare technology company, evaluating their overall data protection posture.

**Key Characteristics:**
- Healthcare sector with sensitive (Article 9) data
- Comprehensive organizational compliance review
- Multiple cross-border transfers (US, India, Philippines)
- AI processing requiring DPIA
- Explicit consent mechanisms for health data

**Compliance Elements Assessed:**
- DPO: Appointed with IAPP certifications, reports to Board
- DPIA: Completed for 4 high-risk processing activities
- Right to be forgotten: Automated processing with 8-day average response
- Data portability: Self-service export in JSON, CSV, XML, HL7 FHIR formats
- Consent: Granular explicit opt-in with clear withdrawal mechanism
- Security: ISO 27001, ISO 27701, SOC 2 certified
- Breach history: 1 incident handled within notification timelines
- Cross-border: Data Privacy Framework + SCCs with TIAs

**Overall Rating:** High compliance

## Output Schema

The extraction captures:

- **document_type**: "dpa_gdpr" or "gdpr_compliance_check"
- **parties**: Controller/Processor or Organization/Assessor
- **personal_data**: Categories of personal data processed
- **processing_purposes**: Purposes for processing
- **sub_processors**: List of authorized sub-processors
- **sub_processor_consent**: Sub-processor authorization mechanism
- **breach_notification**: Notification timeline and requirements
- **sccs_included**: Whether Standard Contractual Clauses are incorporated
- **data_retention**: Retention and deletion policies
- **article_28_compliance**: Whether Article 28 requirements are met
- **dpo_appointed**: Whether a Data Protection Officer is appointed
- **pia_completed**: Whether Privacy Impact Assessments are completed
- **right_to_be_forgotten**: Implementation status
- **data_portability**: Implementation status
- **cross_border_transfers**: Transfer mechanisms in place
- **consent_mechanism**: Consent collection and management approach

## Key GDPR Requirements Checked

| Requirement | Article | What to Look For |
|-------------|---------|------------------|
| DPO Appointment | Art. 37-39 | Named DPO, independence, reporting |
| Processing Records | Art. 30 | Documented processing activities |
| DPIA | Art. 35 | Impact assessments for high-risk processing |
| Data Subject Rights | Art. 15-22 | Access, rectification, erasure, portability |
| Breach Notification | Art. 33-34 | 72-hour notification to authority |
| Sub-processor Controls | Art. 28 | Prior authorization, flow-down obligations |
| International Transfers | Art. 44-49 | SCCs, adequacy decisions, safeguards |
| Security Measures | Art. 32 | Technical and organizational measures |
