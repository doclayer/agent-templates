# Example 003: Edge Case

Edge case: Draft multilingual privacy policy with extensive compliance gaps

This example tests handling of:
- Draft document with explicit "not ready for publication" status
- Multilingual content (German, English, French) with incomplete translations
- Missing effective date and data controller information
- Placeholder text throughout document [PLACEHOLDER]
- Redacted domain information
- DPO not appointed (requirement unclear)
- Vague language flagged by legal ("may", "possibly", "TBD")
- Internal notes and comments meant to be removed before publication
- Incomplete personal data list (annotated as incomplete)
- Legal basis section flagged for complete rewrite
- Truncated content due to scan errors
- Illegible/smudged text from poor scan quality
- Page break with potential missing content
- Inconsistent contact information between sections
- Non-specific retention periods ("as long as necessary")
- Unconfirmed international transfer destinations
- Cookie policy placeholder without implementation
- Automated decision-making section intentionally blank
- Multiple review sign-offs pending (legal, technical, marketing)
- Missed target completion date
- 12 explicitly documented known issues

Expected behavior: Extract available information, calculate very low compliance
score, document all placeholders and incomplete sections, flag multilingual
issues, capture internal review notes, and generate comprehensive required
actions list for remediation.

**Purpose**: Tests handling of complex or unusual document variations.

**Key challenges**:
- Non-standard document format
- Complex multi-party scenarios
- Edge case field handling
- Validation of extraction robustness
