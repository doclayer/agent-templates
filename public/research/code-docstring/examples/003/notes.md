# Example 003: Edge Case

Edge case: Poorly written function with multiple code quality issues

This example demonstrates handling of code with significant documentation challenges:
- Placeholder "TODO" docstring with no actual documentation
- Magic numbers without explanation (42, 2.5)
- Undefined helper function reference
- Ambiguous type handling (accepts int, float, or list)
- Unused parameters (z, *args)
- Unclear kwargs with single-letter names
- Multiple return types based on flags
- Side effects modifying global state
- Dead/unreachable code
- Vague error messages
- No tests available
- Original author departed

The expected output includes:
- Low confidence rating on purpose inference
- All parameters documented with issues noted
- Code quality issues enumerated with recommendations
- Side effects explicitly documented
- Warning that examples cannot be reliably provided
- Generated docstring that includes warnings
- Refactoring recommendations
- Extraction warnings about reliability

This tests the agent's ability to:
1. Handle code with minimal existing documentation
2. Identify and flag code quality issues
3. Infer behavior from implementation when docs missing
4. Generate useful documentation despite poor source code
5. Provide actionable improvement recommendations
6. Avoid fabricating behavior that cannot be verified
7. Appropriately caveat uncertain inferences

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
