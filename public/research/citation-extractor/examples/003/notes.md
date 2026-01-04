# Example 003: Edge Case

Edge case: Citations with OCR errors, incomplete data, and unusual formats

This example demonstrates handling of citations with multiple quality challenges:
- OCR errors from scanned PDF (1s/ls, 0s/Os)
- Incomplete citations from page truncation
- Citations with no author, date, or title
- Secondary citations (citing via another source)
- Non-Latin characters (Chinese, special European characters)
- Encoding corruption
- Unpublished oral presentations
- Personal communications (non-retrievable)
- URL-only citations without metadata
- Internal cross-references (footnotes)
- Redacted/classified content
- Latin abbreviations (ibid, op. cit.)
- Forthcoming/unpublished works

The expected output includes:
- OCR corrections noted in quality_issues
- Confidence scores for each citation
- Clear extraction_status for problematic entries
- Original language preserved alongside translations
- Recommendations for resolving incomplete citations
- Summary statistics on extraction success rate
- Low data quality score reflecting source problems

This tests the agent's ability to:
1. Correct common OCR errors while flagging corrections made
2. Handle multilingual content appropriately
3. Identify citation types that cannot be verified
4. Distinguish between extraction failures and intentionally incomplete sources
5. Provide actionable recommendations for improving citation quality
6. Handle academic conventions like ibid and secondary citations

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
