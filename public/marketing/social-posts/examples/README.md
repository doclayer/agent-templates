# Social Posts Examples

This directory contains example inputs and outputs for the Social Posts agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `article_title` | string | Title of the source article or content |
| `article_url` | string | URL to the original content |
| `article_summary` | string | Brief summary of the source material |
| `posts` | array | Array of 5 post variations |
| `posts[].number` | integer | Post number (1-5) |
| `posts[].text` | string | Full post content with line breaks |
| `posts[].type` | string | Post approach category |
| `posts[].hashtags` | array | Relevant hashtags (3-5) |
| `posts[].character_count` | integer | Length of post text |
| `posts[].estimated_engagement` | string | Predicted engagement (high, medium, low) |
| `key_stats` | array | Notable statistics from the article |
| `target_audience` | string | Intended reader profile |
| `best_posting_times` | array | Recommended posting windows |
| `generated_at` | string | ISO 8601 timestamp |
| `document_type` | string | Always "social_post_variations" |

## Post Types

| Type | Description |
|------|-------------|
| `hook_stats` | Opens with compelling statistics to capture attention |
| `thought_leadership` | Opinion or industry insight positioning |
| `listicle` | Numbered or bulleted format for easy consumption |
| `case_study` | Story-driven with specific examples |
| `question` | Engagement-focused with opening question |

## Example Directories

### 001 - B2B Technology Article
LinkedIn posts promoting a technical article about API security, demonstrating professional tone with statistics and thought leadership angles.

### 002 - Company Announcement
Posts for a product launch announcement, showing celebration tone balanced with value propositions.

## Usage

Each example directory contains:
- `input.txt` - Source article or content to transform
- `output.json` - Generated post variations
