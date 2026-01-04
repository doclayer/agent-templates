# Example 003: Edge Case

Edge case: Incomplete deal with unprecedented terms and multiple blockers

This example demonstrates handling of a deal submission with severe issues:
- Customer identity unknown (NDA pending)
- Sales rep ownership disputed
- No formal pricing or quote issued
- Multiple terms outside any approval authority
- Contract term length not offered as standard product
- Discount request (60%) far exceeds any threshold
- Several "unprecedented" requests that have never been reviewed
- Multiple departments (Finance, Legal, Engineering) blocked
- Deal effectively cannot be processed in current state

The expected output includes:
- Null values for unknown fields with reasons
- Processing status clearly marked as "blocked"
- Comprehensive list of blocking reasons
- Each non-standard term with severity and blocker status
- Some terms flagged as "unprecedented" or "rejected" outright
- Custom addendum feasibility assessments
- Risk level marked as "EXTREME"
- Clear recommendation to not process
- Required actions before deal can be reviewed

This tests the agent's ability to:
1. Handle radically incomplete deal documentation
2. Recognize when a submission is not ready for review
3. Flag unprecedented requests appropriately
4. Distinguish between "needs approval" and "cannot be approved"
5. Provide actionable guidance to get deal to processable state
6. Communicate clearly that work cannot proceed
7. Avoid forcing a summary when fundamental information is missing

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
