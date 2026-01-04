# Example 003: Edge Case

Edge Case: Suspected fraudulent US passport with multiple fraud indicators

This example demonstrates verification failure detection for:
- MRZ composite check digit failure (critical fraud signal)
- Photo manipulation signs (compression artifacts, edge anomalies, resolution issues)
- Font inconsistencies between name elements
- Invalid passport number format (all-numeric, should be alphanumeric)
- Sequential passport number pattern (999888777)
- Static hologram (genuine should shift colors)
- Document condition inconsistent with claimed age (too pristine)
- Photo background color deviation
- Lighting inconsistencies in photo

The verifier should:
1. Calculate fraud score and assign CRITICAL risk level
2. Identify all specific fraud indicators with severity
3. Fail MRZ validation and explain discrepancy
4. Document photo manipulation evidence
5. Note format violations for passport number
6. Assess security features with limitations noted
7. Provide clear REJECT decision
8. Include required next steps (SAR, escalation, evidence preservation)
9. Require mandatory human review
10. Handle PII appropriately for suspected fraud case
11. Maintain full audit trail with document reference

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
