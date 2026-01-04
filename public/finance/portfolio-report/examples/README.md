# Portfolio Report Examples

This directory contains examples for the Portfolio Report agent template. The agent extracts data from portfolio performance reports, investment summaries, and wealth management reports, capturing performance metrics, asset allocation, benchmark comparisons, and manager commentary.

## Expected Output Fields

The JSON output should include the following sections:

- `document_type`: Always "portfolio_report"
- `report_type`: Type of report (quarterly_review, annual, fact_sheet, investor_letter)
- `report_date`: Report date (YYYY-MM-DD)
- `reporting_period`: Start date, end date, period type (MTD/QTD/YTD/ITD)
- `portfolio_info`: Portfolio/fund details (name, ID, manager, strategy, benchmark)
- `portfolio_value`: Beginning/ending values, contributions, withdrawals, NAV
- `performance_summary`: Period returns, annualized returns, calendar year returns
- `risk_metrics`: Volatility, Sharpe ratio, max drawdown, beta, VaR
- `asset_allocation`: Breakdown by asset class, geography, sector, market cap
- `holdings`: Top holdings with market value, cost basis, unrealized gains
- `fixed_income_details`: Duration, yield, credit quality distribution
- `attribution_analysis`: Allocation and selection effects, top contributors/detractors
- `fees_expenses`: Management fees, performance fees, expense ratio
- `manager_commentary`: Market outlook, portfolio positioning, key changes
- `compliance_metrics`: Guideline status and any exceptions
- `esg_metrics`: ESG scores and carbon footprint
- `validation`: Data quality flags

## Formatting Guidelines

- Use ISO 8601 format for dates (YYYY-MM-DD)
- Express percentages with "%" symbol (e.g., "+8.45%")
- Include currency for monetary amounts (e.g., "$10.5M")
- Use basis points (bps) for small percentage differences
- Express ratios as decimal numbers (e.g., "1.25")

## Example Coverage

The examples cover:
1. **Institutional quarterly review**: Comprehensive quarterly performance report for a pension fund
2. **Wealth management report**: Client portfolio review with personalized analysis and recommendations

## Common Pitfalls

- Ensure performance returns are calculated consistently (gross vs net)
- Verify asset allocation percentages sum to 100%
- Check that benchmark comparisons use appropriate indices
- Confirm risk metrics are calculated over consistent time periods
