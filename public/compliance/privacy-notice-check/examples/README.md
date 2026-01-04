# Privacy Notice Checker - Field Descriptions

This document describes the fields extracted by the Privacy Notice Checker agent from privacy policy and privacy notice documents.

## Core Company Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `company` | string | No | Name of the company or organization |
| `data_controller` | string | No | Full data controller information including name and address |
| `dpo_contact` | string | No | Data Protection Officer or privacy team contact (email/phone) |

## Data Processing Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `personal_data` | array | No | Categories of personal data collected |
| `processing_purposes` | array | No | Purposes for which data is processed |
| `legal_basis` | array | No | Legal grounds for processing (e.g., consent, legitimate interest) |
| `retention_period` | string | No | How long personal data is retained |

## Data Subject Rights

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `data_subject_rights` | array | No | Rights available to data subjects under GDPR/CCPA |

### Common Data Subject Rights

- **Right to access**: Request a copy of personal data
- **Right to rectification**: Correct inaccurate data
- **Right to erasure**: Delete personal data (right to be forgotten)
- **Right to data portability**: Receive data in machine-readable format
- **Right to restrict processing**: Limit how data is used
- **Right to object**: Object to certain processing activities
- **Right to withdraw consent**: Revoke previously given consent
- **Right to lodge complaint**: File complaint with supervisory authority

## Compliance Assessment Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document_type` | string | Yes | Type of document: `privacy_notice` or `privacy_compliance_check` |
| `missing_elements` | array | No | Required disclosures that are absent from the notice |
| `present_elements` | array | No | Required disclosures that are present |
| `compliance_score` | string | No | Percentage score indicating compliance level |
| `required_actions` | array | No | Remediation steps to achieve compliance |

## Compliance Score Interpretation

- **90-100%**: Excellent - Privacy notice meets all major GDPR/CCPA requirements
- **70-89%**: Good - Minor gaps that should be addressed
- **50-69%**: Fair - Several important elements missing
- **Below 50%**: Poor - Significant compliance gaps requiring immediate attention

## Required Elements for GDPR Compliance

Under GDPR Article 13/14, privacy notices must include:

1. Identity and contact details of the data controller
2. Contact details of the Data Protection Officer (if applicable)
3. Purposes and legal basis for processing
4. Categories of personal data collected
5. Recipients or categories of recipients
6. International transfer details and safeguards
7. Retention periods or criteria
8. Data subject rights
9. Right to withdraw consent
10. Right to lodge complaint with supervisory authority
11. Source of data (if not collected directly)
12. Automated decision-making and profiling information

## Example Scenarios

### Example 001: Compliant Privacy Notice
A comprehensive privacy notice from TechVentures Inc. that includes all required GDPR disclosures including data controller information, DPO contact, complete data subject rights, retention periods, and international transfer mechanisms.

### Example 002: Non-Compliant Privacy Policy
A minimal mobile app privacy policy from QuickServe that is missing critical GDPR elements such as data controller details, legal basis for processing, data subject rights, and retention periods. This example demonstrates the compliance gaps the checker identifies.
