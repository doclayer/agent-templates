# Example 003: Edge Case

Edge Case: International compensation review with sparse data, multi-currency, and conflicting benchmarks

This example demonstrates extraction challenges for:
- Rare specialization with limited market data (0 exact matches)
- Multi-currency complexity (JPY salary, CHF reporting line, USD comparisons)
- Currency fluctuation impact on compensation value
- Location mismatch (remote in Japan, reports to Switzerland HQ)
- Hybrid role (60% research, 40% management) complicating benchmarking
- Acquisition legacy compensation requiring adjustment
- Multiple proxy benchmarks with conflicting percentile positions (30th-51st)
- Internal equity concerns across global offices
- High flight risk with competitor offer
- Budget constraints across entities
- Multiple recommendation scenarios with different trade-offs

The extractor should:
1. Preserve all benchmark options with their limitations
2. Handle multi-currency amounts with exchange rate context
3. Calculate and note the variance in percentile positions
4. Identify internal equity gaps with specific comparisons
5. Capture flight risk assessment and retention concerns
6. Extract all recommendation scenarios with implications
7. Note data quality limitations explicitly
8. Flag acquisition-related legacy issues
9. Provide appropriately reduced confidence score
10. Maintain confidentiality classification

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
