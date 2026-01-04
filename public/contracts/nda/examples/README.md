# Non-Disclosure Agreement (NDA) Extractor Examples

This directory contains example inputs and expected outputs for the NDA Extractor agent.

## Examples Overview

### Example 001: Mutual NDA (Bilateral)
- **Scenario**: Corporate M&A / business relationship exploration
- **Document Type**: Bilateral (mutual) NDA between two companies
- **Key Features**:
  - Mutual obligations (both parties are disclosing and receiving)
  - 3-year agreement term with 5-year confidentiality survival
  - Standard exclusions (publicly available, prior knowledge, independent development)
  - Oral disclosure requirements (30-day written confirmation)
  - Permitted disclosures to employees, contractors, advisors, affiliates
  - Non-solicitation covenant (1 year)
  - Return/destruction with 15-day certification deadline
  - Injunctive relief and attorneys' fees provisions
  - Delaware law with jury waiver
  - Trade secrets protected perpetually
  - Risk Level: Low

### Example 002: Unilateral NDA (Consultant Agreement)
- **Scenario**: Consultant/contractor engagement
- **Document Type**: Unilateral NDA protecting company information
- **Key Features**:
  - One-way obligation (company discloses, consultant receives)
  - Simple letter format
  - 2-year confidentiality survival after engagement ends
  - No standard exclusions defined
  - No permitted third-party disclosures
  - Return of materials required (no destruction option)
  - Injunctive relief only
  - California law
  - Only consultant signature required
  - Risk Level: Medium (missing standard protections for consultant)

## Key Differences Between Examples

| Aspect | Example 001 (Bilateral) | Example 002 (Unilateral) |
|--------|------------------------|--------------------------|
| NDA Type | Bilateral (mutual) | Unilateral |
| Agreement Term | 3 years | Duration of engagement |
| Survival Period | 5 years | 2 years |
| Standard Exclusions | Yes (5 exclusions) | None |
| Permitted Disclosures | Employees, contractors, advisors, affiliates | None |
| Non-Solicitation | Yes (1 year) | No |
| Return Requirements | Return or destroy with certification | Return only |
| Trade Secret Protection | Perpetual | Not specified |
| Risk Level | Low | Medium |
| Both Parties Sign | Yes | Consultant only |

## NDA Types

The agent handles three types of NDAs:

1. **unilateral**: One-way confidentiality (common for employees, contractors, vendors)
2. **bilateral**: Mutual confidentiality (common for business partnerships, M&A)
3. **multilateral**: Three or more parties (less common, used in joint ventures)

## Risk Analysis

The agent provides a risk assessment including:
- **risk_level**: low, medium, or high
- **risk_factors**: Identified concerns in the agreement
- **missing_protections**: Standard terms that are absent
- **unusual_terms**: Non-standard provisions to review

## Schema Validation

All output files conform to the JSON schema defined in `schema.json`. Required fields include:
- `document_type`: Must be "nda"
- `nda_type`: unilateral, bilateral, or multilateral
- `parties`: Disclosing and receiving party information
- `term`: Agreement duration and survival periods

## Usage

These examples demonstrate extraction across different NDA formats:
1. Comprehensive corporate NDAs with full legal protections
2. Simple consultant/contractor confidentiality letters
3. Different term structures and survival periods
4. Varying levels of permitted disclosures
5. Risk assessment and validation
