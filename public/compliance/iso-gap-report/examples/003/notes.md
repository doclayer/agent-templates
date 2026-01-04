# Example 003: Edge Case

Edge case: Draft/incomplete ISO 27001 gap analysis with multiple data quality issues

This example tests handling of:
- Draft/preliminary documents marked as incomplete
- Redacted organization name due to NDA confidentiality
- Incomplete dates and illegible assessor information (scan quality issues)
- Legacy ISO 27001:2013 control IDs requiring mapping to 2022 format
- Unmapped/pending control translations
- Estimated ranges instead of exact counts (e.g., "8-12", "65-75%")
- Disputed findings between IT and auditor (conflicting evidence)
- Multilingual content (French text) requiring translation
- Missing appendices and incomplete scope definition
- Outdated policy documents (>3 years old)
- Conflicting information from multiple sources
- Risk level that cannot be determined due to incomplete data

Expected behavior: Extract available data, use null for undetermined fields,
document all estimates as ranges, flag disputed findings, and capture all
data quality warnings for downstream review.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
