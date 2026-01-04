# Blog Outline Examples

This directory contains example inputs and outputs for the Blog Outline agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `topic` | string | The main subject or title of the blog post |
| `target_audience` | array | List of reader personas the content targets |
| `tone` | string | Writing style (informative, conversational, technical, persuasive) |
| `structure` | array | Ordered list of sections comprising the outline |
| `key_points` | array | Main arguments or talking points for each section |
| `call_to_action` | array | Desired reader actions after consuming the content |
| `estimated_word_count` | integer | Suggested article length in words |
| `seo_keywords` | array | Primary and secondary keywords to incorporate |
| `document_type` | string | Always "blog_outline" for this template |
| `created_at` | string | ISO 8601 timestamp of outline creation |

## Example Directories

### 001 - Technology Blog Post
A typical technology-focused blog outline targeting software developers, demonstrating standard structure with multiple sections and technical key points.

### 002 - Marketing Strategy Post
A marketing-focused blog outline for business professionals, showing a different tone and structure suitable for thought leadership content.

## Usage

Each example directory contains:
- `input.txt` - Raw input document to process
- `output.json` - Expected structured output
