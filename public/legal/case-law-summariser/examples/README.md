# Case Law Summariser Examples

This directory contains examples for the Case Law Summariser agent template. The agent extracts and summarizes key information from court decisions, judicial opinions, and appellate rulings.

## Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `case_name` | string | Yes | Full case caption (e.g., "Smith v. Jones Corp.") |
| `court` | string | Yes | Full court name with jurisdiction and level |
| `case_number` | string | No | Docket or case number in standard format |
| `date_decided` | string | Yes | Decision date in ISO 8601 format (YYYY-MM-DD) |
| `holding` | string | Yes | The court's ultimate conclusion or ruling |
| `outcome` | string | No | Practical result (affirmed, reversed, remanded, etc.) |
| `reasoning` | string | No | Key legal reasoning supporting the holding |
| `citations` | array | No | Case and statutory citations in Bluebook format |
| `legal_issue` | string | No | Primary legal question(s) addressed |
| `procedural_posture` | string | No | How the case reached this court |
| `facts_summary` | string | No | Brief summary of material facts |
| `damages_awarded` | string | No | Any monetary damages or remedies awarded |
| `dissent_summary` | string | No | Summary of any dissenting opinions |
| `concurrence_summary` | string | No | Summary of any concurring opinions |
| `document_type` | string | Yes | Type of legal document |

## Citation Format

All citations should follow Bluebook format:
- Cases: `Case Name, Volume Reporter Page (Court Year)`
- Statutes: `Title U.S.C. Section` or state equivalent
- Regulations: `Volume C.F.R. Section`

Examples:
- `Williams v. Tech Inc., 45 F.3d 123 (9th Cir. 2020)`
- `42 U.S.C. 1983`
- `Cal. Bus. & Prof. Code 16600`

## Date Formatting

All dates must be in ISO 8601 format: `YYYY-MM-DD`

## Example Coverage

| Example | Description |
|---------|-------------|
| 001 | Standard trial court breach of contract decision |
| 002 | Appellate reversal with dissent (edge case with multiple opinions) |

## Document Types Supported

- `case_law` - Trial court opinions and orders
- `appellate_decision` - Appeals court decisions
- `supreme_court_opinion` - Highest court decisions
- `administrative_decision` - Agency adjudications
- `arbitration_award` - Arbitrator written decisions
