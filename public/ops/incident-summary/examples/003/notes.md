# Example 003: Edge Case

Edge case: Incident with unknown root cause and impaired monitoring

This example demonstrates handling of an incident report with significant unknowns:
- Root cause was external (cloud provider outage), not internal
- Monitoring infrastructure was affected, limiting visibility
- Exact impact metrics (user count, revenue) could not be determined
- No specific internal service identified as failing
- Initial severity was unknown
- Response was hampered by observability gaps

The expected output includes:
- Classification of root cause as external dependency
- Null or "Unknown" values for metrics that couldn't be determined
- Explicit "data_gaps" section listing what information is missing
- "challenges_during_incident" section documenting response difficulties
- Extraction notes acknowledging data quality limitations
- Recommendations focused on improving resilience to similar external failures
- Follow-up items addressing monitoring redundancy and automation

This tests the agent's ability to:
1. Handle incidents where the problem originated outside the organization
2. Acknowledge uncertainty rather than fabricating metrics
3. Extract useful information despite incomplete data
4. Identify observability gaps as a systemic issue
5. Recommend improvements for external dependency failures

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
