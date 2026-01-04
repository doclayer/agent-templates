# SLA (Service Level Agreement) Examples

This directory contains examples for the Service Level Agreement extractor template. The agent extracts service level commitments, metrics, targets, measurement methods, credits, and escalation procedures.

## Expected Output Fields

### Required Fields
- `document_type`: Always "sla"
- `availability_sla`: Uptime targets and calculation methods
- `service_credits`: Credit structure and caps

### Key Optional Fields
- `sla_title`: SLA document title
- `effective_date`: SLA effective date (ISO 8601)
- `version`: SLA version number
- `related_agreement`: Reference to parent MSA or service agreement
- `performance_sla`: Response time and throughput metrics
- `support_sla`: Incident response and resolution times
- `exclusions`: What is not covered by the SLA
- `operational_commitments`: Backup, DR, and compliance SLAs

## Formatting Guidelines

### Availability Percentages
- Use decimal format: "99.9%", "99.95%", "99.99%"
- Include equivalent downtime for reference

### Time Values
- Response times: Use hours/minutes (e.g., "15 minutes", "4 hours")
- Resolution targets: Include business vs calendar distinction

### Credit Percentages
- Express as percentage of monthly fees
- Include tier structure where applicable

## Common Availability Targets Reference

| Target | Downtime/Year | Downtime/Month |
|--------|---------------|----------------|
| 99.9%  | 8.76 hours    | 43.8 minutes   |
| 99.95% | 4.38 hours    | 21.9 minutes   |
| 99.99% | 52.56 minutes | 4.38 minutes   |

## Example Coverage

1. **001 - Cloud Infrastructure SLA**: Enterprise cloud services with tiered availability, detailed severity levels, and comprehensive credit structure.

2. **002 - SaaS Platform SLA**: Software-as-a-service agreement with performance metrics, support response times, and operational guarantees.

## Common Extraction Challenges

- Distinguishing between target and minimum SLA levels
- Extracting exclusions that span multiple sections
- Identifying all severity level definitions
- Capturing credit caps at both monthly and annual levels
