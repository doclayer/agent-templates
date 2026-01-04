# Contributing to Doclayer Agent Templates

Thank you for your interest in contributing to Doclayer's agent template library! This guide explains how to create, improve, and submit templates.

## Getting Started

1. **Fork** the repository
2. **Clone** your fork locally
3. **Create a branch** for your changes: `git checkout -b add-template-<category>-<name>`

## Template Requirements

### Directory Structure

Create your template in `public/<category>/<template-name>/`:

```
public/
└── <category>/
    └── <template-name>/
        ├── manifest.yml      # Required: Template configuration
        ├── README.md         # Required: Usage documentation
        └── examples/         # Required: Test cases
            ├── schema.json   # Required: JSON Schema for output
            ├── README.md     # Required: Field descriptions
            ├── 001/          # Required: At least 2 examples
            │   ├── input.txt
            │   ├── output.json
            │   └── notes.md  # Optional: Why this example exists
            └── 002/
                ├── input.txt
                └── output.json
```

### Naming Conventions

- **Category**: Use existing categories when possible (contracts, finance, healthcare, etc.)
- **Template name**: Lowercase with hyphens (e.g., `invoice-summary`, `nda-compliance-check`)
- **Metadata name**: Format as `category.template-name` (e.g., `contracts.nda`, `finance.invoice-summary`)

### Manifest Requirements

Your `manifest.yml` must include:

```yaml
apiVersion: agent.doclayer.ai/v1
kind: Agent
metadata:
  name: category.template-name
  displayName: Human Readable Name
  version: "1.0.0"  # Use semantic versioning
  description: >
    Clear description of what this template extracts/processes.
    Include document types supported and key use cases.
  tags:
    - tag1
    - tag2
    - tag3
    - tag4  # 4-6 relevant tags for discoverability
  category: category-name

spec:
  framework: tinyagent
  model_id: gemini-2.5-flash  # or appropriate model
  extraction_mode: text  # or 'vision' for image-based
  examples_path: ./examples

  instructions: |
    Detailed instructions for the AI agent. This should be at least
    10-20 lines explaining:

    - What document types this template handles
    - Key fields to extract and their formats
    - Edge cases and how to handle them
    - Output formatting requirements (dates, currency, etc.)
    - Validation rules and constraints

  tools:
    - name: langextract_tool
      module: langextract
      description: Structured extraction tool

  capabilities:
    - structured_extraction
    - field_validation

  limits:
    max_tokens_per_run: 50000
    max_llm_calls_per_run: 20
    max_cost_per_run_usd: 2.50  # Adjust based on complexity

  integration:
    output_format: json
```

### Instruction Quality

Instructions must be **comprehensive** (minimum 10 lines). Include:

- Document types and variations supported
- Field-by-field extraction guidance
- Date/currency/number formatting rules
- How to handle missing or ambiguous data
- Edge cases (poor OCR, partial documents, multiple languages)

**Bad example** (too brief):
```yaml
instructions: Extract invoice total, due date, and vendor name.
```

**Good example**:
```yaml
instructions: |
  Extract key fields from invoice documents including PDF scans and digital invoices.

  ## Required Fields
  - invoice_number: Alphanumeric identifier, preserve exact formatting
  - invoice_date: ISO 8601 format (YYYY-MM-DD)
  - due_date: ISO 8601 format, calculate from terms if not explicit
  - vendor_name: Full legal entity name
  - total_amount: Numeric with 2 decimal places, include currency symbol

  ## Optional Fields
  - line_items: Array of {description, quantity, unit_price, amount}
  - tax_amount: Extracted or calculated from subtotal/total difference
  - po_number: Purchase order reference if present

  ## Formatting Rules
  - Dates: Always YYYY-MM-DD format
  - Currency: Include symbol ($, EUR, GBP), use comma for thousands
  - Addresses: Single string, preserve line breaks as ", "

  ## Edge Cases
  - Missing due date: Use invoice_date + 30 days as default
  - Multiple currencies: Extract as shown, note in metadata
  - Poor OCR quality: Mark low-confidence fields in extraction_notes
```

### Examples Requirements

Include **at least 2 examples** covering:

