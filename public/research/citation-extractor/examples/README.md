# Citation Extractor Examples

This directory contains examples for the Citation Extractor agent template. The agent extracts and normalizes bibliographic references from academic documents, handling multiple citation formats.

## Expected Output Fields

### Per Citation

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `authors` | array[string] | Yes | Authors in "LastName, FirstInitial." format |
| `year` | string | Yes | Publication year (ISO 8601) |
| `title` | string | Yes | Full title without trailing period |
| `journal` | string | No | Journal name for articles |
| `conference` | string | No | Conference name for proceedings |
| `book_title` | string | No | Book title for chapters |
| `publisher` | string | No | Publisher name |
| `volume` | string | No | Volume number |
| `issue` | string | No | Issue number |
| `pages` | string | No | Page range (e.g., "123-145") |
| `doi` | string | No | DOI without URL prefix |
| `url` | string | No | URL for web resources |
| `access_date` | string | No | Date accessed (ISO 8601) |
| `arxiv_id` | string | No | ArXiv identifier |
| `isbn` | string | No | ISBN for books |
| `edition` | string | No | Edition number |
| `editors` | array[string] | No | Editors for edited volumes |
| `citation_type` | enum | Yes | Type of work (see below) |
| `original_format` | enum | No | Detected citation style |

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `citations` | array | Yes | Array of citation objects |
| `total_citations` | integer | Yes | Count of extracted citations |
| `format_distribution` | object | No | Citation format statistics |

## Citation Types

- `journal_article`: Peer-reviewed journal articles
- `book`: Complete books
- `book_chapter`: Chapters in edited volumes
- `conference_paper`: Conference proceedings
- `thesis`: PhD/Masters dissertations
- `web_resource`: Websites and online content
- `preprint`: ArXiv, bioRxiv, etc.
- `patent`: Patent documents
- `technical_report`: Technical reports
- `dataset`: Dataset citations
- `software`: Software citations

## Supported Citation Formats

| Format | Example Pattern |
|--------|-----------------|
| APA | Author, A. A. (Year). Title. *Journal*, *Volume*(Issue), pages. |
| MLA | Author. "Title." *Journal*, vol. X, no. Y, Year, pp. X-Y. |
| Chicago | Author. "Title." *Journal* Volume, no. Issue (Year): pages. |
| IEEE | [#] A. Author, "Title," *Journal*, vol. X, no. Y, pp. X-Y, Year. |
| Harvard | Author (Year) Title, *Journal*, Volume(Issue), pp. X-Y. |
| Vancouver | Author. Title. Journal. Year;Volume(Issue):pages. |

## Example Coverage

1. **001/**: Mixed APA-style reference list from a typical academic paper
2. **002/**: Edge cases including IEEE format, incomplete citations, and non-standard sources

## Formatting Guidelines

- **Authors**: Normalize to "LastName, F." format
- **Dates**: ISO 8601 (YYYY or YYYY-MM-DD)
- **DOI**: Without "https://doi.org/" prefix
- **Pages**: Use en-dash or hyphen (123-145)
- **Titles**: Remove trailing periods and quotation marks

## Common Pitfalls

- Do not include the citation number [1] in author field
- Handle "et al." by extracting only listed authors
- Preserve special characters in titles
- Distinguish between edited books and authored books
- Handle in-press or forthcoming publications
