# Example 003: Edge Case

Edge case: Pipeline report with severe data quality issues

This example demonstrates handling of a pipeline health report where:
- Multiple data anomalies detected (negative values, duplicates, orphans)
- Coverage ratio critically low (0.4x vs 3x target)
- Significant portion of data is unreliable
- Historical metrics cannot be calculated
- Stale records skew all aggregate statistics
- Rep departures created orphaned pipeline
- Some metrics are calculable, others are not

The expected output includes:
- Data quality status explicitly marked as "unreliable"
- Detailed breakdown of each data quality issue with counts and severity
- Separation of "reported metrics" (low confidence) vs "reliable metrics" (high confidence)
- Adjusted estimates that account for known issues
- Explicit list of metrics that cannot be reported
- Pipeline stage data with reliability warning
- Critical actions required before any reporting
- Report marked as not shareable in current state

This tests the agent's ability to:
1. Recognize when source data is too poor for reliable analysis
2. Separate reliable from unreliable metrics
3. Provide adjusted estimates with explicit assumptions
4. Flag reports as not ready for consumption
5. Recommend data cleanup before further analysis
6. Avoid presenting unreliable numbers as authoritative
7. Communicate systematic vs. one-off data issues

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