1. **Typical document**: Clean, well-formatted, all fields present
2. **Variant**: Different layout, format, or locale
3. **Edge case** (recommended): Missing fields, OCR noise, or unusual format

Each example must have:
- `input.txt`: Document text or description
- `output.json`: Expected structured output matching schema
- `notes.md` (optional): Explanation of why this example exists

### Schema Requirements

Your `examples/schema.json` must define all output fields:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["field1", "field2"],
  "properties": {
    "field1": {
      "type": "string",
      "description": "Description of this field"
    },
    "field2": {
      "type": "string",
      "format": "date",
      "description": "Date in ISO 8601 format"
    },
    "optional_field": {
      "type": "number",
      "description": "Optional numeric field"
    }
  },
  "additionalProperties": false
}
```

### README Requirements

Your template's `README.md` should include:

```markdown
# Template Display Name

Brief description of what this template does.

## Supported Documents

- Document type 1
- Document type 2

## Extracted Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| field1 | string | Yes | Description |
| field2 | date | Yes | ISO 8601 format |

## Usage

\`\`\`bash
doclayer extract --template category.template-name document.pdf
\`\`\`

## Examples

See the `examples/` directory for sample inputs and expected outputs.
```

## Validation

Before submitting, validate your template:

```bash
# Build the index (validates manifest structure)
python build_index.py

# Verify your template appears in index.json
grep "your-template-name" index.json

# Validate JSON outputs against schema
python -c "
import json
from jsonschema import validate

with open('examples/schema.json') as f:
    schema = json.load(f)
with open('examples/001/output.json') as f:
    output = json.load(f)
validate(output, schema)
print('Valid!')
"
```

## Quality Checklist

Before submitting your PR, verify:

- [ ] `manifest.yml` includes all required fields
- [ ] `metadata.name` follows `category.template-name` format
- [ ] `metadata.version` uses semantic versioning (e.g., `1.0.0`)
- [ ] Instructions are comprehensive (10+ lines with formatting rules)
- [ ] 4-6 relevant tags for discoverability
- [ ] At least 2 examples with input/output pairs
- [ ] `examples/schema.json` defines all output fields
- [ ] `examples/README.md` documents field descriptions
- [ ] All example outputs validate against schema
- [ ] PII in examples is anonymized/synthetic
- [ ] `python build_index.py` runs without errors

## Submitting

1. **Commit** your changes with a descriptive message:
   ```bash
   git add public/<category>/<template-name>/
   git commit -m "feat(templates): Add <category>.<template-name> template"
   ```

2. **Push** to your fork:
   ```bash
   git push origin add-template-<category>-<name>
   ```

3. **Open a Pull Request** with:
   - Template name and category
   - Brief description of use case
   - Any special considerations or limitations

## Improving Existing Templates

To improve an existing template:

1. **Open an issue** first to discuss the change
2. Follow the same PR process as adding a new template
3. Bump the version number (patch for fixes, minor for new fields)
4. Update examples if output schema changes

## Categories

Use existing categories when possible:

| Category | Description |
|----------|-------------|
| `compliance` | AML, KYC, SOX, ISO, privacy checks |
| `contracts` | NDAs, MSAs, SLAs, employment, leases |
| `finance` | Invoices, statements, cap tables, expenses |
| `healthcare` | Lab results, prescriptions, insurance forms |
| `hr` | CVs, offer letters, policies, leave tracking |
| `identity` | Passports, driver licenses, national IDs |
| `legal` | Case law, clauses, due diligence, trademarks |
| `lending` | Mortgage forms, bank statements, credit reports |
| `logistics` | Waybills, bills of lading, customs, shipping |
| `marketing` | Blog outlines, social posts, SEO, brand |
| `ops` | Incident reports, runbooks, SLO tracking |
| `research` | Paper digests, citations, dataset cards |
| `sales` | QBR slides, RFP compliance, churn analysis |
| `tax` | 1040, W2, 1099, VAT, international tax forms |

To propose a new category, open an issue for discussion first.

## Questions?

- Check the [Agent Templates Guide](AGENT_TEMPLATES_GUIDE.md) for detailed documentation
- Open an issue for questions or suggestions
- Review existing templates for examples of good patterns
