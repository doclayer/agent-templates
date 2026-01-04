# MSA Risk Checker Examples

This directory contains examples for the MSA Risk Checker template. The agent identifies and extracts risk clauses from Master Services Agreements, including limitation of liability, termination provisions, indemnification terms, and force majeure clauses.

## Expected Output Fields

### Required Fields
- `document_type`: Either "msa_agreement" or "risk_assessment"

### Standard MSA Agreement Fields
- `parties`: Names of contracting parties
- `liability_cap`: Limitation of liability terms
- `termination_notice`: Notice period for termination
- `termination_for_cause`: Conditions for cause-based termination
- `indemnification`: Indemnification obligations
- `force_majeure_period`: Duration before force majeure termination right

### Risk Assessment Fields
- `contract_type`: Type/name of contract being assessed
- `high_risk_clauses`: Clauses presenting significant risk
- `medium_risk_clauses`: Clauses requiring attention
- `low_risk_clauses`: Standard/acceptable clauses

## Formatting Guidelines

### Currency
- Include currency symbol and amount
- Example: "$500,000" or "$1,000,000"

### Time Periods
- Specify unit clearly
- Examples: "30 days", "90 days notice", "6 months fees"

### Risk Descriptions
- Be concise but specific
- Include section references where available
- List multiple items separated by commas

## Example Coverage

1. **001 - Standard MSA Agreement**: Cloud services MSA with balanced risk provisions, including liability cap, termination rights, indemnification obligations, and force majeure terms.

2. **002 - Risk Assessment Summary**: Legal department risk assessment categorizing contract clauses into high, medium, and low-risk categories with specific recommendations.

## Common Extraction Challenges

- Distinguishing between MSA agreements and risk assessment documents
- Identifying all components of liability caps (amount, time basis, exceptions)
- Parsing complex termination provision hierarchies
- Extracting indemnification scope and limitations
- Identifying force majeure trigger events and durations
- Categorizing risk levels based on clause content
- Capturing both the clause terms and associated risk analysis
