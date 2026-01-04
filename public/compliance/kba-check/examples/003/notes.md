# Example 003: Edge Case

Edge case: Incomplete KBA session with system errors and international verification

This example tests handling of:
- Abnormally terminated verification session due to connection loss
- Missing session end time and duration (cannot calculate)
- Customer ID not recorded due to system error
- Partial IP address capture (logging failure)
- Device fingerprint not captured
- Corrupted question text (data loss during recovery)
- Questions skipped due to session termination
- Spanish/multilingual content (questions in Spanish with translations)
- Non-ISO date format (DD/MM/YYYY European format)
- International customer with dual citizenship
- Spanish naming convention (paternal + maternal surnames)
- Non-US data sources (Spanish government registries)
- Multiple verification attempts due to technical issues (not fraud)
- Potentially outdated reference data (refinanced mortgage)
- Data source timeouts (Seguridad Social connection failure)
- Support ticket integration reference
- Session marked as technical failure, not customer failure

Expected behavior: Extract all available data, handle multilingual content,
convert non-ISO dates to ISO format, use null for unavailable fields,
distinguish between technical failures and customer failures, and document
all session errors and data quality issues.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
