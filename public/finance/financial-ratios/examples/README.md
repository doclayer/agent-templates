# Financial Ratios Examples

This directory contains examples for the Financial Ratios agent template. The agent extracts and calculates financial ratios from financial statements and analysis reports, covering liquidity, profitability, leverage, efficiency, and valuation metrics with trend analysis.

## Expected Output Fields

The JSON output should include the following sections:

- `document_type`: Always "financial_ratios"
- `analysis_date`: Date of analysis (YYYY-MM-DD)
- `period_end`: Fiscal period end date
- `fiscal_year`: Fiscal year
- `entity_info`: Company identification (name, ticker, industry, sector, market cap)
- `liquidity_ratios`: Current ratio, quick ratio, cash ratio, working capital
- `profitability_ratios`: Gross margin, operating margin, EBITDA margin, ROA, ROE, ROIC
- `leverage_ratios`: Debt-to-equity, debt-to-assets, interest coverage
- `efficiency_ratios`: Asset turnover, inventory turnover, receivables turnover
- `valuation_ratios`: P/E, P/B, P/S, EV/EBITDA, dividend yield
- `cash_flow_ratios`: Operating cash flow margin, free cash flow margin
- `dupont_analysis`: ROE decomposition
- `per_share_metrics`: EPS, book value per share, dividends per share
- `growth_metrics`: Revenue and earnings growth rates
- `trend_analysis`: Multi-period ratio comparisons
- `peer_comparison`: Industry benchmarking
- `quality_indicators`: Altman Z-score, Piotroski F-score
- `calculation_inputs`: Raw financial data used for calculations
- `validation`: Validation flags for data quality

## Formatting Guidelines

- Use ISO 8601 format for dates (YYYY-MM-DD)
- Express percentages with "%" symbol (e.g., "25.4%")
- Express ratios as decimal numbers (e.g., "1.85")
- Include currency for monetary amounts (e.g., "$1.2B")
- Use "Improving", "Stable", or "Declining" for trend indicators

## Example Coverage

The examples cover:
1. **Public company analysis**: Comprehensive ratio analysis for a large-cap technology company
2. **Private company analysis**: Financial ratios for a mid-sized manufacturing company with industry benchmarks

## Common Pitfalls

- Ensure consistency between calculated ratios and input data
- Verify that all ratio formulas are correctly applied
- Check that trend directions match the underlying data
- Confirm industry benchmarks are from comparable peers
