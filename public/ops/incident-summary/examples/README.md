# Incident Summary Examples

This directory contains example inputs and outputs for the Incident Summary agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `incident_id` | string | Unique identifier for the incident |
| `severity` | string | Classification (P1/Critical, P2/High, P3/Medium, P4/Low) |
| `title` | string | Brief description of the incident |
| `start_time` | string | ISO 8601 timestamp when incident was detected |
| `end_time` | string | ISO 8601 timestamp when incident was resolved |
| `duration` | string | Human-readable duration (e.g., "2h 15m") |
| `affected_services` | array | Systems or services impacted |
| `root_cause` | string | Technical description of the cause |
| `impact` | object | Business and user impact details |
| `impact.users_affected` | integer | Number of users impacted |
| `impact.revenue_loss` | string | Estimated financial impact |
| `impact.description` | string | Narrative impact description |
| `timeline` | array | Chronological events with timestamps |
| `timeline[].time` | string | ISO 8601 timestamp |
| `timeline[].event` | string | Description of what happened |
| `timeline[].actor` | string | Person or system responsible |
| `participants` | array | People involved with their roles |
| `actions_taken` | array | Steps performed during response |
| `resolution` | string | How the incident was resolved |
| `follow_up_items` | array | Post-incident action items |
| `document_type` | string | "incident_report" or "slack_incident_log" |

## Example Directories

### 001 - Database Outage (P1)
Critical incident involving database connection pool exhaustion affecting payment processing, demonstrating full timeline extraction from Slack.

### 002 - API Degradation (P2)
High-severity incident with gradual performance degradation, showing different incident pattern with multiple contributing factors.

## Usage

Each example directory contains:
- `input.txt` - Slack export or incident log to analyze
- `output.json` - Structured incident summary
