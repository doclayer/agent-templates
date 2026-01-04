# Example 003: Edge Case

Edge case: Incomplete screening report with multiple data quality issues

This example tests handling of:
- OCR failures and corrupted data fields
- Ambiguous date formats (DD/MM/YY vs MM/DD/YY)
- Conflicting nationality information (PRC vs Taiwan)
- System timeouts and connection errors (OFAC check failed)
- Common name matching issues (multiple potential PEP matches)
- Multilingual content (Mandarin Chinese) requiring translation
- Missing required fields (DOB, entity type, ID documents)
- Inconclusive screening results requiring manual review
- Risk scoring system offline

Expected behavior: Extract available data, use null for unavailable fields,
document all warnings and data quality issues, and flag for manual review.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
