# Example 003: Edge Case

Edge Case: Indian passport with ECR status and South Indian naming convention

This example demonstrates extraction challenges for:
- Emigration Check Required (ECR) passport status
- South Indian (Tamil) naming convention (Given Names + Father's Name)
- Name ordering different from Western convention
- ECR country list and employment travel restrictions
- Observations page with family details (father, mother, spouse)
- Previous passport linkage
- Residential address on passport
- Complex name transliteration in MRZ
- File number and administrative references
- Criteria for ECR to ECNR upgrade

The extractor should:
1. Identify and flag ECR status with implications
2. List ECR countries requiring emigration clearance
3. Distinguish employment travel (clearance required) from tourism (exempt)
4. Explain South Indian naming convention and MRZ treatment
5. Extract family details from observations page
6. Link previous passport number
7. Capture residential address with PII considerations
8. Note upgrade eligibility criteria
9. Provide high confidence for well-structured document
10. Include comprehensive PII handling notes for address and family data

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
