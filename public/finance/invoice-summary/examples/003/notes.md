# Example 003: Edge Case

This example represents an edge case with missing fields, redacted information, and non-standard formatting.

**Coverage**: Tests handling of missing required fields, redacted PII, and alternative payment terms.

**Key points**:
- Missing invoice number (should use "N/A")
- Redacted client name (privacy consideration)
- "Net 30" instead of specific due date (requires calculation)
- Different currency format (USD prefix)
- Missing optional fields like addresses
