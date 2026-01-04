# Doclayer Agent Templates

Pre-built AI agent templates for document intelligence tasks. This registry contains 110+ templates covering contracts, finance, healthcare, identity, compliance, and more.

## Quick Start

```bash
# List available templates
doclayer templates list

# Use a template
doclayer extract --template contracts.nda document.pdf

# Via API
curl -X POST https://api.doclayer.io/v4/extract \
  -H "Authorization: Bearer $TOKEN" \
  -F "template=contracts.nda" \
  -F "file=@document.pdf"
```

## Directory Structure

```
agent-templates/
├── public/                    # Public templates (40+)
│   ├── compliance/            # AML, KYC, SOX, ISO gap analysis
│   ├── contracts/             # NDA, MSA, SLA, DPA, employment
│   ├── finance/               # Invoices, statements, cap tables
│   ├── healthcare/            # Lab results, prescriptions, insurance
│   ├── hr/                    # CV screening, offer letters, policies
│   ├── identity/              # Passports, driver licenses, national IDs
│   ├── legal/                 # Case law, clauses, due diligence
│   ├── lending/               # Mortgage forms, bank statements, credit
│   ├── logistics/             # Air waybills, bills of lading, customs
│   ├── marketing/             # Blog outlines, social posts, SEO
│   ├── ops/                   # Incident summaries, runbooks, SLOs
│   ├── research/              # Paper digests, citations, dataset cards
│   ├── sales/                 # QBR slides, RFP compliance, churn risk
│   └── tax/                   # 1040, W2, 1099, VAT forms
├── private/                   # Private/internal templates
│   └── engineering/           # Specialized extraction templates
├── index.json                 # Generated template index
├── build_index.py             # Index generator script
├── AGENT_TEMPLATES_GUIDE.md   # Detailed documentation
└── CONTRIBUTING.md            # Contribution guidelines
```

## Template Structure

Each template contains:

```
template-name/
├── manifest.yml      # Template configuration
├── README.md         # Usage documentation
└── examples/         # Test cases
    ├── schema.json   # Output JSON schema
    ├── README.md     # Field descriptions
    ├── 001/          # Example 1
    │   ├── input.txt
    │   └── output.json
    └── 002/          # Example 2
        └── ...
```

## Using Templates

### CLI
```bash
# Extract with default settings
doclayer extract --template finance.invoice-summary invoice.pdf

# With custom options
doclayer extract --template contracts.nda \
  --output json \
  --confidence-threshold 0.8 \
  contract.pdf
```

### Python SDK
```python
from doclayer import Client

client = Client()
result = client.extract(
    template="contracts.nda",
    file="contract.pdf"
)
print(result.data)
```

### API
```bash
curl -X POST https://api.doclayer.io/v4/extract \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: multipart/form-data" \
  -F "template=healthcare.lab-results" \
  -F "file=@lab_report.pdf"
```

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

**Quick steps:**

1. Fork the repository
2. Create your template in `public/<category>/<template-name>/`
3. Include: `manifest.yml`, `README.md`, and `examples/` (at least 2 test cases)
4. Run `python build_index.py` to validate
5. Submit a pull request

Templates are automatically validated by the `lint-templates` pre-commit hook.

## Building the Index

```bash
# Generate index.json for API/CLI caching
python build_index.py

# Validate templates without writing
python build_index.py --dry-run
```

## Documentation

- [Agent Templates Guide](AGENT_TEMPLATES_GUIDE.md) - Template configuration reference
- [Contributing Guide](CONTRIBUTING.md) - How to add or improve templates
- [API Reference](../docs/API_REFERENCE.md) - API endpoints
- [CLI Guide](../docs/09_CLI_SDK.md) - Command-line usage

## License

Templates are provided under the [Doclayer Software License](https://doclayer.ai/license). You are free to use and modify these templates for use with Doclayer.
