# Audit Report Extractor Examples

This directory contains examples for the Audit Report Extractor agent template. The agent extracts data from audit reports, auditor opinions, and assurance reports.

## Expected Output Fields

The JSON output should include the following sections:

### Report Metadata
- `document_type`: Type of audit report
- `report_type`: Specific report category (financial_audit, internal_control, soc, etc.)
- `report_date`: Date of the audit report

### Auditor Information
- `firm_name`: Name of the audit firm
- `firm_location`: City and state/country of the firm
- `pcaob_registered`: Whether firm is PCAOB registered
- `partner_name`: Engagement partner name (if disclosed)
- `auditor_id`: PCAOB firm ID (if applicable)

### Client Information
- `company_name`: Name of the audited entity
- `fiscal_year_end`: End date of the fiscal year audited
- `public_company`: Whether the company is publicly traded
- `sec_filer`: Whether the company files with the SEC

### Opinion Details
- `opinion_type`: Unqualified, Qualified, Adverse, or Disclaimer
- `opinion_date`: Date the opinion was issued
- `going_concern`: Whether a going concern emphasis exists
- `opinion_text`: Key language from the opinion

### Key Audit Matters / Critical Audit Matters
- `matter_title`: Title of the KAM/CAM
- `description`: Description of the matter
- `audit_response`: How the auditor addressed the matter

### Internal Control Opinion (if included)
- `opinion_type`: Opinion on internal controls
- `material_weakness`: Whether material weaknesses were identified
- `significant_deficiencies`: Whether significant deficiencies were identified

## Opinion Types Explained

- **Unqualified (Clean)**: Financial statements are fairly presented
- **Qualified**: Except for specific matter, statements are fair
- **Adverse**: Statements are NOT fairly presented
- **Disclaimer**: Auditor cannot express an opinion

## Example Coverage

The examples cover:
1. **001 - Clean audit opinion**: Standard unqualified opinion with no issues
2. **002 - Qualified opinion with going concern**: Opinion with qualification and going concern emphasis

## Formatting Guidelines

- Dates: ISO 8601 format (YYYY-MM-DD)
- Boolean fields: true/false (not "Yes"/"No")
- Preserve exact opinion language when extracting
