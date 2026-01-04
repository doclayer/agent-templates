# Playbook Drafter Examples

This directory contains example inputs and outputs for the Playbook Drafter agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `service_name` | string | Name of the service being documented |
| `owner_team` | string | Team responsible for the service |
| `oncall_rotation` | string | PagerDuty or on-call rotation name |
| `dependencies` | string | Services and systems the service depends on |
| `primary_slo` | string | Main service level objective |
| `common_issues` | string | Frequently occurring problems |
| `restart_command` | string | Command to restart the service |
| `failover_procedure` | string | Steps to failover to backup |
| `escalation_contact` | string | Email or contact for escalation |
| `tech_stack` | string | Technologies used by the service |
| `criticality` | string | Business criticality level (P0-P4) |
| `health_check` | string | Health check endpoints |
| `key_alerts` | string | Important monitoring alerts |
| `runbooks_url` | string | Link to existing runbooks |
| `document_type` | string | "playbook_draft" |

## Example Directories

### 001 - Payment Gateway Playbook
Comprehensive service documentation for a payment gateway with dependencies, SLOs, common issues, and recovery procedures.

### 002 - Authentication Service Playbook
Simpler service documentation for a user authentication service with health checks, alerts, and runbook references.

## Usage

Each example directory contains:
- `input.txt` - Service documentation or architectural notes
- `output.json` - Structured playbook skeleton with key incident response information
