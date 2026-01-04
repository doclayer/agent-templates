# Paper Digest Examples

This directory contains examples for the Paper Digest agent template. The agent generates comprehensive 200-word summaries of academic papers, extracting key metadata and insights.

## Expected Output Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | Yes | The exact title of the academic paper |
| `authors` | array[string] | Yes | List of all authors in publication order |
| `publication_date` | string (ISO 8601) | Yes | Publication date (YYYY-MM-DD or YYYY) |
| `venue` | string | No | Journal, conference, or publication venue name |
| `venue_type` | enum | No | Type: journal, conference, preprint, workshop, technical_report, thesis |
| `doi` | string | No | Digital Object Identifier if available |
| `arxiv_id` | string | No | ArXiv identifier (e.g., 2301.00001) |
| `abstract` | string | Yes | Summarized core contribution (1-2 sentences) |
| `methodology` | array[string] | No | Key techniques, algorithms, or approaches |
| `results` | string | No | Primary findings with quantitative metrics |
| `impact` | string | No | Significance to the field |
| `citation_count` | integer | No | Number of citations if available |
| `key_contributions` | array[string] | No | 3-5 main contributions |
| `keywords` | array[string] | No | Key terms or topics |
| `research_field` | string | No | Primary research discipline |
| `document_type` | enum | Yes | Classification of source document |

## Formatting Guidelines

- **Dates**: Always use ISO 8601 format (YYYY-MM-DD preferred, YYYY acceptable)
- **Authors**: List in publication order; for digests, use "et al." for 4+ authors
- **DOI**: Include without URL prefix (e.g., "10.1000/example" not "https://doi.org/...")
- **Methodology**: List as discrete techniques, not prose
- **Results**: Include specific metrics where available (e.g., "92.5% accuracy")

## Example Coverage

1. **001/**: Typical machine learning conference paper with methodology and results
2. **002/**: Preprint/arXiv paper with incomplete metadata (edge case)

## Document Types Supported

- Peer-reviewed journal articles
- Conference proceedings
- ArXiv preprints
- Technical reports
- Thesis dissertations

## Common Pitfalls

- Do not include URL in DOI field
- Ensure authors array contains individual names, not comma-separated string
- Use ISO 8601 dates, not "January 2024" or "Jan 2024"
- Distinguish between venue (where published) and research_field (topic area)
