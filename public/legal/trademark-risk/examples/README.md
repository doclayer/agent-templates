# Trademark Risk Assessment Examples

This directory contains examples for the Trademark Risk Assessment agent template. The agent assesses likelihood of confusion between trademarks and evaluates trademark infringement risks.

## Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document_type` | string | No | Type of trademark document analyzed |
| `analysis_date` | string | No | Date of the analysis |
| `proposed_mark` | object | Yes | Details of the proposed trademark |
| `proposed_mark.name` | string | Yes | The proposed trademark name |
| `proposed_mark.type` | string | No | Type (word, design, combined, etc.) |
| `proposed_mark.goods_services` | array | No | Associated goods or services |
| `proposed_mark.nice_classes` | array | No | Nice Classification classes |
| `proposed_mark.applicant` | string | No | Party seeking to use the mark |
| `conflicting_marks` | array | No | List of potentially conflicting marks |
| `similarity_analysis` | object | No | Detailed similarity analysis |
| `likelihood_of_confusion` | object | Yes | Likelihood of confusion assessment |
| `likelihood_of_confusion.overall_risk` | string | Yes | Overall LOC rating |
| `likelihood_of_confusion.dupont_factors` | array | No | Analysis under DuPont factors |
| `market_analysis` | object | No | Market and commercial context |
| `risk_factors` | array | No | Identified risk factors |
| `overall_risk_level` | string | Yes | Overall trademark risk assessment |
| `recommendations` | array | No | Recommended actions |
| `legal_opinion` | string | No | Summary legal opinion |

## Mark Types

| Type | Description |
|------|-------------|
| `word` | Standard character word mark |
| `design` | Design/logo mark only |
| `combined` | Word and design elements |
| `sound` | Sound mark |
| `color` | Color mark |
| `3d` | Three-dimensional mark |

## Similarity Scores

| Score | Description |
|-------|-------------|
| `low` | Minimal similarity between marks |
| `moderate` | Some similarity but distinguishable |
| `high` | Substantial similarity, confusion likely |
| `identical` | Marks are the same or nearly identical |

## Risk Levels

| Level | Description |
|-------|-------------|
| `low` | Minimal risk, proceed with normal caution |
| `moderate` | Notable risk, additional clearance recommended |
| `high` | Significant risk, registration/use problematic |
| `critical` | Severe risk, do not proceed without modification |

## DuPont Factors

The 13 DuPont factors for likelihood of confusion analysis:

1. Similarity of marks (appearance, sound, meaning)
2. Similarity of goods/services
3. Similarity of trade channels
4. Conditions of purchase (buyer care)
5. Strength/fame of prior mark
6. Number of similar marks in use
7. Actual confusion evidence
8. Length of concurrent use without confusion
9. Variety of goods on which mark is used
10. Market interface between applicant and owner
11. Right to exclude others from use
12. Extent of potential confusion
13. Any other relevant factors

## Mark Status Values

| Status | Description |
|--------|-------------|
| `registered` | Active federal registration |
| `pending` | Application filed, awaiting examination |
| `abandoned` | Application abandoned |
| `cancelled` | Registration cancelled |
| `expired` | Registration expired, not renewed |

## Example Coverage

| Example | Description |
|---------|-------------|
| 001 | Technology software mark (STREAMFLOW) with high similarity to registered mark in crowded field |
| 002 | Consumer beverage mark (GOLDEN SUNRISE) incorporating famous mark with common law conflicts (edge case) |

## Nice Classification Reference

Common classes for trademark analysis:
- Class 9: Computer software, electronics
- Class 25: Clothing, footwear
- Class 32: Beverages (non-alcoholic)
- Class 35: Advertising, business services
- Class 42: Software as a service, technology services

## Formatting Guidelines

- All dates in ISO 8601 format (YYYY-MM-DD)
- Registration numbers preserve original format with punctuation
- Nice classes include class number and description
- DuPont factor analysis indicates direction (confusion/no_confusion/neutral)
- Recommendations should be actionable and prioritized
- Legal opinion provides concise summary suitable for client communication
