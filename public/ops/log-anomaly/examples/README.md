# Log Anomaly Detector Examples

This directory contains example inputs and outputs for the Log Anomaly Detector agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `anomaly_detected` | string | Whether an anomaly was found ("true" or "false") |
| `anomaly_type` | string | Classification of the anomaly (e.g., "Database Connection Failure", "Latency Spike") |
| `severity` | string | Severity level ("Critical", "Warning", "Info") |
| `start_time` | string | Timestamp when anomaly began |
| `end_time` | string | Timestamp when anomaly ended |
| `duration` | string | Human-readable duration of the anomaly |
| `error_count` | string | Number of errors during the anomaly period |
| `affected_services` | string | Services or components impacted |
| `root_cause` | string | Identified cause of the anomaly |
| `resolution` | string | How the anomaly was resolved |
| `normal_latency` | string | Baseline latency range for comparison |
| `anomaly_latency` | string | Latency observed during the anomaly |
| `affected_requests` | string | Number of requests impacted |
| `gateway_timeout` | string | Count of gateway timeout errors |
| `endpoint` | string | API endpoint affected |
| `document_type` | string | "log_anomaly_report" |

## Example Directories

### 001 - Database Connection Failure (Critical)
Application logs showing database connection pool exhaustion with circuit breaker activation and recovery.

### 002 - Latency Spike (Warning)
NGINX access logs showing latency anomalies with some requests timing out, indicating a potential backend issue.

## Usage

Each example directory contains:
- `input.txt` - Log file or log excerpt to analyze
- `output.json` - Structured anomaly detection results with severity classification
