# Example 003: Edge Case

Edge case: Legacy system with severely outdated and incomplete documentation

This example demonstrates handling of a service with critical documentation gaps:
- Documentation last updated 6+ years ago (2019)
- Original owner and all knowledgeable personnel have departed
- Most technical details are unverified or unknown
- No defined on-call rotation
- No documented recovery procedures
- Unclear infrastructure location (datacenter vs cloud)
- Missing connection strings and credentials
- Tribal knowledge from old Slack messages only

The expected output includes:
- Null values for unknown fields with explanatory notes
- Explicit "unverified" classifications for uncertain information
- Candidate lists for unknown values (port numbers, endpoints)
- Comprehensive knowledge_gaps section
- Prioritized risks with severity levels
- Immediate actions required to make system supportable
- Extraction warnings about documentation reliability
- Playbook status flagged as "incomplete"

This tests the agent's ability to:
1. Handle severely outdated documentation
2. Distinguish between confirmed and unverified information
3. Identify critical knowledge gaps
4. Prioritize discovery and remediation actions
5. Clearly communicate that the output is insufficient for production use
6. Avoid fabricating details that could lead to operational mistakes

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
