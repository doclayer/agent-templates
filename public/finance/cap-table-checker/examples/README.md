# Cap Table Checker Examples

This directory contains examples for the Cap Table Checker agent template. The agent validates capitalization table data and flags rounding errors, option pool issues, and ownership discrepancies.

## Expected Output Fields

The JSON output should include the following fields:

### Share Counts
- `total_shares`: Total shares outstanding
- `fully_diluted_shares`: Total shares on fully diluted basis
- `common_shares`: Common shares outstanding
- `preferred_shares`: Preferred shares outstanding
- `option_pool`: Shares reserved for option pool
- `options_outstanding`: Options issued and outstanding
- `warrants`: Warrants outstanding

### Ownership Percentages
- `common_percentage`: Common shares as % of total
- `preferred_percentage`: Preferred shares as % of total
- `option_pool_percentage`: Option pool as % of fully diluted

### Stakeholder Details
- `founders`: Array of founder names with share counts
- `investors`: Array of investor names with share counts
- `employees`: Array of employee equity grants (optional)

### Validation Results
- `validation_status`: "PASS" or "FAIL"
- `validation_issues`: Array of identified issues
- `document_type`: Type of cap table document

## Formatting Guidelines

- Share counts: Integer with comma separators (1,000,000)
- Percentages: Include % symbol, 2 decimal places (15.25%)
- Currency: Symbol with comma separators ($10,000,000.00)
- Names: Preserve original capitalization

## Validation Rules Applied

1. **Sum Validation**: All share counts must sum to total outstanding
2. **Percentage Check**: Ownership percentages must sum to 100% (+/- 0.1%)
3. **Option Pool Range**: Typical range is 10-20% of fully diluted
4. **Rounding Tolerance**: Flag differences > 0.01% in calculations

## Example Coverage

The examples cover:
1. **001 - Clean cap table**: Well-formatted cap table with valid data
2. **002 - Rounding issues**: Cap table with percentage rounding errors

## Common Issues Detected

- Percentages not summing to 100%
- Option pool outside normal range
- Missing stakeholder categories
- Fractional shares indicating rounding problems
- Inconsistent totals between sections
