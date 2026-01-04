# Example 003: Edge Case

Edge Case: Expired NY license with COVID extension sticker, Spanish naming, and no REAL ID

This example demonstrates extraction challenges for:
- Expired license with COVID-19 extension sticker of uncertain validity
- Spanish naming convention (paternal + maternal surnames hyphenated)
- Multiple given names including "DEL CARMEN"
- NY license number format with spaces (differs from continuous digit format)
- Non-REAL ID compliant document with federal use limitations
- Extension sticker validity depending on evolving policy
- Document showing wear consistent with age
- Apartment address with unit on separate line

The extractor should:
1. Parse Spanish naming convention with both surnames
2. Identify expired status with extension and flag uncertainty
3. Note REAL ID non-compliance and federal limitations
4. Normalize license number format for system compatibility
5. Decode restrictions (A = corrective lenses)
6. Provide verification steps for extension validity
7. Assess document condition and authenticity
8. Give tiered acceptance recommendations by use case
9. Note federal deadline (05/07/2025) for REAL ID requirement
10. Include appropriate PII handling notes for state-issued ID

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
