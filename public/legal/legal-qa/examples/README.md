# Legal Q&A Examples

This directory contains examples for the Legal Q&A agent template. The agent answers legal questions using uploaded statutes and case law, extracting key information from legal documents.

## Expected Output Fields

The JSON output should include the following fields:

- `case_name`: Name of the legal case (string)
- `year`: Year of the case (string)
- `court_holding`: The court's main holding or decision (string)
- `plaintiff_argument`: The plaintiff's main argument (string, optional)
- `contract_section`: Relevant contract section mentioned (string, optional)
- `document_type`: Type of legal document (string, optional)

## Formatting Guidelines

- Extract case names exactly as they appear
- Include year in quotes as string
- Capture the core holding concisely
- Include relevant arguments and contract references when present

## Example Coverage

The examples cover:
1. **Case law analysis**: Standard case citation and analysis
2. **Statutory interpretation**: Legal statute analysis
3. **Contract interpretation**: Contract clause analysis

## Common Pitfalls

- Ensure case names are complete and accurate
- Capture the essential holding without unnecessary detail
- Distinguish between different types of legal documents
- Handle complex legal language appropriately
