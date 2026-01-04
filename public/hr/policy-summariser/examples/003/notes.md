# Example 003: Edge Case

Edge Case: Draft global policy with incomplete sections, multi-jurisdiction complexity, and pending approvals

This example demonstrates extraction challenges for:
- DRAFT document status with pending final approval
- Effective date not yet determined
- Multiple incomplete or placeholder sections
- Multi-jurisdiction policy (US, UK, Germany, France, Singapore, Japan)
- Conflict of laws clauses affecting applicability
- Works council and union consultation requirements
- Regional variations requiring separate supplements
- Incomplete scan (Page 4 missing)
- Pending definitions and amounts across regions
- Superseding multiple existing regional policies
- Complex approval chain with multiple stakeholders

The extractor should:
1. Clearly flag document as DRAFT with caveats about completeness
2. Extract available information while noting gaps
3. Identify all pending consultations and approvals
4. Preserve regional variations and conflicts
5. Note incomplete sections explicitly
6. Identify superseded policies being replaced
7. Handle multi-currency amounts with pending values
8. Flag data quality issues affecting reliability
9. Note conflict of laws implications
10. Provide reduced confidence score reflecting draft status

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
