# SOX Control Mapper - Field Descriptions

This document describes the fields extracted by the SOX Control Mapper agent from SOX compliance documentation including control narratives and framework assessments.

## Control Mapping Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `process` | string | No | Business process the control belongs to (e.g., Revenue Recognition) |
| `control_id` | string | No | Unique identifier for the control (e.g., FIN-REV-001) |
| `control_description` | string | No | Narrative description of what the control does |
| `control_owner` | string | No | Person responsible for control execution |
| `testing_frequency` | string | No | How often the control is tested (e.g., Quarterly, Annually) |
| `control_type` | string | No | Type of control: Preventive, Detective, or Corrective |
| `risk_level` | string | No | Risk assessment: Low, Medium, High, or Critical |
| `evidence` | array | No | Documentation required to demonstrate control operation |
| `document_type` | string | Yes | Type of document: `sox_control_mapping` or `control_framework_assessment` |

## Control Types

- **Preventive**: Controls that prevent errors or irregularities from occurring
- **Detective**: Controls that identify errors or irregularities after they occur
- **Corrective**: Controls that remedy errors or irregularities once detected

## Framework Assessment Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `company` | string | No | Name of the assessed company |
| `assessment_period` | string | No | Time period covered by the assessment |
| `total_controls` | string | No | Total number of controls in scope |
| `implemented_controls` | string | No | Number of controls that are implemented |
| `missing_controls` | string | No | Number of controls that are not implemented |
| `control_deficiencies` | string | No | Number of controls with deficiencies |
| `overall_rating` | string | No | Overall assessment rating |
| `key_deficiencies` | array | No | List of significant control deficiencies |
| `remediation_timeline` | string | No | Expected timeline to address deficiencies |

## Deficiency Severity Levels

SOX control deficiencies are typically classified as:

- **Control Deficiency**: A control does not allow management or employees to prevent or detect misstatements on a timely basis
- **Significant Deficiency**: A control deficiency, or combination of deficiencies, that is less severe than a material weakness but important enough to merit attention
- **Material Weakness**: A deficiency, or combination of deficiencies, that results in a reasonable possibility of a material misstatement not being prevented or detected

## Overall Rating Interpretation

- **Effective**: All key controls operating as designed
- **Satisfactory**: Minor deficiencies that do not impact overall control effectiveness
- **Needs Improvement**: Significant deficiencies requiring management attention
- **Ineffective**: Material weaknesses present that require immediate remediation

## SOX Framework References

### COSO Framework Components

1. Control Environment
2. Risk Assessment
3. Control Activities
4. Information and Communication
5. Monitoring Activities

### Common Control Categories

- **Entity-Level Controls (ELCs)**: Governance and oversight controls
- **Process-Level Controls (PLCs)**: Transaction processing controls
- **IT General Controls (ITGCs)**: Technology infrastructure controls
- **IT Application Controls (ITACs)**: Automated controls within applications

## Example Scenarios

### Example 001: Individual Control Documentation
A detailed control narrative for FIN-REV-001 (Revenue Reconciliation) including control description, testing procedures, evidence requirements, and SOX framework mapping. This represents typical control documentation used in SOX compliance programs.

### Example 002: Framework Assessment Report
A quarterly SOX compliance assessment for GlobalFinance Corp showing overall control population statistics, identified deficiencies (including a material weakness), and remediation timelines. This demonstrates how the agent extracts aggregate assessment information from compliance reports.
