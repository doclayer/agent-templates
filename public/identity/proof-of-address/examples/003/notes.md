# Example 003: Edge Case

Edge Case: Outdated HMRC tax document with Chinese name variants and enhanced financial PII

This example demonstrates POA extraction challenges for:
- Government document exceeding typical acceptance timeframe (17 months old)
- Chinese naming convention (family name first vs Western order)
- Multiple name variants on same document
- Enhanced financial PII (income, employer, tax figures)
- Partial National Insurance number requiring protection
- UK postcode validation for Westminster area
- Tax year format specific to UK (6 April to 5 April)
- TIER_1 document type but age-limited acceptance

The extractor should:
1. Flag document as outside typical acceptance window
2. Calculate document age and compare against thresholds
3. Identify all name variants and naming conventions
4. Validate UK postcode format and area
5. Extract financial details with appropriate sensitivity notes
6. Assess authenticity indicators where possible
7. Provide tiered acceptance recommendations
8. Note enhanced PII sensitivity for tax documents
9. Include name matching guidance for Chinese conventions
10. Recommend requesting more recent documentation

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
