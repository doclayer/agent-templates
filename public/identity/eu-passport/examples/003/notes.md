# Example 003: Edge Case

Edge Case: Croatian passport from recent Schengen member with legacy system considerations

This example demonstrates extraction challenges for:
- EU/Schengen member state with recent accession (January 2023)
- Legacy system compatibility concerns (HRV may not be recognized)
- Simultaneous Schengen and Eurozone membership
- Croatian-specific bilingual format (Croatian/English)
- Former Yugoslav republic historical context
- Dual citizenship possibility
- Croatian character transliteration (C, S, Z with carons)
- Post-independence place of birth (no historical country name issue)
- USA Visa Waiver Program eligibility (Croatia joined 2021)
- Post-Brexit UK travel status

The extractor should:
1. Confirm current Schengen/EU membership status
2. Note legacy system compatibility warnings
3. Provide historical context (Yugoslavia, independence)
4. Document travel privilege status for key destinations
5. Handle Croatian language elements and abbreviations
6. Note dual citizenship possibility
7. Validate MRZ with all check digits
8. Confirm document integrity and format consistency
9. Include post-Brexit UK travel status
10. Provide high confidence score for well-formatted document

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
