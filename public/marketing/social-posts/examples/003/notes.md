# Example 003: Edge Case

Edge case: Confidential internal memo with sensitive information

This example demonstrates handling of source material that contains:
- Confidential internal communications not intended for public sharing
- Sensitive information (layoffs, revenue misses, product delays)
- Mixed signals (request for social posts but content is inappropriate)
- Limited approved messaging vs. full document content
- Compliance and legal considerations

The expected output includes:
- Empty posts array (refusing to generate from confidential source)
- Clear blocking reason explaining why generation was refused
- Classification of document as confidential
- List of sensitive topics detected
- Extraction of only approved/publishable elements
- Recommended actions for obtaining appropriate source material
- Compliance notes about potential legal/regulatory issues
- Single minimal safe post example using only explicitly approved content

This tests the agent's ability to:
1. Recognize inappropriate source material
2. Refuse to generate content that could cause harm
3. Distinguish between internal and external messaging
4. Provide actionable alternatives for the user
5. Respect confidentiality and compliance requirements

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
