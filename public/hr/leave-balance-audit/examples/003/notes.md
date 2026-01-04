# Example 003: Edge Case

Edge Case: Complex leave audit with FMLA, multi-state compliance, and system discrepancies

This example demonstrates extraction challenges for:
- Negative leave balance with FMLA protection implications
- System vs. manual audit discrepancy (23.5 day variance)
- Employee name change requiring record reconciliation
- Multi-state relocation (Texas to California) with retroactive law applicability
- FMLA/Parental leave interaction and exhaustion tracking
- ADA accommodation request pending during leave period
- Manager vacancy affecting approval chain
- System migration causing data quality issues (hours to days conversion)
- Protected leave status limiting corrective actions

The extractor should:
1. Identify all compliance flags (FMLA, ADA, state laws)
2. Note discrepancies between reported and audited values
3. Track name changes and their impact on record matching
4. Flag multi-state considerations with applicable laws
5. Preserve legal notes regarding leave recovery restrictions
6. Include all recommended actions with priority levels
7. Note PII handling requirements for medical leave data
8. Provide confidence score reflecting data quality issues

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
