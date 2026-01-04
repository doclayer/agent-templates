# RFP Compliance Matrix Examples

This directory contains example inputs and outputs for the RFP Compliance Matrix agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `rfp_id` | string | Unique identifier for the RFP |
| `issuer` | string | Organization issuing the RFP |
| `due_date` | string | RFP response deadline |
| `mandatory_count` | string | Number of mandatory requirements |
| `mandatory_requirements` | string | Summary of mandatory requirements |
| `preferred_count` | string | Number of preferred requirements |
| `preferred_requirements` | string | Summary of preferred requirements |
| `technical_count` | string | Number of technical requirements |
| `technical_requirements` | string | Summary of technical requirements |
| `requirement_m1` | string | First mandatory requirement description |
| `m1_status` | string | Compliance status (COMPLIANT, PARTIAL, NON-COMPLIANT) |
| `m1_evidence` | string | Evidence supporting compliance |
| `requirement_m2` | string | Second mandatory requirement description |
| `m2_status` | string | Compliance status |
| `requirement_p1` | string | First preferred requirement description |
| `p1_status` | string | Compliance status |
| `p1_gap` | string | Gap description if not fully compliant |
| `requirement_t4` | string | Technical requirement description |
| `t4_status` | string | Compliance status |
| `overall_compliance` | string | Summary of overall compliance status |
| `document_type` | string | "rfp_compliance_matrix" |

## Example Directories

### 001 - RFP Requirements Extraction
Initial extraction of requirements from an RFP document, categorizing mandatory, preferred, and technical requirements.

### 002 - RFP Response Tracker
Compliance tracking for specific requirements, showing status, evidence, and gaps for each requirement.

## Usage

Each example directory contains:
- `input.txt` - RFP document or compliance tracking notes
- `output.json` - Structured compliance matrix with requirement categorization and status
