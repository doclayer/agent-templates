# Payroll Variance Report Examples

This directory contains examples for the Payroll Variance Report agent template. The agent analyzes payroll data and highlights significant month-over-month changes (>10%).

## Expected Output Fields

The JSON output should include the following fields:

### Period Information
- `month`: Current reporting period
- `previous_month`: Previous comparison period
- `document_type`: Type of payroll document

### Summary Metrics
- `total_payroll`: Current period total payroll
- `previous_payroll`: Previous period total payroll
- `employee_count`: Current employee count
- `previous_employee_count`: Previous employee count
- `average_salary`: Average salary per employee
- `variance_amount`: Dollar change (+/-)
- `variance_percentage`: Percentage change (+/-)

### Variance Drivers
- `new_hires`: Number and description of new hires
- `terminations`: Number and description of departures
- `salary_increases`: Description of salary adjustments

### Department Breakdown
- `departments`: Array of department names with variances
- `[dept]_current`: Current period amount by department
- `[dept]_previous`: Previous period amount by department
- `[dept]_variance`: Variance amount and percentage
- `[dept]_reason`: Explanation for variance

## Variance Thresholds

The agent flags variances at these levels:
- **INFO**: 5-10% variance
- **WARNING**: 10-20% variance
- **ALERT**: >20% variance

## Formatting Guidelines

- Amounts: Currency symbol + comma separators ($125,000)
- Percentages: Include +/- sign (+13.6%, -5.2%)
- Employee counts: Integer format (25 employees)
- Periods: Month Year format (January 2025)

## Example Coverage

The examples cover:
1. **001 - Company-wide variance**: Overall payroll increase with new hires
2. **002 - Department breakdown**: Multi-department analysis with mixed variances

## Common Pitfalls

- Ensure variance percentages include direction (+/-)
- Calculate average salary correctly (total / count)
- Distinguish between headcount changes and rate changes
- Flag variances exceeding thresholds appropriately
