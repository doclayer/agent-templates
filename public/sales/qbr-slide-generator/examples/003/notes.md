# Example 003: Edge Case

Edge case: QBR for customer undergoing acquisition with significant data gaps

This example demonstrates handling of a QBR request where:
- Customer was acquired mid-quarter with major organizational changes
- CSM position is vacant (resigned during transition)
- Usage analytics broke due to SSO integration change
- Only 1 of 3 months of data available
- All previous stakeholders have departed or changed roles
- New decision makers not yet identified
- Payments pending review (soft churn signal)
- Contract under legal review due to acquisition clause
- Competitor has existing relationship with acquiring company
- Standard QBR preparation checklist entirely incomplete

The expected output includes:
- QBR readiness explicitly marked as "not_ready"
- Recommendation to delay QBR with specific prerequisites
- Partial metrics clearly labeled with coverage period
- Data availability breakdown by category
- Comprehensive list of unknown factors
- QBR checklist showing all items blocked
- Stakeholder status including departures and transitions
- Alternative output for if QBR is required anyway
- Focus on recommended actions rather than metrics

This tests the agent's ability to:
1. Recognize when a QBR cannot be meaningfully generated
2. Handle customer lifecycle events (M&A) gracefully
3. Distinguish between data gaps and actual issues
4. Recommend appropriate business response (delay, not fabricate)
5. Provide alternative path forward if QBR is mandated
6. Identify relationship-based opportunities (promoted contact)
7. Flag competitive and churn risks in transition scenarios

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
