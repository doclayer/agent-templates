# Example 003: Edge Case

Edge case: Messy keyword data with quality issues

This example demonstrates handling of keyword data with multiple quality problems:
- Duplicate keywords with varying case (best CRM software, Best CRM Software, BEST CRM SOFTWARE)
- Invalid extraction placeholders (#N/A, undefined, null, ERROR_KEYWORD_EXTRACTION_FAILED)
- Outdated keywords (2019, 2024 dated terms)
- Missing volume/difficulty metrics
- Mixed data sources with inconsistent formatting
- Comma-separated values mixed with individual entries
- Trademark/competitor brand name concerns
- Low-volume long-tail keywords flagged for potential exclusion

The expected output includes:
- Cleaned and deduplicated clusters
- Data quality issues section documenting problems found
- Excluded keywords with specific reasons
- Warnings about data reliability
- Recommendations for data cleanup
- Low data quality score indicator
- Trademark warnings for competitor terms

This tests the agent's ability to process imperfect real-world data exports and provide transparency about data quality limitations.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
