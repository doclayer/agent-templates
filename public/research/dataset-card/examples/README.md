# Dataset Card Examples

This directory contains examples for the Dataset Card agent template. The agent creates dataset cards from metadata, including motivation, composition, usage, and bias considerations.

## Expected Output Fields

The JSON output should include the following fields:

- `dataset_name`: Name of the dataset (string)
- `motivation`: Purpose and motivation for creating the dataset (string)
- `composition`: Dataset composition details (object)
- `source`: Data source information (string, optional)
- `license`: License under which the dataset is distributed (string, optional)
- `usage`: Intended uses of the dataset (array of strings, optional)
- `bias_considerations`: Known biases or limitations (array of strings, optional)
- `document_type`: Type of document (string, optional)

## Formatting Guidelines

- Extract dataset names exactly as provided
- Capture composition details in structured format (classes, sizes, etc.)
- List usage scenarios as separate items
- Document bias considerations clearly
- Include license information when available

## Example Coverage

The examples cover:
1. **Computer vision dataset**: Image classification dataset with bias considerations
2. **Financial dataset**: Structured financial data with specific domain focus
3. **Research dataset**: Academic dataset with detailed metadata

## Common Pitfalls

- Ensure composition details are structured appropriately
- Capture all bias considerations mentioned
- Distinguish between different types of usage scenarios
- Handle missing optional fields gracefully
