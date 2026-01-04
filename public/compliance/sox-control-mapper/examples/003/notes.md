# Example 003: Edge Case

Edge case: Disputed SOX assessment with fraud investigation and incomplete scope

This example tests handling of:
- Disputed findings between management and auditor (severity disagreements)
- Redacted company and auditor names due to ongoing investigation
- Attorney-client privileged document marking
- Incomplete assessment period (Q1-Q2 only of full fiscal year)
- Reduced scope due to deferred and removed controls
- Subsidiary acquisition with unmapped controls
- Uncertain control counts (62 or 67 - recount in progress)
- Control IDs in dispute (legacy vs new framework)
- Control IDs pending assignment (FIN-JE-???)
- Finding sealed due to fraud investigation
- Merged vs separate finding classification dispute
- Legacy control ID mapping incomplete with broken audit trail
- Wide ranges for financial impact ($2M - $8M)
- Restatement risk under assessment
- Variable severity classifications (TBD, disputed)
- Aggregation dispute for multiple deficiencies
- Remediation timeline with best/worst case scenarios
- Multiple open questions requiring resolution
- External auditor sign-off withheld
- Audit Committee decision pending

Expected behavior: Extract all available information, clearly document
disputed classifications with both positions, use null for truly
undetermined values, capture ranges where specific values unavailable,
flag all data quality and dispute issues, and preserve privileged
document status markers.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
