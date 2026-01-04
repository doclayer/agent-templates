# Salary Benchmark Examples

This directory contains example inputs and outputs for the Salary Benchmark agent template.

## Schema Fields

| Field | Type | Description |
|-------|------|-------------|
| `position` | string | Job title being benchmarked |
| `location` | string | Geographic location for market comparison |
| `industry` | string | Industry sector for benchmark data |
| `proposed_salary` | string | Salary amount being evaluated |
| `percentile_25` | string | 25th percentile market salary |
| `percentile_50` | string | 50th percentile (median) market salary |
| `percentile_75` | string | 75th percentile market salary |
| `percentile_90` | string | 90th percentile market salary |
| `proposed_percentile` | string | Where the proposed salary falls in market distribution |
| `recommendation` | string | Guidance on the salary offer |
| `data_source` | string | Source of market benchmark data |
| `employee_name` | string | Name of employee (for compensation reviews) |
| `current_role` | string | Current job title |
| `tenure` | string | Length of employment |
| `current_salary` | string | Existing salary amount |
| `current_percentile` | string | Current position in market distribution |
| `gap_to_median` | string | Difference from 50th percentile |
| `proposed_increase` | string | Percentage increase proposed |
| `new_salary` | string | Salary after proposed adjustment |
| `new_percentile` | string | Market position after adjustment |
| `effective_date` | string | When adjustment takes effect |
| `document_type` | string | "salary_benchmark" or "compensation_review" |

## Example Directories

### 001 - New Hire Salary Benchmark
Analysis of a proposed salary for a Senior Data Scientist position against market data, determining competitive positioning.

### 002 - Employee Compensation Review
Internal compensation review for an existing employee, comparing current salary to market and proposing an adjustment.

## Usage

Each example directory contains:
- `input.txt` - Salary benchmark analysis or compensation review document
- `output.json` - Structured salary benchmark data with percentile positioning
