# Example 003: Edge Case

Edge case: SLO report with conflicting data from multiple monitoring sources

This example demonstrates handling of an SLO report where:
- Multiple monitoring systems report different uptime percentages
- Data discrepancies span 100+ minutes difference between sources
- Some sources show SLO met, others show SLO missed
- Maintenance windows handled inconsistently across systems
- No single source of truth established
- External dependency failures have unclear attribution
- Degraded performance vs. complete downtime not clearly defined

The expected output includes:
- SLO status marked as "disputed" rather than definitively MET or MISSED
- All source data presented with individual calculations
- Detailed measurement discrepancies with root causes
- Multiple error budget scenarios based on different data sources
- List of disputed incidents requiring policy decisions
- Recommendations focused on measurement methodology
- Data quality explicitly flagged as "unreliable"
- Extraction warning about inability to make definitive determination

This tests the agent's ability to:
1. Handle conflicting data without forcing a false determination
2. Present multiple perspectives on ambiguous metrics
3. Identify root causes of measurement discrepancies
4. Recommend process improvements rather than just report numbers
5. Acknowledge when data quality prevents reliable conclusions
6. Highlight policy gaps that need resolution

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
