# Example 003: Edge Case

Edge case: Incomplete brief with vague requirements

This example demonstrates handling of an incomplete blog brief that lacks critical information:
- No specific topic defined (just "AI or something")
- Target audience uncertain ("probably developers? or maybe business people?")
- Missing tone/voice specification
- No word count or length requirements
- Vague deadline ("next week sometime")
- No defined call-to-action
- Unresearched SEO keywords

The expected output includes:
- Null values for truly missing fields
- Recommendations for each undefined element
- List of missing information requiring clarification
- Clarification questions for stakeholders
- Extraction status flagged as "incomplete"
- Low confidence indicators where applicable

This tests the agent's ability to gracefully handle ambiguous input and provide actionable feedback rather than fabricating missing information.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
