# Example 003: Edge Case

Edge case: Legacy dataset with missing documentation and governance issues

This example demonstrates handling of a dataset with severe documentation gaps:
- Original creators no longer available
- No data dictionary or documentation
- Unknown data source and collection methodology
- Potential PII with unclear de-identification status
- Unknown IRB/ethics approval status
- Multiple file versions with unclear relationships
- Significant data quality issues
- Restricted usage pending legal review
- No established governance or retention policy

The expected output includes:
- Null values for undeterminable fields
- Clear documentation of what is unknown vs. known
- Data quality issues enumerated with severity
- Ethics and privacy section highlighting risks
- Governance gaps explicitly listed
- Recommended actions with priorities
- Dataset status marked as restricted
- Usability score indicating not recommended for use
- Strong extraction warnings about limitations

This tests the agent's ability to:
1. Handle datasets with missing critical metadata
2. Identify and escalate privacy/compliance risks
3. Avoid recommending use of problematic datasets
4. Document governance gaps systematically
5. Provide actionable remediation steps
6. Clearly communicate that the dataset should not be used
7. Preserve whatever information is available while noting limitations

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
