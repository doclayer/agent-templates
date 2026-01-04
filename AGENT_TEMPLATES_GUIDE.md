# Agent Templates Guide

This guide explains how to use and contribute to Doclayer's public agent templates, with a focus on document intelligence tasks.

## Pricing Model

Doclayer's pricing is based on **tokens + margin**, not instances or hardware resources. This means:

- **Token-based pricing**: You pay for the actual tokens processed (input + output)
- **Margin**: A small percentage markup on the underlying model costs
- **No instance costs**: Templates run on Doclayer's infrastructure with automatic scaling

### Cost Controls

Templates include optional cost guardrails in their `limits` section:

```yaml
limits:
  max_tokens_per_run: 50000
  max_llm_calls_per_run: 20
  # Optional cost guidance (advisory only)
  max_cost_per_run_usd: 2.50
  notify_at_cost_usd: 2.00
```

- `max_cost_per_run_usd`: Suggested maximum cost per execution (advisory)
- `notify_at_cost_usd`: Cost threshold for notifications (advisory)

The platform enforces these limits, but they're primarily for planning and monitoring purposes.

## Example Data for Document Intelligence

Good examples are crucial for document intelligence agents. Each template includes an `examples/` directory with:

### Directory Structure
```
examples/
├── schema.json          # JSON Schema defining expected output
├── README.md            # Field descriptions and formatting rules
├── 001/
│   ├── input.txt        # Document text or description
│   ├── output.json      # Expected structured output
│   └── notes.md         # Why this example exists
└── 002/
    └── ...
```

### Creating Good Examples

#### 1. Coverage Cases
Include at least these scenarios:
- **Typical document**: Clean, well-formatted example
- **Format variant**: Different layout or locale
- **Edge case**: Missing fields, typos, partial OCR
- **Noisy scan**: Low quality, skewed, or blurry
- **Multilingual** (if relevant): Non-English documents

#### 2. Input Formats
- Use `.txt` for plain text documents
- For PDFs/images, include both binary file and extracted `.txt`
- Keep inputs realistic but anonymized (redact PII)

#### 3. Output Formatting
- **Dates**: Use ISO 8601 format (`2025-03-15`)
- **Currency**: Include symbols (`$2,500.00`, `€1,250.50`)
- **Numbers**: Normalize to standard format
- **Addresses**: Complete strings when possible
- **Optional fields**: Omit if not present in document

#### 4. JSON Schema
Define expected fields with proper types:

```json
{
  "type": "object",
  "required": ["field1", "field2"],
  "properties": {
    "field1": {"type": "string"},
    "field2": {"type": "string", "format": "date"},
    "optional_field": {"type": "string"}
  },
  "additionalProperties": false
}
```

#### 5. Common Pitfalls
- **Inconsistent formatting**: Ensure all examples follow the same output schema
- **PII exposure**: Redact personal information, use synthetic data
- **Over-fitting**: Don't make examples too similar to each other
- **Missing edge cases**: Include realistic document variations
- **Schema violations**: Ensure outputs match the defined schema

### Example Checklist
- [ ] Schema defines all expected fields with correct types
- [ ] README explains each field and formatting rules
- [ ] Examples cover typical, variant, edge, and noisy cases
- [ ] Outputs are realistic but anonymized
- [ ] Notes explain why each example exists
- [ ] JSON validates against schema

## Contributing Templates

### Manifest Requirements
- Remove `runtime` section (hardware is platform-managed)
- Add `examples_path: ./examples` to `spec`
- Include optional cost guardrails in `limits`
- Keep instructions clear and specific

### Testing
- Run `python build_index.py` to verify template integrity
- Test examples load correctly in tooling
- Validate JSON outputs against schemas

## Best Practices

1. **Start simple**: Begin with 2-3 core examples, expand as needed
2. **Iterate**: Use real document variations to improve accuracy
3. **Document**: Explain edge cases and formatting decisions in README
4. **Anonymize**: Remove or redact any personal/sensitive information
5. **Validate**: Ensure all outputs conform to the defined schema

For questions or contributions, refer to the main project documentation.
