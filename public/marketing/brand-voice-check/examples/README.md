# Brand Voice Check Examples

This directory contains example inputs and outputs for the Brand Voice Consistency agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `content_type` | string | Type of content analyzed (email, social post, landing page) |
| `brand` | string | Name of the brand being evaluated |
| `analysis_date` | string | ISO 8601 timestamp of when analysis was performed |
| `consistency_score` | string | Overall brand alignment score (e.g., "78/100") |
| `tone_adherence` | string | Description of tone alignment to guidelines |
| `voice_attributes` | object | Breakdown scores for individual characteristics |
| `positives` | array | Elements that align well with brand guidelines |
| `issues` | array | Specific deviations from brand guidelines |
| `issue_count` | integer | Total number of issues identified |
| `severity` | string | Overall severity (minor, moderate, significant) |
| `recommendations` | array | Actionable suggestions for improvement |
| `readability_score` | string | Grade level or readability metric |
| `document_type` | string | "brand_voice_audit" or "content_voice_review" |

## Example Directories

### 001 - Email Campaign Audit
Analysis of a product launch email campaign, demonstrating scoring for professional brand voice with moderate adherence issues.

### 002 - Social Media Review
Review of social media posts across platforms, showing voice attribute breakdown and platform-specific recommendations.

## Usage

Each example directory contains:
- `input.txt` - Content to analyze with brand guidelines context
- `output.json` - Structured analysis results
