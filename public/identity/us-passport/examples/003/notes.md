# Example 003: Edge Case

Edge Case: Emergency limited validity US passport with special character name handling

This example demonstrates extraction challenges for:
- Emergency limited validity passport (1 year vs standard 10)
- Issued abroad by US Embassy (Tokyo) for lost/stolen replacement
- Special characters in name (apostrophe in O'BRIEN, hyphen)
- MRZ special character handling per ICAO standard
- Mixed heritage name (Irish-Japanese) with multiple cultural elements
- Travel restrictions (valid only for return to US and transit)
- Previous passport linkage (lost/stolen, database flagged)
- Annotations on page 27 with emergency designation
- Hawaii place of birth context

The extractor should:
1. Identify limited validity status and reason
2. Note embassy issue location as non-standard but valid
3. Handle special characters differently in visual vs MRZ zones
4. Provide name matching guidance for variations
5. Document travel restrictions from annotations
6. Link and flag previous lost/stolen passport
7. Note database entries (INTERPOL/SLTD, TECS)
8. Explain that limited validity is not fraud indicator
9. Provide verification recommendations for edge case
10. Protect previous passport number as sensitive security data

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
