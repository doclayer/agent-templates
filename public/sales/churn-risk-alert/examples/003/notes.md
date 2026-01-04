# Example 003: Edge Case

Edge case: Account with contradictory health signals

This example demonstrates handling of an account where metrics tell conflicting stories:
- Strong usage growth (+36% users, +133% API calls) suggesting healthy engagement
- Terrible sentiment scores (NPS -42, CSAT 2.0/5) suggesting imminent churn
- 642% increase in support tickets despite expanding usage
- Executive sponsor both praising and criticizing the product
- Internal teams (CSM, Support, Sales, Engineering) providing contradictory assessments
- Recent contract renewal and expansion despite apparent frustration
- Competitive evaluation underway alongside license expansion

The expected output includes:
- Risk level marked as "INDETERMINATE" rather than forcing HIGH/MEDIUM/LOW
- Detailed breakdown of the conflicting signals
- Multiple hypotheses explaining the divergence
- Engagement contradictions explicitly paired
- Internal note conflicts documented
- Health score components shown but composite marked as null
- Automation override flag indicating human review required
- Recommended actions focused on resolving ambiguity

This tests the agent's ability to:
1. Recognize when standard risk models fail
2. Avoid forcing a classification when signals conflict
3. Present both positive and negative indicators transparently
4. Generate hypotheses about unusual patterns
5. Escalate appropriately rather than making unreliable predictions
6. Recommend investigative actions rather than standard playbooks

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
