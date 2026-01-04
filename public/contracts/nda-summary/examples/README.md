# NDA Summary Examples

This directory contains examples for the NDA Summary agent template. The agent extracts key information from Non-Disclosure Agreements including parties, terms, obligations, and governing law.

## Expected Output Fields

The JSON output should include the following fields (all required unless noted):

- `parties`: Array of party names involved in the NDA (array of strings, minimum 2)
- `term`: Duration or term of the confidentiality obligations (string)
- `governing_law`: Jurisdiction governing the agreement (string)
- `obligations`: Key confidentiality obligations (array of strings)
- `confidential_information` (optional): Definition of what constitutes confidential information (array of strings)
- `exclusions` (optional): What is excluded from confidential information (array of strings)
- `remedies` (optional): Available remedies for breach (array of strings)
- `return_of_information` (optional): Requirements for returning confidential information (string)

## Formatting Guidelines

- Extract party names exactly as they appear in the document
- Specify term duration clearly (e.g., "5 years", "perpetual", "until [condition]")
- Include jurisdiction details (e.g., "State of California", "England and Wales")
- List obligations as bullet points or numbered items
- Use consistent formatting for optional fields

## Example Coverage

The examples cover:
1. **Standard NDA**: Typical bilateral NDA with standard terms
2. **Unilateral NDA**: One-way confidentiality agreement
3. **Complex NDA**: NDA with detailed definitions and multiple parties

## Common Pitfalls

- Ensure party names are complete and accurate
- Distinguish between different types of terms (duration vs. survival period)
- Capture all key obligations, not just confidentiality
- Watch for governing law variations (state vs. country)
- Handle optional fields appropriately - omit if not present
