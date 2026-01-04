# NDA Compliance Check Examples

This directory contains example inputs and expected outputs for the NDA Compliance Check agent template.

## Examples

### 001 - Standard Unilateral NDA (Compliant)
A straightforward unilateral NDA between TechVision Solutions and Global Consulting Partners. This example demonstrates:
- Proper marking requirements
- Standard exclusions for confidential information
- Compliant term (3 years) and survival period (2 years)
- Clear return/destruction obligations
- Injunctive relief provisions

**Risk Assessment**: Low - Meets all playbook requirements

### 002 - Multi-Party Mutual NDA (Needs Review)
A complex multilateral NDA between three pharmaceutical/biotech companies for a joint venture. This example demonstrates:
- Three-party mutual disclosure arrangement
- Extended term (7 years) exceeding standard playbook limits
- Embedded non-compete provision (compliance concern)
- Missing standard exclusions
- Strong survival provisions for trade secrets

**Risk Assessment**: High - Contains non-compete clause and missing standard protections

## Schema

The `schema.json` file defines the required output fields for NDA compliance extraction:
- `parties`: Names of all parties to the agreement
- `party_types`: Role of each party (Disclosing/Receiving/Mutual)
- `confidential_info`: Categories of protected information
- `term`: Duration of the agreement
- `document_type`: Type of NDA document

## Compliance Checks

The agent evaluates NDAs against these playbook requirements:
1. **Term**: Should not exceed 5 years unless trade secrets involved
2. **Survival**: Minimum 2 years post-termination required
3. **Exclusions**: Must include standard carve-outs
4. **Return**: Clear return or destruction obligation required
5. **Remedies**: Injunctive relief provision should be present
6. **Definition**: Confidential information must be clearly defined
