# Universal Clause Extractor Examples

This directory contains example inputs and outputs for the Universal Clause Extractor agent template.

## Overview

The Universal Clause Extractor identifies and extracts individual clauses from any contract type, classifying each by type and assessing risk level. It supports 200+ standard clause types across categories including:

- Parties and Definitions
- Term and Termination
- Financial
- Performance and Obligations
- Intellectual Property
- Confidentiality
- Data and Privacy
- Liability and Risk
- Compliance
- Dispute Resolution
- Restrictive Covenants
- General Provisions

## Examples

### Example 001: Software License Agreement

**Input:** A standard software license and services agreement between a technology company (Licensor) and an enterprise customer (Licensee).

**Key Characteristics:**
- 22 clauses extracted
- Covers license grant, restrictions, payment terms, IP ownership
- Includes liability caps and indemnification provisions
- Standard technology licensing structure

**Notable Findings:**
- Missing SLA, data protection, and force majeure clauses
- Automatic renewal without price protection flagged as medium risk
- Feedback clause with broad IP assignment identified

### Example 002: Master Professional Services Agreement

**Input:** A master professional services agreement for healthcare IT consulting with SOW-based engagement model.

**Key Characteristics:**
- 28 clauses extracted
- Healthcare industry context with HIPAA considerations
- Time and materials pricing with expense controls
- Comprehensive insurance requirements ($5M E&O)

**Notable Findings:**
- HIPAA BAA referenced but not attached (flagged as high risk)
- 15-day cure period shorter than typical 30 days
- Subcontractor usage without prior approval in healthcare context flagged
- Venue provisions favor Provider

## Output Schema

Each extraction includes:

- **clauses**: Array of extracted clauses with:
  - Clause identification and classification
  - Exact language from the contract
  - Plain language summary
  - Key terms (parties, time periods, monetary values)
  - Risk assessment (level, factors, market standard analysis)
  - Negotiation recommendations

- **clause_summary**: Aggregated counts by category and risk level

- **missing_clauses**: Expected clauses not found with importance rating

- **non_standard_provisions**: Unusual or concerning provisions identified

## Usage

These examples demonstrate the agent's ability to:
1. Parse complex legal documents
2. Identify and categorize clauses accurately
3. Assess risk levels based on one-sidedness and market standards
4. Flag missing protections and non-standard provisions
5. Provide actionable negotiation guidance
