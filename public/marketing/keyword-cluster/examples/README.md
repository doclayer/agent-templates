# Keyword Cluster Generator Examples

This directory contains example inputs and outputs for the Keyword Cluster Generator agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `clusters` | array | Array of keyword groupings |
| `clusters[].name` | string | Descriptive name for the topical cluster |
| `clusters[].keywords` | array | Keywords belonging to this cluster |
| `clusters[].intent` | string | Search intent (informational, commercial, transactional, navigational) |
| `clusters[].volume` | integer | Aggregate search volume for the cluster |
| `clusters[].difficulty_avg` | integer | Average keyword difficulty (0-100) |
| `total_keywords` | integer | Total count of keywords processed |
| `total_clusters` | integer | Number of clusters generated |
| `primary_cluster` | string | Name of highest priority cluster |
| `pillar_opportunities` | array | Suggested pillar content topics |
| `cannibalization_risks` | array | Keywords appearing in multiple clusters |
| `source` | string | SEO tool or data source if identified |
| `analysis_date` | string | ISO 8601 timestamp of analysis |
| `document_type` | string | Always "keyword_cluster_analysis" |

## Example Directories

### 001 - SaaS Product Keywords
Keyword clustering for a project management software company, demonstrating intent classification and pillar content identification.

### 002 - E-commerce Category Keywords
Clustering for an outdoor gear retailer, showing commercial and transactional intent groupings with product category mapping.

## Usage

Each example directory contains:
- `input.txt` - Raw keyword list or SEO tool export
- `output.json` - Structured cluster analysis
