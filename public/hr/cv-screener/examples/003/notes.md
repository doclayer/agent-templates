# Example 003: Edge Case

Edge Case: Bilingual CV with incomplete data, employment gaps, and international format

This example demonstrates extraction challenges when processing:
- Bilingual document (German/English) with incomplete translations
- Redacted PII (address, phone) for privacy protection
- Employment gap (2019-2021) that must be noted but not flagged as error
- German academic titles (Dr.-Ing., Diplom-Informatiker) requiring equivalent mapping
- Incomplete email address missing domain
- Partially illegible company names due to document scanning quality
- German date formats (DD. Month YYYY) requiring normalization
- Missing certification dates
- Text truncation at document margins

The extractor should:
1. Flag data quality issues explicitly
2. Provide English equivalents for foreign degrees
3. Note redacted fields without treating as errors
4. Calculate approximate experience while noting gaps
5. Include confidence score reflecting uncertainty
6. Preserve both original and normalized field values where appropriate

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
