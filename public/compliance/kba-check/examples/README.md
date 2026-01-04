# KBA Check - Field Descriptions

This document describes the fields extracted by the KBA Check agent from Knowledge-Based Authentication verification documents.

## Customer Information

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `customer_name` | string | Yes | Full legal name of the person being verified |
| `customer_id` | string | No | Internal customer or account identifier |
| `date_of_birth` | date | No | Date of birth (ISO 8601: YYYY-MM-DD) |
| `ssn_last_four` | string | No | Last four digits of Social Security Number |

## Verification Session Metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `verification_date` | datetime | Yes | Date/time of verification (ISO 8601) |
| `verification_provider` | string | No | KBA service provider (e.g., LexisNexis, Experian) |
| `session_id` | string | No | Unique session identifier |
| `attempt_number` | integer | No | Which attempt for this customer (1, 2, 3, etc.) |
| `session_duration_seconds` | integer | No | Total session time in seconds |

## Question Details

Each question in the `questions` array contains:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `question_id` | string | Yes | Unique identifier for the question |
| `category` | enum | Yes | Question category (see categories below) |
| `question_text` | string | Yes | The actual question asked |
| `answer_provided` | string | No | Customer's answer |
| `correct_answer` | string | No | Expected answer (for review purposes) |
| `result` | enum | Yes | Result: `MATCH`, `NO_MATCH`, `PARTIAL_MATCH`, `TIMEOUT`, `NO_DATA`, `SKIPPED` |
| `data_source` | string | No | Source of verification data |
| `response_time_seconds` | integer | No | Time taken to answer |

### Question Categories

| Category | Description | Example Questions |
|----------|-------------|-------------------|
| `ADDRESS_HISTORY` | Previous addresses, ZIP codes, counties | "Which of these streets have you lived on?" |
| `FINANCIAL` | Bank accounts, loans, credit cards | "Which bank held your auto loan in 2019?" |
| `PROPERTY` | Real estate, vehicle registration | "What is the approximate value of your property?" |
| `EMPLOYMENT` | Job history, employers | "Which company were you employed by in 2018?" |
| `PERSONAL` | Family, associates, education | "What is your mother's middle name?" |
| `PUBLIC_RECORD` | Court records, liens, judgments | "In which county was your bankruptcy filed?" |

## Question Statistics

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `questions_total` | integer | Yes | Total questions asked |
| `questions_correct` | integer | Yes | Questions answered correctly |
| `questions_incorrect` | integer | No | Questions answered incorrectly |
| `questions_timeout` | integer | No | Questions that timed out |
| `questions_no_data` | integer | No | Questions with unavailable verification data |
| `pass_threshold` | integer | No | Minimum correct answers required to pass |

## Results and Scoring

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `overall_result` | enum | Yes | `PASS`, `FAIL`, `INCONCLUSIVE`, `TIMEOUT`, `ERROR` |
| `confidence_score` | number | No | Confidence as decimal (0.00-1.00) |
| `verification_sources` | array | No | Data sources used (Credit Bureau, DMV, etc.) |

## Risk Assessment

| Field | Type | Description |
|-------|------|-------------|
| `risk_indicators` | array | Risk indicators with type, description, and severity |
| `fraud_flags` | array | Specific fraud indicators detected |

### Common Risk Indicators

| Indicator | Description |
|-----------|-------------|
| `MULTIPLE_FAILED_ATTEMPTS` | Customer has failed KBA multiple times |
| `RAPID_RESPONSES` | Answers provided suspiciously quickly |
| `INCONSISTENT_DATA` | Information conflicts with other sources |
| `HIGH_RISK_LOCATION` | Attempt from unusual geographic location |
| `DEVICE_ANOMALY` | Suspicious device fingerprint or proxy detected |
| `VELOCITY_CHECK_FAILED` | Too many attempts in short time period |

## Session Information

| Field | Type | Description |
|-------|------|-------------|
| `ip_address` | string | IP address of verification attempt |
| `device_info` | string | Browser/device information |
| `geographic_location` | string | Location of the attempt |

## Actions and Recommendations

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `recommended_action` | enum | No | Suggested next step |
| `action_taken` | string | No | Actual action performed |
| `reviewer_notes` | string | No | Notes from manual review |

### Recommended Actions

| Action | Description |
|--------|-------------|
| `APPROVE` | Verification passed, proceed with process |
| `MANUAL_REVIEW` | Requires human review before proceeding |
| `ADDITIONAL_VERIFICATION` | Need additional verification (document, phone, etc.) |
| `REJECT` | Verification failed, do not proceed |
| `RETRY_ALLOWED` | Customer may attempt verification again |

## Pass/Fail Determination

Typical pass thresholds:
- **Standard**: 4 out of 5 questions correct (80%)
- **High Security**: 5 out of 5 questions correct (100%)
- **With Out-of-Wallet**: 3 out of 4 in-wallet + 1 out-of-wallet correct

Results interpretation:
- **PASS**: Met or exceeded pass threshold
- **FAIL**: Did not meet pass threshold
- **INCONCLUSIVE**: Insufficient data to make determination
- **TIMEOUT**: Session expired before completion
- **ERROR**: Technical error during verification
