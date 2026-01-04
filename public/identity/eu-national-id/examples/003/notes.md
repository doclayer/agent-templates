# Example 003: Edge Case

Edge Case: Pre-2021 format Polish ID with name change, expiring soon, and document wear

This example demonstrates extraction challenges for:
- Old format EU national ID (pre-2021, not compliant with EU 2019/1157)
- No MRZ (Machine Readable Zone) for cross-validation
- No biometric chip
- Document expiring within 6 weeks
- Physical document condition issues (wear, fading, lamination lifting)
- Partially obscured PESEL number
- Polish-specific gender abbreviation (K = Kobieta/Female)
- Hyphenated surname from marriage with name change history
- Data inconsistency (marriage date after issue date but married name shown)
- Multiple given names (common in Polish naming convention)
- Polish language abbreviations requiring interpretation

The extractor should:
1. Flag document as expiring soon with specific timeframe
2. Note pre-2021 format limitations (no MRZ, no biometric)
3. Identify data inconsistencies requiring verification
4. Document physical condition issues
5. Interpret Polish-specific codes (K = Female)
6. Note partially obscured data with appropriate caveats
7. Provide name change history context
8. Include verification recommendations
9. Handle PESEL as sensitive PII with appropriate notes
10. Reduce confidence score due to data quality issues

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
