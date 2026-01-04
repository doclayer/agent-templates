# Example 003: Edge Case

NICU late charge replacement claim edge case: Newborn patient still inpatient (interim bill), Type of Bill 0117 for late charges, multiple omitted charges from original claim (surgery, pharmacy, OR time), patient without legal name yet (birth certificate pending), mother as subscriber for Medicaid coverage, coding discrepancy flagged for review (birth weight vs diagnosis code), multiple procedures added post-original submission, and reference to original claim ICN for claims coordination.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
