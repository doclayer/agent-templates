# SLA Highlights Extractor Examples

This directory contains example inputs and expected outputs for the SLA Highlights agent.

## Examples Overview

### Example 001: Service Level Agreement
- **Scenario**: Complete SLA document establishing uptime and response commitments
- **Document Type**: sla_agreement
- **Key Features**:
  - 99.95% uptime target (21.9 minutes max downtime/month)
  - Tiered response times (15 min to 8 hours based on severity)
  - Service credit structure (10% to 100% of monthly fee)
  - Detailed measurement methodology
  - Exclusions (scheduled maintenance, force majeure, customer-caused)
  - Escalation procedures

### Example 002: SLA Performance Report
- **Scenario**: Monthly report showing actual vs. target performance
- **Document Type**: sla_performance_report
- **Key Features**:
  - Actual uptime: 99.72% vs. 99.9% target
  - Service credits earned: $4,750 (10% of monthly fee)
  - Incident summary with response time analysis
  - Root cause analysis for critical incidents
  - Trend analysis over 3 months
  - Recommendations for improvement

## Document Types

The SLA Highlights agent handles two main document types:

1. **sla_agreement**: The contractual SLA document establishing commitments
   - Contains: uptime targets, response times, penalties, measurement methodology

2. **sla_performance_report**: Periodic reports on actual SLA performance
   - Contains: actual uptime, variance, service credits, incident details

## Schema Fields

| Field | Description |
|-------|-------------|
| parties | List of parties to the SLA |
| uptime_target | Target availability percentage |
| response_times | Response time commitments by severity |
| penalties | Service credit structure and remedies |
| measurement | How uptime is calculated and reported |
| document_type | Either "sla_agreement" or "sla_performance_report" |
| month | Reporting period (for performance reports) |
| actual_uptime | Achieved uptime percentage |
| target_uptime | Contractual uptime target |
| variance | Difference between actual and target |
| service_credits | Credits earned for SLA misses |
| critical_incidents | Summary of severity-1 incidents |
| average_response_time | Average response time achieved |

## Usage

These examples can be used to:
1. Test extraction of key SLA terms from agreement documents
2. Validate parsing of SLA performance metrics from reports
3. Ensure correct identification of document type
4. Train the model on different SLA formats and structures
